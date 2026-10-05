# Backup de longa retenção no Object Storage a partir de um standby com ADG

Guardar um backup por muito tempo exige mais do que enviar arquivos para um bucket. É preciso saber onde estão os *backup pieces*, preservar a wallet de criptografia, registrar as informações necessárias à recuperação e alinhar a retenção do RMAN com as regras do Object Storage.

Neste guia, organizo o procedimento para configurar o Oracle Database Cloud Backup Module for OCI e executar com RMAN um backup de longa retenção **a partir da base standby com Active Data Guard**. O primário permanece protegido pelo Autonomous Recovery Service, enquanto a standby envia esse backup adicional ao OCI Object Storage, transferindo a leitura dos datafiles e o workload desse backup para o ambiente standby. O exemplo considera um banco Oracle AI Database 26ai na região de Montreal. 



## 1. Criar os buckets na região do backup

Crie previamente os quatro buckets no compartimento e na região escolhidos. **Reserve esse conjunto para um único banco:** não misture backups, wallets, logs ou metadados de bancos diferentes nos mesmos buckets. Inclua no nome de cada bucket um identificador do banco ao qual ele pertence. Neste exemplo, o prefixo `dbnew1` identifica o banco cujos backups serão armazenados. Para outro banco, crie outro conjunto de quatro buckets com seu próprio prefixo.

| Bucket de exemplo | Finalidade | Regra de retenção |
| --- | --- | --- |
| `dbnew1_backup_full` | Peças RMAN do backup anual | Conforme política de retenção |
| `dbnew1_backup_metadata` | Metadados e arquivos temporários exigidos pelo módulo | **Não** |
| `dbnew1_backup_wallets` | Cópias protegidas da wallet TDE e material de recuperação | Conforme política de retenção |
| `dbnew1_backup_logs` | Logs, manifesto de handles e evidências | Conforme política de auditoria |

No bucket `dbnew1_backup_full`, crie a regra de retenção no Console (**Bucket → Resources → Retention Rules**) e confira seu período antes de fazer o lock-in. Regra de retenção protege os objetos contra remoção; uma política de ciclo de vida pode transferi-los para a camada **Archive**. Arquivamento e imutabilidade não são sinônimos. O bucket `dbnew1_backup_metadata` não deve receber regras de retenção. [Buckets imutáveis e módulo Oracle](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/storing-backups-oci-immutable-buckets.html); [regras de retenção OCI](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingretentionrules.htm).

Se for usar arquivamento automático, valide antes as permissões do serviço Object Storage para administrar objetos no compartimento e os efeitos da regra sobre **todos** os objetos já existentes no bucket. 

![Configuração inicial do bucket no Object Storage](https://github.com/user-attachments/assets/ba4fcba3-0022-4cf8-a71e-ce48b9480f6c)

## 2. Preparar a chave de API e instalar o módulo **na standby**

No host da standby, confirme o Oracle Home e a disponibilidade do instalador. O exemplo usa o instalador encontrado em `$ORACLE_HOME/lib`; consulte a documentação correspondente ao RU instalado para verificar a biblioteca SBT e o alias `oracle.oci`.

```bash
### Instalador/Modulo OCI 
ls -l "$ORACLE_HOME/lib/oci_installer.zip"

### Criando os paths
mkdir -p /home/oracle/.oci /home/oracle/oci_backup_installer_26ai

### Instale a chave privada da API em /home/oracle/.oci/oci_api_key.pem.
chmod 700 /home/oracle/.oci
chmod 600 /home/oracle/.oci/oci_api_key.pem

### Descompactando o modulo no path de stage

cp "$ORACLE_HOME/lib/oci_installer.zip" /home/oracle/oci_backup_installer_26ai/
cd /home/oracle/oci_backup_installer_26ai
unzip -o oci_installer.zip
ls -l oci_install.jar
```

Gere uma API key para o usuário OCI autorizado a gravar no compartimento e anote os OCIDs e o fingerprint. Ajuste os valores entre `<...>`. A região do endpoint deve ser a região em que os buckets foram criados; neste cenário, a mesma região da standby é `ca-montreal-1`.

```bash
java -jar oci_install.jar \
  -host 'https://objectstorage.ca-montreal-1.oraclecloud.com' \
  -pvtKeyFile '/home/oracle/.oci/oci_api_key.pem' \
  -pubFingerPrint '<FINGERPRINT_DA_CHAVE>' \
  -uOCID '<OCID_DO_USUARIO>' \
  -tOCID '<OCID_DA_TENANCY>' \
  -cOCID '<OCID_DO_COMPARTIMENTO>' \
  -walletDir "$ORACLE_HOME/dbs/opc_wallet" \
  -configFile "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora" \
  -enableArchiving TRUE \
  -archiveAfterBackup '1 day' \
  -retainAfterRestore '48 hours' \
  -immutable-bucket 'dbnew1_backup_full' \
  -temp-metadata-bucket 'dbnew1_backup_metadata'
```

Os dois buckets já devem existir. A opção `-immutable-bucket` não cria automaticamente o bucket imutável; não passe `-bucket` juntamente com os dois parâmetros de imutabilidade. Verifique no arquivo gerado as linhas correspondentes a `OPC_CONTAINER` e `OPC_TEMP_CONTAINER`, sem publicar chaves ou o conteúdo da wallet. Proteja tanto o arquivo de configuração quanto a wallet gerada.

```bash
grep -E '^(OPC_CONTAINER|OPC_TEMP_CONTAINER|OPC_COMPARTMENT_ID)=' \
  "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora"
```

Como a biblioteca SBT nativa já está no Oracle Home desta instalação, o exemplo não usa `-libDir`. A opção `-enableArchiving` configura o arquivamento automático dos objetos do bucket: depois de um dia, os backups passam à camada Archive; após uma restauração para a camada padrão, permanecem nela por 48 horas. Verifique também os efeitos dessa política sobre os demais objetos existentes no bucket.

<img width="1112" height="316" alt="image" src="https://github.com/user-attachments/assets/1dc0070f-5f22-45a7-8873-c1d84716d9b9" />


## 3. Preparar a execução RMAN no standby

Crie uma pasta para os scripts, outra para a configuração e uma terceira para os logs:

```bash
mkdir -p /home/oracle/archive_backups/{scripts,config,logs}
```

O fluxo esperado é: identificar o ambiente, carregar as variáveis do banco, copiar a wallet TDE, executar o RMAN, registrar os identificadores dos *backup pieces* e enviar wallet e log ao Object Storage. Ajuste os caminhos de TNS e wallet conforme BaseDB ou Exadata.

Salve o conteúdo a seguir como `/home/oracle/archive_backups/scripts/backup-LTR_DBNEW.sh`:

```bash
#!/bin/bash -x

source /home/oracle/.bashrc


#******************************************************************
#
#  Determine the DB type and set variable.
#
#******************************************************************


if [ -d /var/opt/oracle/dbaas_acfs ]
then
  echo "Exadata"
  export DB_TYPE="Exadata"
elif [ -d /opt/oracle/dcs/commonstore/dbrs ]
  then
  echo "BaseDB"
  export DB_TYPE="BaseDB"
  export TNS_ADMIN=/opt/oracle/dcs/commonstore/dbrs/$ORACLE_UNQNAME
  export WALLET_LOCATION=/opt/oracle/dcs/commonstore/wallets/$ORACLE_UNQNAME
else
  echo "Unknown DB type"
  exit 1
fi




#******************************************************************
#
#  if this is ExaCC set the environment
#
#******************************************************************

 if [[ "$DB_TYPE" == "Exadata" ]]
  then

    if [ -z "$1" ]
      then
       echo "The first arguement is the DB_NAME and was not entered"
       exit 1
    fi

  export DB_NAME=$1
  echo $DB_NAME
  source /home/oracle/${DB_NAME}.env
  export TNS_ADMIN=/var/opt/oracle/dbaas_acfs/${DB_NAME}/TEMP_TNS
  export WALLET_LOCATION=/var/opt/oracle/dbaas_acfs/${DB_NAME}/wallet_root
fi







#******************************************************************
#
#  Set the variables that are used in this script
#
#******************************************************************

export SCRIPT_DIR=/home/oracle/archive_backups/scripts
export CONFIG_FILE=/home/oracle/archive_backups/config
export NOW=`date '+%Y%m%d'`
export NOW_WALLET=`date '+%Y%m%d%M%S'`
export KEEP=`date '+%Y%m%d' -d "+1 days"`
export LOGFILE=${ORACLE_UNQNAME}_archive_${NOW}_until_${KEEP}.log
export TAG=KEEP_${ORACLE_UNQNAME}_${NOW}
export DELETE_FILE=/tmp/delete_list.temp
export TAG_LIST=${SCRIPT_DIR}/tag_list.temp
export WALLET_DIR=${ORACLE_UNQNAME}_wallet
export WALLET_TAR=${ORACLE_UNQNAME}_wallet.tar




#******************************************************************
#
#  set the number of days for KEEP backups
#
#******************************************************************

export KEEP_DAYS=365




#******************************************************************
#
#  Backup the encryption wallet
#
#******************************************************************




if test -d /tmp/${WALLET_DIR}; then
  rm  -R /tmp/${WALLET_DIR}
fi

mkdir /tmp/${WALLET_DIR}

cp ${WALLET_LOCATION}/tde/*.p12 /tmp/${WALLET_DIR}/.

if test -f /tmp/${WALLET_TAR}; then
   rm /tmp/${WALLET_TAR}
fi

cd /tmp
tar -cvf /tmp/${WALLET_TAR} ${WALLET_DIR}


curl --request PUT --upload-file /tmp/${WALLET_TAR} https://objectstorage.sa-saopaulo-1.oraclecloud.com/p/34BUCDjlSFi7NWVAACWoRlWjRJXChs8bTlex7a04655U5ryk-Vn5BPZcTBhmRhzh/n/idi1o0a010nx/b/db_backup_wallets/o/${ORACLE_UNQNAME}/${NOW}/${WALLET_TAR}

#oci os object put -bn dbbackup_wallets --file /tmp/${WALLET_TAR} --name ${ORACLE_UNQNAME}/${NOW_WALLET}/${WALLET_TAR} -ns idi1o0a010nx



rm  -R /tmp/${WALLET_DIR}
rm /tmp/${WALLET_TAR}





#******************************************************************
#
#  get the list of backups from the catalog
#
#******************************************************************

rman target / catalog /@dbrs log=${TAG_LIST} << EOF
list backup of database;
exit;
EOF



#******************************************************************
#
#  create script section to delete obsolete of previous archival backups
#
#******************************************************************

if test -f ${DELETE_FILE}; then
rm ${DELETE_FILE}
fi


touch ${DELETE_FILE}

for i  in `grep Tag ${TAG_LIST} | cut -d" " -f21 | sort -u | grep KEEP`;
do
   echo 'delete obsolete recovery window of ${KEP_DAYS} days  tag='${i}';' >> ${DELETE_FILE}
done



#******************************************************************
#
#  create archival backup for $KEEP_DAYS and remove old obsolete backups
#
#******************************************************************

rman target / catalog /@dbrs log=/home/oracle/archive_backups/logs/${LOGFILE} cmdfile=/home/oracle/archive_backups/scripts/rman_ltr.cmd using ${TAG} ${ORACLE_UNQNAME} ${KEEP_DAYS}



#******************************************************************
#
#  create get list of commands to restore this backup
#
#******************************************************************


sqlplus "/ as sysdba" << EOF  >> /home/oracle/archive_backups/logs/${LOGFILE}
set linesize 130
set pagesize 0
select 'catalog device type ''SBT_TAPE'' backuppiece ''' || handle || ''';' from v\$backup_piece where  tag =upper('${TAG}');
exit;
EOF



#******************************************************************
#
#  Upload log file
#
#******************************************************************

curl --request PUT --upload-file  /home/oracle/archive_backups/logs/${LOGFILE}  https://objectstorage.sa-saopaulo-1.oraclecloud.com/p/tRQiCqVjkmSchyD4888c4KfQQLkwuyJH13_jp9v7syLC55zzj0d-W_KfFeOIzBLO/n/idi1o0a010nx/b/db_backup_logs/o/${ORACLE_UNQNAME}/${NOW}/${LOGFILE}

#oci os object put -bn dbbackup_logs --file /home/oracle/archive_backups/logs/${LOGFILE} --name ${ORACLE_UNQNAME}/${NOW_WALLET}/${LOGFILE} -ns idi1o0a010nx



if test -f ${TAG_LIST}; then
  rm ${TAG_LIST}
fi

if test -f ${DELETE_FILE}; then
  rm ${DELETE_FILE}
fi

```

O script pressupõe o uso para direto para a URL configurada para o PAR sem necessidade de autenticação, que a conexão ao rman catalog `/@cat` esteja configurada e que a wallet TDE esteja no subdiretório `tde` apontado por `WALLET_LOCATION`. Confirme esses três pontos no ambiente antes de executar. Guarde a cópia da wallet com controles de acesso adequados.

## 5. Criar o arquivo RMAN

Salve o conteúdo abaixo em `/home/oracle/archive_backups/scripts/backup.rman`. Substitua o caminho de `OPC_PFILE` pelo arquivo `.ora` realmente criado pelo instalador. Os quatro canais são um exemplo; ajuste o paralelismo à capacidade do banco e da rede.

```rman
SET ENCRYPTION ON;
SET ENCRYPTION ALGORITHM 'AES256';
SET COMPRESSION ALGORITHM 'MEDIUM' OPTIMIZE FOR LOAD TRUE;

RUN {
  ALLOCATE CHANNEL ch1 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch2 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch3 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch4 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';

  BACKUP AS COMPRESSED BACKUPSET DATABASE
    FORMAT '%d_KEEP_%T_%s_%p'
    KEEP UNTIL TIME 'SYSDATE+&3'
    TAG '&1';

  RESTORE DATABASE FROM TAG '&1' PREVIEW;

@/tmp/delete_list.temp
}
EXIT;
```

O `KEEP UNTIL TIME` define por quanto tempo o RMAN trata esse backup como cópia de arquivo. O `PREVIEW` mostra os arquivos necessários para uma restauração; não executa a recuperação. A tag facilita a identificação do conjunto no catálogo e no log. O parâmetro `&2`, correspondente ao nome do banco, fica disponível ao script RMAN, embora não seja utilizado neste exemplo.

para executar , faça : 




```
./rman_ltr.sh DBNEW1

```



Salve o conteúdo a seguir como `/home/oracle/archive_backups/scripts/backup-LTR_DBNEW.rman`:

```rman
SET ENCRYPTION ON;
SET ENCRYPTION ALGORITHM 'AES256';
SET COMPRESSION ALGORITHM 'MEDIUM' OPTIMIZE FOR LOAD TRUE;

RUN {
  ALLOCATE CHANNEL ch1 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch2 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch3 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';
  ALLOCATE CHANNEL ch4 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_2/dbs/opcDBNEW11.ora)';

  BACKUP AS COMPRESSED BACKUPSET DATABASE
    FORMAT '%d_KEEP_%T_%s_%p'
    KEEP UNTIL TIME 'SYSDATE+&3'
    TAG '&1';

  RESTORE DATABASE FROM TAG '&1' PREVIEW;

@/tmp/delete_list.temp
}
EXIT;

```

Ajuste a quantidade de canais após medir carga de I/O no standby, utilização da rede e atraso de aplicação do Data Guard. Confirme o direito de uso da compressão `MEDIUM` para a edição e o licenciamento em questão. A criptografia exige acesso às chaves adequadas para a restauração futura.

O `KEEP UNTIL TIME` define por quanto tempo o RMAN trata esse backup como cópia de arquivo. O `PREVIEW` mostra os arquivos necessários para uma restauração; não executa a recuperação. A tag facilita a identificação do conjunto no catálogo e no log. O parâmetro `&2`, correspondente ao nome do banco, fica disponível ao script RMAN, embora não seja utilizado neste exemplo.

**Control file:** ao executar `BACKUP ... KEEP`, o RMAN inclui o control file e o SPFILE nos conjuntos criados com os parâmetros do backup; **não cria um autobackup separado em decorrência desse comando**, mesmo se `CONFIGURE CONTROLFILE AUTOBACKUP ON` estiver ativo. Verifique em `LIST BACKUP OF CONTROLFILE` o handle e a mídia da peça resultante. 



## 6. Agendamento das execuções

 Pode

Para executar às **02:00 de 1º de janeiro**, no crontab do usuário `oracle` da standby:

```cron
0 2 1 1 * /home/oracle/archive_backups/scripts/rman_ltr.sh <SID_DA_STANDBY>
```

Se a entrada estiver em `/etc/crontab`, informe o usuário na sexta coluna:

```cron
0 2 1 1 * oracle /home/oracle/archive_backups/scripts/rman_ltr.sh <SID_DA_STANDBY>
```

O `rman_ltr.sh` do passo 5 já verifica o papel e registra peças e falhas; antes de usá-lo como job de produção, integre monitoramento, envio seguro do manifesto/log, checagem do Data Guard e o procedimento de archived logs comprovado no ensaio. Confirme o fuso horário do host e o impacto da janela na aplicação de redo. **Ative a cron somente após validar esse fluxo completo.**

## Tips & Tricks: cuidados que fizeram diferença no teste

1. **Sem limpeza de archived logs no script anual.** `DELETE ARCHIVELOG` e `DELETE OBSOLETE` podem afetar a recuperação e as políticas de Data Guard/ARS; não faça a limpeza a partir desse job.
2. **Backup completo para a retenção anual.** `BACKUP DATABASE` cria a cópia completa de arquivo; um `INCREMENTAL LEVEL 0` participa da estratégia de incrementais e deve ser uma decisão consciente, não um reflexo do job operacional.
3. **FRA da standby: observar antes de ampliar.** Se um backup durar mais de um dia e o gerenciador da plataforma limpar archived logs cedo, confirme o espaço, a política de exclusão e a janela de retenção **na standby**. Em ambientes com `dbaascli`, `dbaascli database backup --dbname <DBNAME> --getConfig --configFile /tmp/standby-backup.cfg` permite inspecionar `archivelogRetentionDaysInFRA` e `manageArchivelogs`. Alterar o arquivo e aplicar `--configure` modifica a política gerenciada daquele banco: faça isso somente após confirmar o suporte no tipo de DB system e o efeito sobre a proteção existente. Aumentar o prazo sem espaço de FRA pode interromper o banco.
4. **Evite confundir SBT do ARS com SBT do Object Storage.** Em um teste anterior, `CATALOG DEVICE TYPE SBT_TAPE BACKUPPIECE ...` usou o canal automático `libra.so` do Recovery Service e falhou com `KBHS-07502: File not found`; a peça tinha sido escrita no OCI. O canal de recuperação deve apontar para `oracle.oci` e para o `OPC_PFILE` correto.
5. **Regra de retenção e bucket temporário.** `KBHS-00719: RetentionRuleViolation` pode indicar tentativa de alterar arquivos temporários no bucket protegido. Confirme `OPC_TEMP_CONTAINER` no `opc*.ora` e que o bucket temporário não tenha retenção. Um `SetBucketLCP: 400 Bad Request` na instalação também pede checagem da política de gerenciamento de objetos pelo serviço Object Storage e das regras de ciclo de vida existentes.
6. **Retenção inclui acesso.** Documente quem mantém as credenciais OCI, a wallet TDE, o manifesto e o teste periódico. Objetos intactos por anos não bastam se as chaves ou metadados tiverem sido perdidos.

## Referências Oracle

- [RMAN: backups de arquivo `KEEP` e condições para archived logs](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/backing-up-database.html)
- [Oracle Database Cloud Backup Service no Oracle AI Database 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/backup-cloud-service.html)
- [RMAN em ambientes Data Guard](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/using-RMAN-in-oracle-data-guard-configurations.html)
- [Módulo OCI: buckets imutáveis](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/storing-backups-oci-immutable-buckets.html)
- [OCI Object Storage: regras de retenção](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingretentionrules.htm)

**Para incorporar o resultado real ao post:** captura do papel da standby, versão e RU instalados, duração final aprovada (`KEEP` e regra do bucket), resultado do backup dos archived logs necessários, handle e localização do control file, restore em ambiente isolado e tempo medido para recuperar objetos Archive.
