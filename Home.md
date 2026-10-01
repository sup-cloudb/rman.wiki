Welcome to the rman wiki!


## Criando os buckets 

Create bucket to manage the backup logs (db_backup_logs for example). This is the central location for all backup logs
Create a bucket to store the wallet backups (db_backup_wallets for example). This is the central location for all backup logs
Create a bucket to store the piece backups (db_backup_full for example). This is the central location for all backup pieces

<img width="1287" height="498" alt="image" src="https://github.com/user-attachments/assets/9d234d78-d1f5-4749-85c7-38015dcacbdc" />


## OCI RMAN MODULE 

Para o Oracle Database 19c, as bibliotecas SBT de backup em nuvem passaram a vir no próprio Oracle Home a partir do RU 19.27. Nessa versão, você as referencia pelo caminho do arquivo. A partir do 19.28, pode usar o alias oracle.oci na configuração do canal RMAN. https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-cloud-settings.html

Isso elimina o download separado da biblioteca SBT, mas não a configuração do acesso ao Object Storage: ainda precisamos preparar a autenticação, o wallet e o arquivo de configuração do módulo. Para o nosso passo a passo, vale confirmar primeiro o RU exato do banco.