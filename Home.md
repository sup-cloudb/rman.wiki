Welcome to the rman wiki!


## Criando os buckets 

Create bucket to manage the backup logs (db_backup_logs for example). This is the central location for all backup logs.
Create a bucket to store the wallet backups (db_backup_wallets for example). This is the central location for all backup logs.
Create a bucket to store the piece backups (db_backup_metadata for example). This is the central location for metadata mutaveis.

O bucket db_backup_full, onde é a central location for all backup pieces deve ser criado com a retention rule desejada.
Esse exemplo estamos criando para 10 years com retention rule lock padrao de 31 dias.

<img width="1196" height="705" alt="image" src="https://github.com/user-attachments/assets/ba4fcba3-0022-4cf8-a71e-ce48b9480f6c" />


***

<img width="1701" height="764" alt="image" src="https://github.com/user-attachments/assets/5664bfa2-9e65-426d-a89f-e5b808df4aa8" />


***

<img width="1615" height="415" alt="image" src="https://github.com/user-attachments/assets/195d8189-f51c-4f17-8f08-d1221dfdeb3e" />

1. Create pre-authenticated URL to upload Log files from backups
2. Click on the log file bucket to bring up the detail window for this bucket
3. Click in “Pre-Authenticated Requests” under Resources in the bottom left hand corner.
4. Click on “Create Pre-Authenticated Request”.
5. Name your Pre-Authenticated URL, and ensure the “Access Type” is “Permit Object writes” and ensure that “enable Object Listing” is not selected.
6. Pick an expiration data far in the future to ensure this will continue to be available.
7. Copy the URL and save it.


<img width="1060" height="552" alt="image" src="https://github.com/user-attachments/assets/f3e17c3f-4282-492f-96e8-02a98129d967" />


***


## OCI RMAN MODULE 

Para o Oracle Database 19c, as bibliotecas SBT de backup em nuvem passaram a vir no próprio Oracle Home a partir do RU 19.27. Nessa versão, você as referencia pelo caminho do arquivo. A partir do 19.28, pode usar o alias oracle.oci na configuração do canal RMAN. https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-cloud-settings.html

Isso elimina o download separado da biblioteca SBT, mas não a configuração do acesso ao Object Storage: ainda precisamos preparar a autenticação, o wallet e o arquivo de configuração do módulo. 


A documentação indica a biblioteca SBT e o instalador oci_installer.zip no ORACLE_HOME; para OCI, o canal RMAN pode usar o alias oracle.oci. A referência de disponibilidade é o RU 23.8 ou posterior — a numeração dos RUs do 26ai ainda começa com 23, como 23.26.x. [docs.oracle.com](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/installing-backup-module-oracle-database-backup-cloud-service.html?utm_source=chatgpt.com)
No nosso procedimento, isso significa que não precisamos baixar a biblioteca separadamente. Ainda precisamos executar o instalador para criar o wallet e o arquivo de configuração que permitirão o acesso ao bucket.


<img width="653" height="129" alt="image" src="https://github.com/user-attachments/assets/dbe4b9a2-363d-4f69-ae07-131d407d319c" />


```
[oracle@hostvmy1-wlnlf ~]$ ls -1 "$ORACLE_HOME/lib" | egrep '^(oci_installer|opc_installer|az_setup|osbws_installer|ra_installer|opc_aarch64|osbws_aarch64|ra_aarch64)\.zip$'
az_setup.zip
oci_installer.zip
opc_installer.zip
osbws_installer.zip
ra_installer.zip

```


<img width="1447" height="139" alt="image" src="https://github.com/user-attachments/assets/13f9bcc8-38ae-48ef-8909-12cbab2e7159" />


## Configurando o modulo rman

1.  Criação dos diretorios : 
Ajustando o path da private key : 
[oracle@hostvmy1-wlnlf ~]$ cd ~
[oracle@hostvmy1-wlnlf ~]$ mkdir .oci

Faca o upload da chave privada em formato .pem

[oracle@hostvmy1-wlnlf ~]$ cd /home/oracle/.oci/
[oracle@hostvmy1-wlnlf ~]$ ls -lrt /home/oracle/.oci/


`[oracle@hostvmy1-wlnlf .oci]$ ls -lrt`
`total 4`
`-rw-------. 1 oracle oinstall 1716 Aug 26 16:20 oci_api_key.pem`




```
## Criando o path onde a wallet que contera as credenciais para o object storage : 
mkdir $ORACLE_HOME/dbs/opc_wallet
mkdir -p /home/oracle/oci_backup_installer_26ai
cp "$ORACLE_HOME/lib/oci_installer.zip" /home/oracle/oci_backup_installer_26ai/

cd /home/oracle/oci_backup_installer_26ai
unzip oci_installer.zip
ls -l oci_install.jar

```

2. Configurando o modulo rman para OCI BUCKET

Quando montarmos o comando definitivo, usaremos a API key e os OCIDs do passo 3. Se o banco for 26ai e a biblioteca SBT nativa estiver no Oracle Home, podemos omitir -libDir; o instalador ainda criará o wallet e o arquivo de configuração.

```
java -jar oci_install.jar \
  -host https://objectstorage.sa-saopaulo-1.oraclecloud.com \
  -pvtKeyFile /home/oracle/.oci/oci_api_key.pem \
  -pubFingerPrint '8c:f8:9f:ac:65:66:c3:f1:e2:54:18:9a:2f:62:e5:a3' \
  -uOCID 'ocid1.user.oc1..aaaaaaaanx6lsnnfrzdp74aoq3krntyjfc6v4zy67nukwavlvhwigzhn5upq' \
  -tOCID 'ocid1.tenancy.oc1..aaaaaaaaoi6b5sxlv4z773boczybqz3h2vspvvru42jysvizl77lky22ijaq' \
  -cOCID 'ocid1.compartment.oc1..aaaaaaaavpf3y4fxshi256hgzzlvphnzvz67p2sb5poychzvlw4aoil3yogq' \
  -walletDir "$ORACLE_HOME/dbs/opc_wallet" \
  -configFile "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora" \
  -bucket 'db_backup_full' \
  -enableArchiving TRUE \
  -archiveAfterBackup "1 day" \
  -retainAfterRestore "48 hours"

```


<img width="1109" height="321" alt="image" src="https://github.com/user-attachments/assets/34976c00-5435-4004-b8e7-827b3c58ed8e" />

### Download the rman.sh script and backup.rman scripts.

1.	Determine if this is Base DB or ExaCS and set a variable.
2.	Set the environment to communicate with the RMAN catalog on the Recovery Service.
3.	Set variables for logs and tag
4.	Set the KEEP time (this can be moved to passed variable if required).
5.	Backup the wallet file and upload it to a bucket
6.	Get a list of previous backups, and find the list of unique previous keep backups.
7.	Attempt to delete any keep backups that have expired.
8.	Create a new archival backup to object storage
9.	Add the logfile, the commands to catalog the backups
10.	Upload the log file to object storage.


Crie os diretorios : 

```
[oracle@hostvmy1-wlnlf ~]$ mkdir -p /home/oracle/archive_backups/scripts
[oracle@hostvmy1-wlnlf ~]$ mkdir -p /home/oracle/archive_backups/config
[oracle@hostvmy1-wlnlf ~]$ mkdir -p /home/oracle/archive_backups/logs
```


```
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

export KEEP_DAYS=60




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

#curl --request PUT --upload-file /tmp/${WALLET_TAR} https://objectstorage.us-ashburn-1.oraclecloud.com/p/G289ygr9_pBviy-5Z8M6w2f4Vw3qUBV55np7bWBYklNm6RkJtXKeIVpm-q0V_2zI/n/id20skavsofo/b/dbbackup_wallets/o/${ORACLE_UNQNAME}/${NOW}/${WALLET_TAR}

oci os object put -bn dbbackup_wallets --file /tmp/${WALLET_TAR} --name ${ORACLE_UNQNAME}/${NOW_WALLET}/${WALLET_TAR} -ns idi1o0a010nx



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

rman target / catalog /@dbrs log=/home/oracle/archive_backups/logs/${LOGFILE} cmdfile=/home/oracle/archive_backups/scripts/backup.rman using ${TAG} ${ORACLE_UNQNAME} ${KEEP_DAYS}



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

#curl --request PUT --upload-file  /home/oracle/archive_backups/logs/${LOGFILE}  https://objectstorage.us-ashburn-1.oraclecloud.com/p/eoEOva83Vodrqv1AgL1cVD4TtM5TT9FQMz_sM40s_z5-qsXX0hCFqFGI_BvvtRk-/n/id20skavsofo/b/dbbackup_logs/o/${ORACLE_UNQNAME}/${NOW}/${LOGFILE}

oci os object put -bn dbbackup_logs --file /home/oracle/archive_backups/logs/${LOGFILE} --name ${ORACLE_UNQNAME}/${NOW_WALLET}/${LOGFILE} -ns idi1o0a010nx



if test -f ${TAG_LIST}; then
  rm ${TAG_LIST}
fi

if test -f ${DELETE_FILE}; then
  rm ${DELETE_FILE}
fi
```


Esse seria o arquivo de backup do rman : 


```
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
    FORMAT '%d_KEEP_%T_%s_%p'
    KEEP UNTIL TIME 'SYSDATE+&3'
    TAG '&1';

  RESTORE DATABASE FROM TAG '&1' PREVIEW;

@/tmp/delete_list.temp
}
EXIT;


```

