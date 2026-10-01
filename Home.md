Welcome to the rman wiki!


## Criando os buckets 

Create bucket to manage the backup logs (db_backup_logs for example). This is the central location for all backup logs
Create a bucket to store the wallet backups (db_backup_wallets for example). This is the central location for all backup logs
Create a bucket to store the piece backups (db_backup_full for example). This is the central location for all backup pieces

<img width="1287" height="498" alt="image" src="https://github.com/user-attachments/assets/9d234d78-d1f5-4749-85c7-38015dcacbdc" />


## OCI RMAN MODULE 

Para o Oracle Database 19c, as bibliotecas SBT de backup em nuvem passaram a vir no próprio Oracle Home a partir do RU 19.27. Nessa versão, você as referencia pelo caminho do arquivo. A partir do 19.28, pode usar o alias oracle.oci na configuração do canal RMAN. https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-cloud-settings.html

Isso elimina o download separado da biblioteca SBT, mas não a configuração do acesso ao Object Storage: ainda precisamos preparar a autenticação, o wallet e o arquivo de configuração do módulo. 


A documentação indica a biblioteca SBT e o instalador oci_installer.zip no ORACLE_HOME; para OCI, o canal RMAN pode usar o alias oracle.oci. A referência de disponibilidade é o RU 23.8 ou posterior — a numeração dos RUs do 26ai ainda começa com 23, como 23.26.x. [docs.oracle.com](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/installing-backup-module-oracle-database-backup-cloud-service.html?utm_source=chatgpt.com)
No nosso procedimento, isso significa que não precisamos baixar a biblioteca separadamente. Ainda precisamos executar o instalador para criar o wallet e o arquivo de configuração que permitirão o acesso ao bucket.


<img width="653" height="129" alt="image" src="https://github.com/user-attachments/assets/dbe4b9a2-363d-4f69-ae07-131d407d319c" />


ls -1 "$ORACLE_HOME/lib" | egrep '^(oci_installer|opc_installer|az_setup|osbws_installer|ra_installer|opc_aarch64|osbws_aarch64|ra_aarch64)\.zip$'


<img width="1447" height="139" alt="image" src="https://github.com/user-attachments/assets/13f9bcc8-38ae-48ef-8909-12cbab2e7159" />
