# Backup de longa duração com RMAN no OCI Object Storage

Guardar um backup por muito tempo exige mais do que enviar arquivos para um bucket. É preciso saber onde estão os *backup pieces*, preservar a wallet de criptografia, registrar as informações necessárias à recuperação e alinhar a retenção do RMAN com as regras do Object Storage.

Neste guia, organizo o procedimento usado para configurar o Oracle Database Cloud Backup Module for OCI e executar um backup de arquivo com RMAN. O exemplo considera um banco Oracle AI Database 26ai na região de São Paulo. Ajuste os caminhos, identificadores e políticas à sua instalação antes da execução.

> **Antes de começar:** o exemplo de bucket prevê retenção de **10 anos**. Defina a retenção de acordo com a necessidade real e teste o processo de limpeza antes de automatizá-lo. A configuração de `archiveAfterBackup` move os objetos para a camada Archive; ela **não** substitui uma regra de retenção.

## 1. Organizar os buckets

Separe os artefatos para facilitar a administração e evitar que uma regra de imutabilidade aplicada aos *backup pieces* afete os logs e a wallet.

| Bucket de exemplo | Conteúdo |
| --- | --- |
| `db_backup_full` | *Backup pieces* do RMAN; neste exemplo, recebe a regra de retenção. |
| `db_backup_wallets` | Cópias da wallet de criptografia do banco. |
| `db_backup_logs` | Logs de execução e comandos de catalogação. |
| `db_backup_metadata` | Metadados auxiliares que precisam continuar mutáveis, se utilizados na implementação. |

Crie o bucket `db_backup_full` com a regra de retenção desejada. Nas capturas abaixo, a duração escolhida é de 10 anos, com bloqueio agendado para depois do período de espera de 31 dias. Confira a política antes do bloqueio: uma regra bloqueada impede a alteração ou exclusão dos objetos durante a vigência definida.

![Configuração inicial do bucket no Object Storage](https://github.com/user-attachments/assets/ba4fcba3-0022-4cf8-a71e-ce48b9480f6c)


### Requisição pré-autenticada para os logs

Caso a sua implementação envie logs por URL, abra o bucket `db_backup_logs` no console OCI e acesse **Resources > Pre-Authenticated Requests > Create Pre-Authenticated Request**. Dê um nome à requisição, selecione **Permit Object Writes**, mantenha **Enable Object Listing** desmarcado e escolha uma data de expiração apropriada. Copie a URL no momento da criação e guarde-a em local protegido: ela concede o acesso especificado na requisição.

![Criação de uma requisição pré-autenticada para o bucket de logs](https://github.com/user-attachments/assets/f3e17c3f-4282-492f-96e8-02a98129d967)

O script apresentado mais adiante usa **OCI CLI** para enviar wallet e logs. Portanto, essa URL é opcional para aquela implementação. Se você optar pela URL, adapte os comandos de envio e mantenha a proteção do endereço.

## 2. Verificar a biblioteca SBT e o instalador

A partir do Oracle Database 19c RU 19.27, as bibliotecas SBT nativas para backup em nuvem acompanham o Oracle Home. No 19c RU 19.28, o canal RMAN também pode referenciar a biblioteca OCI pelo alias `oracle.oci`. Para o Oracle AI Database 26ai, a documentação indica a biblioteca nativa a partir do RU 23.8. O instalador continua necessário para gerar a wallet e o arquivo de configuração do acesso ao Object Storage.

No servidor, confirme a presença do instalador:

```bash
ls -l "$ORACLE_HOME/lib/oci_installer.zip"
ls -lh "$ORACLE_HOME/lib" | egrep '(oci_installer|opc_installer|az_setup|osbws_installer|ra_installer|opc_aarch64|osbws_aarch64|ra_aarch64)'

```

<img width="1356" height="129" alt="image" src="https://github.com/user-attachments/assets/b31b8f24-bd38-4d52-9ea0-c8166ed61433" />


## 3. Preparar a chave de API e os diretórios

Com o usuário `oracle`, coloque a chave privada de API em `/home/oracle/.oci/oci_api_key.pem` e restrinja suas permissões. Em seguida, extraia o instalador:

```bash
mkdir -p /home/oracle/.oci "$ORACLE_HOME/dbs/opc_wallet" \
  /home/oracle/oci_backup_installer_26ai
chmod 700 /home/oracle/.oci
# Copie a chave privada para /home/oracle/.oci/oci_api_key.pem.
chmod 600 /home/oracle/.oci/oci_api_key.pem

cp "$ORACLE_HOME/lib/oci_installer.zip" /home/oracle/oci_backup_installer_26ai/
cd /home/oracle/oci_backup_installer_26ai
unzip oci_installer.zip
ls -l oci_install.jar
```

Reúna o fingerprint da chave, os OCIDs do usuário, da tenancy e do compartment, além do nome do bucket. O comando abaixo usa marcadores para esses valores:

```bash
java -jar oci_install.jar \
  -host "https://objectstorage.<REGIAO>.oraclecloud.com" \
  -pvtKeyFile "/caminho/para/oci_api_key.pem" \
  -pubFingerPrint "<FINGERPRINT_DA_API_KEY>" \
  -uOCID "<OCID_DO_USUARIO>" \
  -tOCID "<OCID_DA_TENANCY>" \
  -cOCID "<OCID_DO_COMPARTIMENTO>" \
  -walletDir "$ORACLE_HOME/dbs/opc_wallet" \
  -configFile "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora" \
  -enableArchiving TRUE \
  -archiveAfterBackup "1 day" \
  -retainAfterRestore "48 hours" \
  -immutable-bucket "<BUCKET_IMUTAVEL>" \
  -temp-metadata-bucket "<BUCKET_TEMPORARIO>"
```

Como a biblioteca SBT nativa já está no Oracle Home desta instalação, o exemplo não usa `-libDir`. A opção `-enableArchiving` configura o arquivamento automático dos objetos do bucket: depois de um dia, os backups passam à camada Archive; após uma restauração para a camada padrão, permanecem nela por 48 horas. Verifique também os efeitos dessa política sobre os demais objetos existentes no bucket.

<img width="1112" height="316" alt="image" src="https://github.com/user-attachments/assets/1dc0070f-5f22-45a7-8873-c1d84716d9b9" />


## 4. Preparar a automação

Crie uma pasta para os scripts, outra para a configuração e uma terceira para os logs:

```bash
mkdir -p /home/oracle/archive_backups/{scripts,config,logs}
```

O fluxo esperado é: identificar o ambiente, carregar as variáveis do banco, copiar a wallet TDE, executar o RMAN, registrar os identificadores dos *backup pieces* e enviar wallet e log ao Object Storage. Ajuste os caminhos de TNS e wallet conforme BaseDB ou Exadata.

O exemplo abaixo **não executa exclusão automática**. A versão original do procedimento tentava gerar comandos a partir da posição das palavras em `LIST BACKUP`, o que é frágil; também utilizava uma variável incorreta (`KEP_DAYS`) e buckets com nomes inconsistentes. A limpeza deve ser implementada e validada separadamente, com prazo compatível com a regra de retenção do bucket.

Salve o conteúdo a seguir como `/home/oracle/archive_backups/scripts/rman.sh`:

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

O script pressupõe o uso para direto para a URL configurada para o PAR sem necessidade de autenticaco, que a conexão `catalog /@dbrs` esteja configurada e que a wallet TDE esteja no subdiretório `tde` apontado por `WALLET_LOCATION`. Confirme esses três pontos no ambiente antes de executar. Guarde a cópia da wallet com controles de acesso adequados.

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

<img width="762" height="433" alt="image" src="https://github.com/user-attachments/assets/dda80206-2e11-424f-ae52-00ff7a99662b" />


Antes de agendar o processo, valide a configuração SBT, o destino dos objetos, o conteúdo dos logs, a cópia da wallet e, principalmente, uma restauração de teste. Um *preview* bem-sucedido não substitui a validação prática da recuperação.

Para finalizar agende na cron ou em outro software de scheduler : 

## Para executar às 02h00 do primeiro dia de cada mês
0 2 1 * * oracle /home/oracle/archive_backups/scripts/rman_ltr.sh DBNEW1

## Para executar às 02h00 do dia 1º de janeiro de cada ano:
0 2 1 1 * /home/oracle/archive_backups/scripts/rman_ltr.sh DBNEW1


# Tips & Tricks: cuidados para o backup de longa retenção

1. Preserve os archived logs durante o backup.
**_Evite colocar DELETE INPUT, DELETE ALL INPUT ou DELETE ARCHIVELOG no script anual._**
 A limpeza deve seguir a política operacional configurada no ARS, especialmente quando o backup full pode levar mais de um dia. 

2. Revise a retenção dos logs na FRA antes de começar. No exemplo de DBNEW1, archivelogRetentionDaysInFRA=1. **_Se o backup puder durar mais de 24 horas, aumente esse valor com uma margem adequada e dimensione a FRA para suportar o volume de redo gerado no período_**. Aumentar o número de dias sem espaço disponível não garante que os arquivos permanecerão acessíveis.

Para um backup anual que pode passar de 24 horas, eu usaria 3 dias como ponto de partida, ajustando conforme a duração observada e o espaço disponível na FRA. Faça a alteração pela configuração do dbaascli com o usuario oracle : 

```
dbaascli database backup --dbname DBNEW1  --getConfig --configFile /tmp/configfileNEW1.cfg

```
<img width="588" height="493" alt="image" src="https://github.com/user-attachments/assets/a8a07f69-0231-4211-a8d7-5f63234eeac5" />

```

cp /tmp/configfileNEW1.cfg /tmp/configfileNEW1_3d.cfg
sed -i 's/^archivelogRetentionDaysInFRA=1$/archivelogRetentionDaysInFRA=3/'  /tmp/configfileNEW1_3d.cfg

```
Confira a linha alterada e aplique a configuração com a opção documentada para o dbaascli:

```
grep '^archivelogRetentionDaysInFRA=' /tmp/configfileNEW1_3d.cfg

dbaascli database backup --dbname DBNEW1  --configure --configFile /tmp/configfileNEW1_3d.cfg

```

## Referências

- [Configurações de backup em nuvem do RMAN no Oracle Database 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-cloud-settings.html)
- [Instalação do Oracle Database Cloud Backup Module for OCI](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/installing-oracle-database-cloud-backup-module-oci.html)
- [Backup Cloud Service no Oracle AI Database 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/backup-cloud-service.html)
- [Criação de regras de retenção no OCI Object Storage](https://docs.oracle.com/pt-br/iaas/Content/Object/Tasks/usingretentionrules_topic-To_create_a_retention_rule.htm)
- [Sintaxe de backups de arquivo no RMAN](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/keepOption.html)

