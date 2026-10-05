# Backup de longa duração com RMAN no OCI Object Storage

Guardar um backup por muito tempo exige mais do que enviar arquivos para um bucket. É preciso saber onde estão os *backup pieces*, preservar a wallet de criptografia, registrar as informações necessárias à recuperação e alinhar a retenção do RMAN com as regras do Object Storage.

Neste guia, organizo o procedimento usado para configurar o Oracle Database Cloud Backup Module for OCI e executar um backup de arquivo com RMAN. O exemplo considera um banco Oracle AI Database 26ai na região de São Paulo. Ajuste os caminhos, identificadores e políticas à sua instalação antes da execução.

> **Antes de começar:** o exemplo de bucket prevê retenção de **10 anos**, enquanto o script de RMAN usa `KEEP_DAYS=60`. Essas políticas têm propósitos e prazos diferentes: após 60 dias, o RMAN pode considerar o backup obsoleto, mas a regra do bucket ainda impedirá a exclusão dos objetos. Defina a retenção de acordo com a necessidade real e teste o processo de limpeza antes de automatizá-lo. A configuração de `archiveAfterBackup` move os objetos para a camada Archive; ela **não** substitui uma regra de retenção.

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

![Configuração da regra de retenção](https://github.com/user-attachments/assets/5664bfa2-9e65-426d-a89f-e5b808df4aa8)

![Detalhes da regra de retenção](https://github.com/user-attachments/assets/195d8189-f51c-4f17-8f08-d1221dfdeb3e)

### Requisição pré-autenticada para os logs

Caso a sua implementação envie logs por URL, abra o bucket `db_backup_logs` no console OCI e acesse **Resources > Pre-Authenticated Requests > Create Pre-Authenticated Request**. Dê um nome à requisição, selecione **Permit Object Writes**, mantenha **Enable Object Listing** desmarcado e escolha uma data de expiração apropriada. Copie a URL no momento da criação e guarde-a em local protegido: ela concede o acesso especificado na requisição.

![Criação de uma requisição pré-autenticada para o bucket de logs](https://github.com/user-attachments/assets/f3e17c3f-4282-492f-96e8-02a98129d967)

O script apresentado mais adiante usa **OCI CLI** para enviar wallet e logs. Portanto, essa URL é opcional para aquela implementação. Se você optar pela URL, adapte os comandos de envio e mantenha a proteção do endereço.

## 2. Verificar a biblioteca SBT e o instalador

A partir do Oracle Database 19c RU 19.27, as bibliotecas SBT nativas para backup em nuvem acompanham o Oracle Home. No 19c RU 19.28, o canal RMAN também pode referenciar a biblioteca OCI pelo alias `oracle.oci`. Para o Oracle AI Database 26ai, a documentação indica a biblioteca nativa a partir do RU 23.8. O instalador continua necessário para gerar a wallet e o arquivo de configuração do acesso ao Object Storage.

No servidor, confirme a presença do instalador:

```bash
ls -l "$ORACLE_HOME/lib/oci_installer.zip"
```

![Instaladores disponíveis no Oracle Home](https://github.com/user-attachments/assets/dbe4b9a2-363d-4f69-ae07-131d407d319c)

![Biblioteca nativa disponível no Oracle Home](https://github.com/user-attachments/assets/13f9bcc8-38ae-48ef-8909-12cbab2e7159)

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
  -host https://objectstorage.sa-saopaulo-1.oraclecloud.com \
  -pvtKeyFile /home/oracle/.oci/oci_api_key.pem \
  -pubFingerPrint '<FINGERPRINT_DA_CHAVE>' \
  -uOCID '<OCID_DO_USUARIO>' \
  -tOCID '<OCID_DA_TENANCY>' \
  -cOCID '<OCID_DO_COMPARTMENT>' \
  -walletDir "$ORACLE_HOME/dbs/opc_wallet" \
  -configFile "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora" \
  -bucket 'db_backup_full' \
  -enableArchiving TRUE \
  -archiveAfterBackup '1 day' \
  -retainAfterRestore '48 hours'
```

Como a biblioteca SBT nativa já está no Oracle Home desta instalação, o exemplo não usa `-libDir`. A opção `-enableArchiving` configura o arquivamento automático dos objetos do bucket: depois de um dia, os backups passam à camada Archive; após uma restauração para a camada padrão, permanecem nela por 48 horas. Verifique também os efeitos dessa política sobre os demais objetos existentes no bucket.

![Instalação e configuração do módulo OCI](https://github.com/user-attachments/assets/34976c00-5435-4004-b8e7-827b3c58ed8e)

## 4. Preparar a automação

Crie uma pasta para os scripts, outra para a configuração e uma terceira para os logs:

```bash
mkdir -p /home/oracle/archive_backups/{scripts,config,logs}
```

O fluxo esperado é: identificar o ambiente, carregar as variáveis do banco, copiar a wallet TDE, executar o RMAN, registrar os identificadores dos *backup pieces* e enviar wallet e log ao Object Storage. Ajuste os caminhos de TNS e wallet conforme BaseDB ou Exadata.

O exemplo abaixo **não executa exclusão automática**. A versão original do procedimento tentava gerar comandos a partir da posição das palavras em `LIST BACKUP`, o que é frágil; também utilizava uma variável incorreta (`KEP_DAYS`) e buckets com nomes inconsistentes. A limpeza deve ser implementada e validada separadamente, com prazo compatível com a regra de retenção do bucket.

Salve o conteúdo a seguir como `/home/oracle/archive_backups/scripts/rman.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

source /home/oracle/.bashrc

if [[ -d /var/opt/oracle/dbaas_acfs ]]; then
  DB_TYPE=Exadata
  DB_NAME="${1:?Informe o DB_NAME como primeiro argumento para Exadata}"
  source "/home/oracle/${DB_NAME}.env"
  TNS_ADMIN="/var/opt/oracle/dbaas_acfs/${DB_NAME}/TEMP_TNS"
  WALLET_LOCATION="/var/opt/oracle/dbaas_acfs/${DB_NAME}/wallet_root"
elif [[ -d /opt/oracle/dcs/commonstore/dbrs ]]; then
  DB_TYPE=BaseDB
  TNS_ADMIN="/opt/oracle/dcs/commonstore/dbrs/${ORACLE_UNQNAME:?}"
  WALLET_LOCATION="/opt/oracle/dcs/commonstore/wallets/${ORACLE_UNQNAME}"
else
  echo 'Tipo de ambiente não identificado.' >&2
  exit 1
fi
export TNS_ADMIN WALLET_LOCATION

SCRIPT_DIR=/home/oracle/archive_backups/scripts
LOG_DIR=/home/oracle/archive_backups/logs
NOW=$(date +%Y%m%d)
NOW_STAMP=$(date +%Y%m%d%H%M%S)
KEEP_DAYS=60
KEEP_UNTIL=$(date -d "+${KEEP_DAYS} days" +%Y%m%d)
TAG="KEEP_${ORACLE_UNQNAME}_${NOW}"
LOGFILE="${ORACLE_UNQNAME}_archive_${NOW}_until_${KEEP_UNTIL}.log"
WALLET_TAR="${ORACLE_UNQNAME}_wallet_${NOW_STAMP}.tar"
NAMESPACE='<NAMESPACE_DO_OBJECT_STORAGE>'
WALLET_BUCKET=db_backup_wallets
LOG_BUCKET=db_backup_logs

# A wallet TDE é necessária para recuperar backups criptografados.
TEMP_DIR=$(mktemp -d)
trap 'rm -rf -- "$TEMP_DIR"' EXIT
mkdir -p "$TEMP_DIR/wallet"
cp "$WALLET_LOCATION"/tde/*.p12 "$TEMP_DIR/wallet/"
tar -cf "$TEMP_DIR/$WALLET_TAR" -C "$TEMP_DIR" wallet

oci os object put --namespace "$NAMESPACE" --bucket-name "$WALLET_BUCKET" \
  --file "$TEMP_DIR/$WALLET_TAR" \
  --name "${ORACLE_UNQNAME}/${NOW_STAMP}/${WALLET_TAR}"

# Os parâmetros USING substituem &1 (tag), &2 (nome do banco) e &3 (dias).
rman target / catalog /@dbrs \
  log="$LOG_DIR/$LOGFILE" \
  cmdfile="$SCRIPT_DIR/backup.rman" \
  using "$TAG" "$ORACLE_UNQNAME" "$KEEP_DAYS"

# Anexa ao log comandos úteis para catalogar os backup pieces.
sqlplus -s '/ as sysdba' >> "$LOG_DIR/$LOGFILE" <<SQL
set linesize 130
set pagesize 0
select 'catalog device type ''SBT_TAPE'' backuppiece ''' || handle || ''';'
  from v\$backup_piece
 where tag = upper('${TAG}');
exit;
SQL

oci os object put --namespace "$NAMESPACE" --bucket-name "$LOG_BUCKET" \
  --file "$LOG_DIR/$LOGFILE" \
  --name "${ORACLE_UNQNAME}/${NOW_STAMP}/${LOGFILE}"
```

O script pressupõe que o OCI CLI já tenha autenticação funcional para o usuário `oracle`, que a conexão `catalog /@dbrs` esteja configurada e que a wallet TDE esteja no subdiretório `tde` apontado por `WALLET_LOCATION`. Confirme esses três pontos no ambiente antes de executar. Guarde a cópia da wallet com controles de acesso adequados.

## 5. Criar o arquivo RMAN

Salve o conteúdo abaixo em `/home/oracle/archive_backups/scripts/backup.rman`. Substitua o caminho de `OPC_PFILE` pelo arquivo `.ora` realmente criado pelo instalador. Os quatro canais são um exemplo; ajuste o paralelismo à capacidade do banco e da rede.

```rman
SET ENCRYPTION ON;
SET ENCRYPTION ALGORITHM 'AES256';
SET COMPRESSION ALGORITHM 'MEDIUM' OPTIMIZE FOR LOAD TRUE;

RUN {
  ALLOCATE CHANNEL ch1 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_3/dbs/opcDB26AI1.ora)';
  ALLOCATE CHANNEL ch2 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_3/dbs/opcDB26AI1.ora)';
  ALLOCATE CHANNEL ch3 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_3/dbs/opcDB26AI1.ora)';
  ALLOCATE CHANNEL ch4 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=/u02/app/oracle/product/23.0.0.0/dbhome_3/dbs/opcDB26AI1.ora)';

  BACKUP AS COMPRESSED BACKUPSET DATABASE
    FORMAT '%U'
    KEEP UNTIL TIME 'SYSDATE+&3'
    TAG '&1';

  RESTORE DATABASE FROM TAG '&1' PREVIEW;
}
EXIT;
```

O `KEEP UNTIL TIME` define por quanto tempo o RMAN trata esse backup como cópia de arquivo. O `PREVIEW` mostra os arquivos necessários para uma restauração; não executa a recuperação. A tag facilita a identificação do conjunto no catálogo e no log. O parâmetro `&2`, correspondente ao nome do banco, fica disponível ao script RMAN, embora não seja utilizado neste exemplo.

Antes de agendar o processo, valide a configuração SBT, o destino dos objetos, o conteúdo dos logs, a cópia da wallet e, principalmente, uma restauração de teste. Um *preview* bem-sucedido não substitui a validação prática da recuperação.

## Referências

- [Configurações de backup em nuvem do RMAN no Oracle Database 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-cloud-settings.html)
- [Instalação do Oracle Database Cloud Backup Module for OCI](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/installing-oracle-database-cloud-backup-module-oci.html)
- [Backup Cloud Service no Oracle AI Database 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/backup-cloud-service.html)
- [Criação de regras de retenção no OCI Object Storage](https://docs.oracle.com/pt-br/iaas/Content/Object/Tasks/usingretentionrules_topic-To_create_a_retention_rule.htm)
- [Sintaxe de backups de arquivo no RMAN](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/keepOption.html)
