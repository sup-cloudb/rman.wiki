# Backup de longa retenção no Object Storage a partir de um standby com ADG

> **Rascunho técnico para o blog Oracle.** Cenário: Oracle AI Database 26ai, *physical standby* de uma associação Data Guard na OCI, backups operacionais do primário protegidos pelo Autonomous Recovery Service (ARS) e cópia anual independente no OCI Object Storage. Os nomes, tempos e caminhos abaixo são exemplos a ajustar e validar no ambiente.

O backup de longa retenção pode ser executado na **standby**, transferindo a leitura dos datafiles para ela. O primário continua protegido pelo ARS conforme sua política operacional. Neste procedimento, o RMAN da standby utiliza o **Oracle Database Cloud Backup Module for OCI** para gravar diretamente em um bucket com regra de retenção. O bucket temporário recebe os metadados auxiliares do módulo. Trata-se de duas rotas SBT distintas: a biblioteca do Recovery Service e a biblioteca OCI; escolher a correta também será essencial na recuperação.

> **Ponto de atenção:** `KEEP` pode ser usado com o banco montado. A documentação afirma explicitamente que, **quando o banco está aberto**, o RMAN inclui automaticamente os archived redo logs necessários à consistência; ela não afirma, com essa frase, que uma physical standby montada seja sempre recuperável sem logs adicionais. Verifique os conjuntos gerados e valide a restauração antes de considerar o backup recuperável. [Referência da cláusula KEEP](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/keepOption.html).

## 1. Confirmar o cenário e registrar os dados de recuperação

Execute as consultas **na standby escolhida**; não assuma o papel do banco pelo nome da instância. Registre o `DBID`, a região, o `DB_UNIQUE_NAME`, o estado da standby e o estado de aplicação dos redo logs.

```sql
SELECT name, db_unique_name, dbid, database_role, open_mode
FROM v$database;

SELECT dest_id, status, recovery_mode, gap_status
FROM v$archive_dest_status
WHERE type = 'PHYSICAL';
```

Confira no OCI Console a associação Data Guard e a política de backup do primário no ARS. Para a demonstração abaixo, identificamos a standby como `DBNEW1_STBY`, usamos a região `ca-montreal-1` e definimos `KEEP_DAYS=365`. A duração real da regra de retenção do bucket deve ser aprovada junto com o período RMAN: **um bucket bloqueado por dez anos combinado com `KEEP UNTIL SYSDATE+365` cria prazos diferentes**, podendo impedir limpeza após o primeiro ano. A política do Object Storage, a disponibilidade de metadados RMAN e a expiração `KEEP` têm funções diferentes.

> **Captura sugerida:** associação Data Guard no Console, com os papéis dos bancos e a política ARS do primário; ocultar OCIDs e detalhes de rede.

## 2. Criar os buckets na região do backup

Crie previamente os buckets no compartimento selecionado. Use uma combinação dedicada por banco para as peças imutáveis e seus metadados temporários.

| Bucket de exemplo | Finalidade | Regra de retenção |
| --- | --- | --- |
| `db_backup_full` | Peças RMAN do backup anual | Sim, conforme o prazo definido para o projeto |
| `db_backup_metadata` | Metadados e arquivos temporários exigidos pelo módulo | **Não** |
| `db_backup_wallets` | Cópias protegidas da wallet TDE e material de recuperação | Conforme política específica de chaves |
| `db_backup_logs` | Logs, manifesto de handles e evidências | Conforme política de auditoria |

No bucket `db_backup_full`, crie a regra de retenção no Console (**Bucket → Resources → Retention Rules**) e confira seu período antes de bloqueá-la. Regra de retenção protege os objetos contra remoção; uma política de ciclo de vida pode transferi-los para a camada **Archive**. Arquivamento e imutabilidade não são sinônimos. O bucket `db_backup_metadata` não deve receber regras de retenção. [Buckets imutáveis e módulo Oracle](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/storing-backups-oci-immutable-buckets.html); [regras de retenção OCI](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usingretentionrules.htm).

Se for usar arquivamento automático, valide antes as permissões do serviço Object Storage para administrar objetos no compartimento e os efeitos da regra sobre **todos** os objetos já existentes no bucket. Faça o primeiro teste enquanto as peças ainda estão na camada Standard; a recuperação de objetos em Archive requer restauração da camada e acrescenta tempo ao teste. [Arquivamento automático](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/configuring-automatic-archival-oracle-cloud-infrastructure.html).

> **Captura sugerida:** os dois buckets, a regra de retenção do bucket de peças e a ausência de regras no bucket temporário.

## 3. Preparar a chave de API e instalar o módulo **na standby**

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
  -immutable-bucket 'db_backup_full' \
  -temp-metadata-bucket 'db_backup_metadata'
```

Os dois buckets já devem existir. A opção `-immutable-bucket` não cria automaticamente o bucket imutável; não passe `-bucket` juntamente com os dois parâmetros de imutabilidade. Verifique no arquivo gerado as linhas correspondentes a `OPC_CONTAINER` e `OPC_TEMP_CONTAINER`, sem publicar chaves ou o conteúdo da wallet. Proteja tanto o arquivo de configuração quanto a wallet gerada.

```bash
grep -E '^(OPC_CONTAINER|OPC_TEMP_CONTAINER|OPC_COMPARTMENT_ID)=' \
  "$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora"
```

> **Captura sugerida:** saída do instalador com as credenciais validadas e os parâmetros de bucket do arquivo `opc*.ora`, com os identificadores sensíveis ocultos.

## 4. Preparar a execução RMAN na standby

No exemplo anual, use `BACKUP AS COMPRESSED BACKUPSET DATABASE`, sem `INCREMENTAL LEVEL 0`. O backup completo independente evita depender da cadeia de incrementais do ARS. As instruções `SET` valem para esta sessão RMAN; não alteram persistentemente o `SHOW ALL`. A biblioteca `oracle.oci` é selecionada **explicitamente** nos canais desta execução.

Salve como `/home/oracle/archive_backups/scripts/backup_standby.rman`:

```rman
SET ENCRYPTION ON;
SET ENCRYPTION ALGORITHM 'AES256';
SET COMPRESSION ALGORITHM 'MEDIUM' OPTIMIZE FOR LOAD TRUE;

RUN {
  ALLOCATE CHANNEL ch1 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=&3)';
  ALLOCATE CHANNEL ch2 DEVICE TYPE SBT_TAPE PARMS
    'SBT_LIBRARY=oracle.oci,SBT_PARMS=(OPC_PFILE=&3)';

  BACKUP AS COMPRESSED BACKUPSET DATABASE
    FORMAT '%d_KEEP_%T_%s_%p'
    KEEP UNTIL TIME 'SYSDATE+&2'
    TAG '&1';
}

LIST BACKUP TAG '&1';
EXIT;
```

Os argumentos `&1`, `&2` e `&3` recebem, respectivamente, a tag, os dias de retenção e o caminho do `opc*.ora`. Ajuste a quantidade de canais após medir carga de I/O na standby, utilização da rede e atraso de aplicação do Data Guard. Confirme o direito de uso da compressão `MEDIUM` para a edição e o licenciamento em questão. A criptografia exige acesso às chaves adequadas para a restauração futura.

**Archived redo logs:** confira no `LIST BACKUP TAG` e no log RMAN se o comando `KEEP` gerou as peças de archived redo necessárias. O texto da documentação garante explicitamente o backup automático desses logs quando o banco está aberto; não use essa passagem para concluir sozinho qual é o resultado em uma physical standby montada. Se os logs exigidos no ensaio não estiverem disponíveis, planeje **uma cópia adicional no mesmo destino OCI**, sob a proteção temporal correspondente, e valide a faixa de SCNs/sequências em um teste de recuperação. O comando `BACKUP ARCHIVELOG ALL` pode servir para uma coleta inicial do conjunto disponível, mas pode copiar muitos logs e, isoladamente, não comprova que o último redo necessário já foi arquivado. Não acrescente `PLUS ARCHIVELOG` ao `BACKUP ... KEEP`: essa combinação é vedada. [Referência KEEP](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/keepOption.html); [sintaxe BACKUP](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/BACKUP.html).

**Control file:** ao executar `BACKUP ... KEEP`, o RMAN inclui o control file e o SPFILE nos conjuntos criados com os parâmetros do backup; **não cria um autobackup separado em decorrência desse comando**, mesmo se `CONFIGURE CONTROLFILE AUTOBACKUP ON` estiver ativo. Verifique em `LIST BACKUP OF CONTROLFILE` o handle e a mídia da peça resultante. Para recuperação sem catálogo, conserve o `DBID`, os identificadores das peças no OCI e o material de acesso; se seu plano também exigir um autobackup independente no formato `%F`, ele precisará ser planejado e identificado separadamente. Como o controle da standby é distinto do primário, ensaie o procedimento completo para o destino planejado. [Referência KEEP, notas sobre control file e autobackup](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/keepOption.html).

## 5. Executar e preservar um manifesto do backup

Crie os diretórios como usuário `oracle` e associe a execução ao **SID da instância standby**, depois de verificar o papel no passo 1. Substitua a conexão ao catálogo pela configuração aprovada para este Data Guard; o exemplo abaixo só usa `target /` para não depender das credenciais do ARS. Se já existir um catálogo central, avalie a conexão ao catálogo na standby sem modificar seu esquema, políticas ou canais. Salve este wrapper como `/home/oracle/archive_backups/scripts/rman_ltr.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077

export ORACLE_SID="${1:?Informe o SID da instancia standby}"
export ORAENV_ASK=NO
. oraenv >/dev/null

ROLE=$(sqlplus -s '/ as sysdba' <<'SQL'
SET HEADING OFF FEEDBACK OFF PAGESIZE 0 VERIFY OFF
SELECT database_role FROM v$database;
EXIT;
SQL
)
ROLE=$(printf '%s' "$ROLE" | tr -d '[:space:]')
if [[ "$ROLE" != "PHYSICALSTANDBY" ]]; then
  printf 'Papel inesperado: %s; backup nao iniciado.\n' "$ROLE" >&2
  exit 1
fi

BASE=/home/oracle/archive_backups
mkdir -p "$BASE/logs"
KEEP_DAYS=365
TAG="KEEP_${ORACLE_SID}_$(date +%Y%m%d)"
OPC_PFILE="$ORACLE_HOME/dbs/opc${ORACLE_SID}.ora"
LOGFILE="$BASE/logs/${TAG}.log"
MANIFEST="$BASE/logs/${TAG}.manifest.txt"
test -r "$OPC_PFILE"

rman target / \
  cmdfile="$BASE/scripts/backup_standby.rman" \
  log="$LOGFILE" \
  using "$TAG" "$KEEP_DAYS" "$OPC_PFILE"

if grep -Eq '^(RMAN-0[356]|ORA-[0-9]{5}:)' "$LOGFILE"; then
  printf 'Revise as falhas em %s\n' "$LOGFILE" >&2
  exit 1
fi

sqlplus -s '/ as sysdba' > "$MANIFEST" <<SQL
SET HEADING ON FEEDBACK OFF LINESIZE 250 PAGESIZE 100
SELECT dbid, db_unique_name, database_role FROM v\$database;
SELECT handle, tag, status
FROM v\$backup_piece
WHERE tag = UPPER('$TAG')
ORDER BY handle;
EXIT;
SQL
printf 'Backup: %s\nManifesto: %s\n' "$LOGFILE" "$MANIFEST"
```

Execute primeiro manualmente com `chmod 700 /home/oracle/archive_backups/scripts/rman_ltr.sh` e `/home/oracle/archive_backups/scripts/rman_ltr.sh <SID_DA_STANDBY>`. Examine o log: canais devem identificar a **Oracle Database Backup Service Library**, conclusão das peças SBT, tag, prazo `KEEP`, destino de mídia e eventuais `ORA-`/`RMAN-`. O wrapper registra erros RMAN e os handles, mas **não** equivale a um teste de recuperação ou garante sozinho que wallet, control file e archived logs estejam preservados. Complemente os alertas e o envio seguro do manifesto/log à solução de monitoramento do ambiente.

Registre em um manifesto protegido: `DBID`, `DB_UNIQUE_NAME`, região, bucket, data, tag, duração `KEEP`, handles do control file e das demais peças, versão do banco e do módulo, caminho do `opc*.ora` e local da wallet TDE. Se você também criar um autobackup independente, registre seu formato e handle. Para obter handles, na standby:

```sql
SET LINESIZE 250 PAGESIZE 100
SELECT handle, tag, status
FROM v$backup_piece
WHERE tag = UPPER('<TAG_DO_BACKUP>')
ORDER BY handle;
```

Esse `SELECT` **apenas imprime dados**. Ele não executa `CATALOG DEVICE TYPE SBT_TAPE`. Enquanto o catálogo ou control file conservar os registros, o RMAN já conhece as peças. Se os registros forem perdidos, use os handles preservados para recatalogar com um canal que aponte explicitamente para `oracle.oci`; uma sessão que usa por padrão a biblioteca do ARS (`libra.so`) tentará encontrar a peça no serviço errado. Também existem procedimentos documentados de extração de metadados do Object Storage. [Metadados de backup no serviço](https://docs.oracle.com/en/cloud/paas/db-backup-cloud/csdbb/backing-oracle-database-backup-cloud-service.html).

## 6. Guardar a wallet e verificar a recuperação

Guarde separadamente a **wallet TDE do banco**, a wallet criada pelo módulo OCI, a chave ou o método de autenticação OCI, os arquivos de configuração e o manifesto. A wallet TDE da standby pode usar caminhos diferentes dos do primário; confirme a localização real com a administração do banco antes de copiar. Restrinja o acesso ao bucket de chaves. Evite publicar URLs de *pre-authenticated requests* (PAR): quem possuir uma PAR com permissão de gravação pode usá-la dentro de seu escopo enquanto estiver válida. Se uma PAR real tiver sido inserida em um script distribuído, revogue-a e crie outra. Para envio automatizado de wallet e logs, use uma identidade OCI com permissões restritas e valide a ferramenta de upload escolhida (por exemplo, OCI CLI).

Antes da automação anual, faça um ensaio **em ambiente isolado**, inicialmente enquanto os objetos estiverem na camada Standard, e depois repita após arquivamento para medir o prazo de restauração da camada. O ensaio deve usar o mesmo `opc*.ora`/módulo e a wallet TDE recuperada; testar somente `RESTORE ... PREVIEW` informa seleção de peças, mas não prova a leitura completa nem que o banco abrirá.

No RMAN do ambiente de teste, aloque canais OCI explicitamente e use `RESTORE DATABASE FROM TAG '<TAG>' VALIDATE` (adapte à topologia, ao catálogo e aos arquivos de controle disponíveis). Para uma prova completa, restaure control file, datafiles e redo necessário e execute a recuperação até um SCN verificável. Se precisar recatalogar uma peça, faça-o **com o módulo OCI** e um handle preservado, conforme a sintaxe testada para sua versão. Documente a faixa de archived logs utilizada e o resultado da abertura do banco. Uma recuperação do **primário** a partir de peças geradas na standby requer planejamento específico de control file, arquivos e identidade Data Guard.

> **Captura sugerida:** trecho do `LIST BACKUP` com o campo `Media` apontando para Object Storage, a peça que contém o control file e evidências do teste de restauração.

## 7. Agendar somente após o ensaio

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
