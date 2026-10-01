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
