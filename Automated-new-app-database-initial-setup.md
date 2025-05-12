
# Scripts

## init_app_db_with_postgres.ps1

```bat
@echo off
REM Temporarily disable delayed expansion to handle passwords with '!'
setlocal DISABLEDELAYEDEXPANSION

:: === Input parameters ===
set "ENV=%~1"
set "DB_HOST=%~2"
set "DB_PORT=%~3"
set "MASTER_USER=%~4"
set "MASTER_PASSWORD=%~5"
set "APP_USER=%~6"
set "APP_USER_PASSWORD=%~7"
set "DB_NAME=%~8"
set "SCHEMA=%~9"

:: === Default schema and port if not provided ===
if "%SCHEMA%"=="" set "SCHEMA=public"
if "%DB_PORT%"=="" set "DB_PORT=5432"

:: === Validate parameters ===
if "%ENV%"=="" goto :usage
if "%DB_HOST%"=="" goto :usage
if "%MASTER_USER%"=="" goto :usage
if "%MASTER_PASSWORD%"=="" goto :usage
if "%APP_USER%"=="" goto :usage
if "%APP_USER_PASSWORD%"=="" goto :usage
if "%DB_NAME%"=="" goto :usage

:: === Export password for psql ===
set "PGPASSWORD=%MASTER_PASSWORD%"

echo.
echo === Applying PostgreSQL Setup for [%ENV%] ===
echo Database: %DB_NAME%
echo Host: %DB_HOST%:%DB_PORT%
echo Schema: %SCHEMA%
echo --------------------------------------------

:: === Step 1: Check if database exists ===
for /f "delims=" %%i in ('psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d postgres -t -A -c "SELECT 1 FROM pg_database WHERE datname = '%DB_NAME%';"') do set "DB_EXISTS=%%i"

if "%DB_EXISTS%"=="" (
    echo Database '%DB_NAME%' does not exist. Creating...
    psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d postgres -c "CREATE DATABASE \"%DB_NAME%\" OWNER \"%MASTER_USER%\" ENCODING = 'UTF8' LC_COLLATE = 'en_US.UTF-8' LC_CTYPE = 'en_US.UTF-8' TEMPLATE = template0;"
    if errorlevel 1 (
        echo Failed to create database.
        exit /b 1
    )
) else (
    echo Database '%DB_NAME%' already exists.
)

:: === Step 2: Create user if not exists ===
psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "DO $$ BEGIN IF NOT EXISTS (SELECT FROM pg_catalog.pg_roles WHERE rolname = '%APP_USER%') THEN EXECUTE format('CREATE ROLE %%I LOGIN PASSWORD %%L', '%APP_USER%', '%APP_USER_PASSWORD%'); END IF; END $$;"
if errorlevel 1 (
    echo Failed to create user.
    exit /b 1
)

:: === Step 3: Grant permissions ===
psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "GRANT USAGE ON SCHEMA \"%SCHEMA%\" TO \"%APP_USER%\";" || exit /b 1
psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA \"%SCHEMA%\" TO \"%APP_USER%\";" || exit /b 1
psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "ALTER DEFAULT PRIVILEGES IN SCHEMA \"%SCHEMA%\" GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO \"%APP_USER%\";" || exit /b 1

:: === Step 4: Grant/revoke CREATE based on env ===
if /I "%ENV%"=="TST" (
    echo Granting CREATE ON SCHEMA...
    psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "GRANT CREATE ON SCHEMA \"%SCHEMA%\" TO \"%APP_USER%\";" || exit /b 1
) else (
    echo Revoking CREATE ON SCHEMA...
    psql -U "%MASTER_USER%" -h "%DB_HOST%" -p "%DB_PORT%" -d "%DB_NAME%" -c "REVOKE CREATE ON SCHEMA \"%SCHEMA%\" FROM \"%APP_USER%\";" || exit /b 1
)

echo.
echo Database and permissions configured successfully.
endlocal
exit /b 0

:usage
echo Usage:
echo   .\init_app_db_with_postgres.bat [TST|ACC|PRD] DB_HOST [DB_PORT] MASTER_USER MASTER_PWD APP_USER APP_PWD DB_NAME [SCHEMA]
exit /b 1
```

---
## init_app_db_with_postgres.ps1

```powershell
param (
    [Parameter(Mandatory=$true)][ValidateSet("TST","ACC","PRD")]
    [string]$Env,

    [Parameter(Mandatory=$true)]
    [string]$DbHost,

    [int]$Port = 5432,

    [Parameter(Mandatory=$true)]
    [string]$MasterUser,

    [Parameter(Mandatory=$true)]
    [string]$MasterPassword,

    [Parameter(Mandatory=$true)]
    [string]$AppUser,

    [Parameter(Mandatory=$true)]
    [string]$AppUserPassword,

    [Parameter(Mandatory=$true)]
    [string]$DbName,

    [string]$Schema = "public"
)

# Set the PostgreSQL password for psql
$env:PGPASSWORD = $MasterPassword

Write-Host "`n=== Applying PostgreSQL Setup for [$Env] ===" -ForegroundColor Cyan
Write-Host "Database: $DbName | Host: $DbHost`:$Port | Schema: $Schema"
Write-Host "--------------------------------------------`n"

function Invoke-Psql {
    param(
        [string]$Database,
        [string]$Sql
    )
    & psql -U $MasterUser -h $DbHost -p $Port -d $Database -v ON_ERROR_STOP=1 -c $Sql
    if ($LASTEXITCODE -ne 0) { throw }
}

# Step 1: Check and create database
$dbExistsSql = "SELECT 1 FROM pg_database WHERE datname = '$DbName';"
$dbCheckOutput = & psql -U $MasterUser -h $DbHost -p $Port -d postgres -t -A -c $dbExistsSql
if ($LASTEXITCODE -ne 0) {
    Write-Error "
    Failed to check if database exists. Aborting."
    exit 1
}
if (-not $dbCheckOutput) {
    Write-Host "Database '$DbName' does not exist. Creating..." -ForegroundColor Yellow
    $createDbSql = "CREATE DATABASE `"$DbName`" OWNER `"$MasterUser`" ENCODING 'UTF8' LC_COLLATE 'en_US.UTF-8' LC_CTYPE 'en_US.UTF-8' TEMPLATE template0;"
    Invoke-Psql -Database postgres -Sql $createDbSql
} else {
    Write-Host "Database '$DbName' already exists." -ForegroundColor Gray
}

# Step 2: Create user if not exists
$userExistsSql = "SELECT 1 FROM pg_roles WHERE rolname = '$AppUser';"
$userExists = & psql -U $MasterUser -h $DbHost -p $Port -d postgres -t -A -c $userExistsSql
if ($LASTEXITCODE -ne 0) {
    Write-Error "Failed to check if user exists. Aborting."
    exit 1
}
if (-not $userExists) {
    Write-Host "Creating user '$AppUser'..." -ForegroundColor Yellow
    $createUserSql = "CREATE ROLE `"$AppUser`" LOGIN PASSWORD '$AppUserPassword';"
    Invoke-Psql -Database postgres -Sql $createUserSql
} else {
    Write-Host "User '$AppUser' already exists." -ForegroundColor Gray
}

# Step 3: Grant permissions
$grantUsageSql = "GRANT USAGE ON SCHEMA `"$Schema`" TO `"$AppUser`";"
$grantDmlSql = "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA `"$Schema`" TO `"$AppUser`";"
$alterDefaultSql = "ALTER DEFAULT PRIVILEGES IN SCHEMA `"$Schema`" GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO `"$AppUser`";"
Invoke-Psql -Database $DbName -Sql $grantUsageSql
Invoke-Psql -Database $DbName -Sql $grantDmlSql
Invoke-Psql -Database $DbName -Sql $alterDefaultSql

# Step 4: Grant or revoke CREATE
if ($Env -eq 'TST') {
    Write-Host "Granting CREATE on schema..." -ForegroundColor Green
    $grantCreateSql = "GRANT CREATE ON SCHEMA `"$Schema`" TO `"$AppUser`";"
    Invoke-Psql -Database $DbName -Sql $grantCreateSql
} else {
    Write-Host "Revoking CREATE on schema..." -ForegroundColor Yellow
    $revokeCreateSql = "REVOKE CREATE ON SCHEMA `"$Schema`" FROM `"$AppUser`";"
    Invoke-Psql -Database $DbName -Sql $revokeCreateSql
}

Write-Host "Database and permissions configured successfully." -ForegroundColor Green
```
---

## init_app_db_with_postgres.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

# init_app_db.sh: Create PostgreSQL DB, user, and permissions per environment
# Usage: init_app_db.sh --env TST --dbhost HOST [--port PORT] --master-user USER --master-password PWD \
#                        --app-user USER --app-password PWD --db-name NAME [--schema SCHEMA]

usage() {
  cat <<EOF
Usage:
  $0 \
    --env ENV[TST|ACC|PRD] \
    --dbhost HOST \
    [--port PORT] \
    --master-user USER \
    --master-password PWD \
    --app-user USER \
    --app-password PWD \
    --db-name NAME \
    [--schema SCHEMA]

Options:
  --env             Environment (TST, ACC, PRD)
  --dbhost          PostgreSQL host or IP
  --port            PostgreSQL port (default: 5432)
  --master-user     Superuser name (e.g., postgres)
  --master-password Superuser password
  --app-user        Application user name
  --app-password    Application user password
  --db-name         Target database name
  --schema          Schema name (default: public)
EOF
  exit 1
}

# Default values
Port=5432
Schema="public"

# Parse named parameters
while [[ $# -gt 0 ]]; do
  case "$1" in
    --env)          Env=$2; shift 2;;
    --dbhost)       DbHost=$2; shift 2;;
    --port)         Port=$2; shift 2;;
    --master-user)  MasterUser=$2; shift 2;;
    --master-password) MasterPassword=$2; shift 2;;
    --app-user)     AppUser=$2; shift 2;;
    --app-password) AppUserPassword=$2; shift 2;;
    --db-name)      DbName=$2; shift 2;;
    --schema)       Schema=$2; shift 2;;
    *)
      echo "Unknown parameter: $1" >&2
      usage;;
  esac
done

# Validate required parameters
for param in Env DbHost MasterUser MasterPassword AppUser AppUserPassword DbName; do
  if [[ -z "${!param:-}" ]]; then
    echo "ERROR: --${param,,} is required" >&2
    usage
  fi
  if [[ "${!param}" =~ [[:space:]] ]]; then
    echo "ERROR: --${param,,} must not contain spaces" >&2
    usage
  fi
done

# Validate ENV
if [[ ! $Env =~ ^(TST|ACC|PRD)$ ]]; then
  echo "ERROR: --env must be one of TST, ACC, PRD" >&2
  usage
fi

# Export password for psql
export PGPASSWORD="$MasterPassword"

echo -e "\n=== Applying PostgreSQL Setup for [$Env] ==="
echo "Database: $DbName | Host: $DbHost:$Port | Schema: $Schema"
echo -e "--------------------------------------------\n"

# Step 1: Check and create database
if ! psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d postgres -tAc "SELECT 1 FROM pg_database WHERE datname='$DbName';" | grep -q 1; then
    echo "Database '$DbName' does not exist. Creating..."
    psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d postgres -v ON_ERROR_STOP=1 -c \
        "CREATE DATABASE \"$DbName\" OWNER \"$MasterUser\" ENCODING 'UTF8' LC_COLLATE 'en_US.UTF-8' LC_CTYPE 'en_US.UTF-8' TEMPLATE template0;"
else
    echo "Database '$DbName' already exists."
fi

# Step 2: Create user if not exists
if ! psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d postgres -tAc "SELECT 1 FROM pg_roles WHERE rolname='$AppUser';" | grep -q 1; then
    echo "Creating user '$AppUser'..."
    psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d postgres -v ON_ERROR_STOP=1 -c \
        "CREATE ROLE \"$AppUser\" LOGIN PASSWORD '$AppUserPassword';"
else
    echo "User '$AppUser' already exists."
fi

# Step 3: Grant permissions
psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d "$DbName" -v ON_ERROR_STOP=1 -c \
    "GRANT USAGE ON SCHEMA \"$Schema\" TO \"$AppUser\";"
psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d "$DbName" -v ON_ERROR_STOP=1 -c \
    "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA \"$Schema\" TO \"$AppUser\";"
psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d "$DbName" -v ON_ERROR_STOP=1 -c \
    "ALTER DEFAULT PRIVILEGES IN SCHEMA \"$Schema\" GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO \"$AppUser\";"

# Step 4: Grant or revoke CREATE
if [[ "$Env" == "TST" ]]; then
    echo "Granting CREATE on schema..."
    psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d "$DbName" -v ON_ERROR_STOP=1 -c \
        "GRANT CREATE ON SCHEMA \"$Schema\" TO \"$AppUser\";"
else
    echo "Revoking CREATE on schema..."
    psql -U "$MasterUser" -h "$DbHost" -p "$Port" -d "$DbName" -v ON_ERROR_STOP=1 -c \
        "REVOKE CREATE ON SCHEMA \"$Schema\" FROM \"$AppUser\";"
fi

echo -e "\n✅ Database and permissions configured successfully."

```
---

# Azure DevOps CI Pipeline: Manual Triggered DB Initialization

This pipeline uses **runtime parameters** and **environment‑scoped variable groups** to initialize PostgreSQL databases for TST, ACC, or PRD. It supports both Linux and Windows self‑hosted agents.

```yaml
trigger: none  # Manual trigger only

parameters:
  - name: Env
    type: string
    default: TST
    values:
      - TST
      - ACC
      - PRD
  - name: AgentOS
    type: string
    default: linux
    values:
      - linux
      - windows
  - name: DbGroup
    type: string
    default: TST-Db-Credentials
    values:
      - TST-Db-Credentials
      - ACC-Db-Credentials
      - PRD-Db-Credentials

variables:
  - group: ${{ parameters.DbGroup }}

stages:
- stage: InitDB
  displayName: "Initialize $(Env) Database"
  jobs:
    - deployment: DeployToTarget
      displayName: "Deploy to $(Env)"
      environment: $(Env)  # maps to Azure DevOps Server environment
      strategy:
        runOnce:
          deploy:
            steps:
            - checkout: self

            - ${{ if eq(parameters.AgentOS, 'windows') }}:
              - task: PowerShell@2
                displayName: PowerShell: Init DB
                inputs:
                  targetType: 'filePath'
                  filePath: 'scripts/database/init_app_db_with_postgres.ps1'
                  arguments: |
                    -Env ${{ parameters.Env }} \
                    -DbHost $DB_HOST \
                    -Port $DB_PORT \
                    -MasterUser $MASTER_USER \
                    -MasterPassword "$MASTER_PASSWORD" \
                    -AppUser $APP_USER \
                    -AppUserPassword "$APP_PASSWORD" \
                    -DbName $DB_NAME \
                    -Schema $SCHEMA
                pwsh: true

            - ${{ if eq(parameters.AgentOS, 'linux') }}:
              - task: Bash@3
                displayName: Bash: Init DB
                inputs:
                  targetType: 'filePath'
                  filePath: 'scripts/database/init_app_db.sh'
                  arguments: |
                    --env ${{ parameters.Env }} \
                    --dbhost $DB_HOST \
                    --port $DB_PORT \
                    --master-user $MASTER_USER \
                    --master-password "$MASTER_PASSWORD" \
                    --app-user $APP_USER \
                    --app-password "$APP_PASSWORD" \
                    --db-name $DB_NAME \
                    --schema $SCHEMA

```

### Release Pipeline with Deployment Stages

Alternatively, in **Azure DevOps Server**, you can use a **classic release pipeline** with three stages—**TST**, **ACC**, **PRD**—each linked to the corresponding **environment** and **deployment target** (self‑hosted agents tagged for that environment). Configure each stage to run the same scripts but select the appropriate variable group and target server.

---

This setup:

1. Uses **environments** in Azure DevOps Server to target specific self‑hosted agents or Kubernetes clusters.
2. Employs **deployment jobs** in YAML for clear stage separation and approval gates.
3. Allows **manual triggering** with parameterized environment, OS, and credential group.

---
# Azure DevOps CD Pipeline
---

## Classic Release Pipeline Configuration (Azure DevOps Server UI)

If you prefer a **classic release pipeline**, follow these steps in the Azure DevOps Server UI:

1. **Create a Release Pipeline**

   * Go to **Pipelines > Releases** and click **New pipeline**.
   * Choose an **Empty job** template.

2. **Define Environments (Stages)**

   * Rename **Stage 1** to **TST**, add a second stage for **ACC**, and a third for **PRD** by clicking the **+**.
   * For each stage, click the stage name and set the **Agent pool** to your self‑hosted pool for that environment (e.g. `SelfHosted-Linux` for TST, `SelfHosted-Windows` for ACC, etc.).

3. **Link Variable Groups**

   * In the **Variables** tab of each stage, click **Variable groups**, then **Link variable group** and select the corresponding group (`TST-Db-Credentials`, `ACC-Db-Credentials`, `PRD-Db-Credentials`). This makes secrets available as pipeline variables.

4. **Add Tasks to Each Stage**

   * Click on the first stage (**TST**) and then **Add a task**.
   * For **TST** (Linux):

     * Choose **Bash** task.
     * Set **Script Path** to `scripts/database/init_app_db.sh`.
     * In **Arguments**, set:

       ```text
       --env TST --dbhost $(DB_HOST) --port $(DB_PORT) \
       --master-user $(MASTER_USER) --master-password "$(MASTER_PASSWORD)" \
       --app-user $(APP_USER) --app-password "$(APP_PASSWORD)" \
       --db-name $(DB_NAME) --schema $(SCHEMA)
       ```
   * For **ACC** (Windows):

     * Choose **PowerShell** task.
     * Set **Type** to **File Path** and point to `scripts/database/init_app_db_with_postgres.ps1`.
     * In **Arguments**, set:

       ```text
       -Env ACC -DbHost $(DB_HOST) -Port $(DB_PORT) \
       -MasterUser $(MASTER_USER) -MasterPassword "$(MASTER_PASSWORD)" \
       -AppUser $(APP_USER) -AppUserPassword "$(APP_PASSWORD)" \
       -DbName $(DB_NAME) -Schema $(SCHEMA)
       ```
   * Repeat for **PRD** stage (Linux or Windows as configured).

5. **Configure Pre‑Deployment Approvals (Optional)**

   * Click the lightning bolt icon on each environment card to set **Approvals** or **Gates** (e.g., require sign‑off before creating PRD database).

6. **Save and Create Release**

   * Click **Save**, then **Create release**.
   * In the **Create a new release** dialog, select the stages to deploy (environments) and click **Create**.

7. **Monitor and Verify**

   * Expand the release and click each stage to view logs.
   * Ensure the database and user are created and permissions applied as expected.

---

# Manual Usage Of The Scripts

* Make sure `psql` is installed and available in your system `PATH`.
* **📌 Explanation of arguments**

    | Argument               | Example Value         | Description                                      |
    | ---------------------- | --------------------- | ------------------------------------------------ |
    | `TST`                  | `TST` / `ACC` / `PRD` | Environment name (affects permission logic)      |
    | `localhost`            | `localhost` or IP     | PostgreSQL host                                  |
    | `5859`                 | `5432`, `5859`, etc.  | PostgreSQL port (default: 5432)                  |
    | `postgres`             |                       | Master (admin) user                              |
    | `"MasterPassword123"`  |                       | Password for master user                         |
    | `tst_app_user`             |                       | The application user to be created or configured |
    | `"AppUserPassword123"` |                       | Password for the application user                |
    | `tst_fin_app_db`            |                       | Target database name                             |
    | `public` (optional)    |                       | Schema (default is `public`)                     |

---

## ✅ Batch Script (Windows Command Prompt => CMD)

To use the **batch script version** I gave earlier, here’s the command you would run from a Windows command prompt (`cmd.exe`) or or **Developer Command Prompt**. Do **not** run in PowerShell (use `.ps1` instead) or inside a `.bat` file:

```cmd
.\init_app_db_with_postgres.bat TST localhost 5859 postgres MasterPassword123 tst_app_user AppUserPassword123 tst_fin_app_db public
```



### ✅ Before running

* Make sure `psql` is installed and available in your system `PATH`.
* Save the script as `init_app_db_with_postgres.bat`.
* Ensure any passwords containing special characters are correctly quoted or escaped.

---

## ✅ PowerShell Script (Windows or Azure DevOps agent)

```powershell
.\init_app_db_with_postgres.ps1 `
    -Env TST `
    -DbHost localhost `
    -Port 5859 `
    -MasterUser postgres `
    -MasterPassword 'MasterPassword123' `
    -AppUser tst_app_user `
    -AppUserPassword 'AppUserPassword123' `
    -DbName tst_fin_app_db `
    -Schema public
```

> 💡 Tip: You can run this in **PowerShell terminal** or **PowerShell Core**, locally or on a Windows server.

---

## ✅ Bash Script (Linux/macOS/Docker)

```bash
chmod +x init_app_db_with_postgres.sh
```

```bash
./init_app_db_with_postgres.sh \
  --env TST \
  --dbhost localhost \
  --port 5859 \
  --master-user postgres \
  --master-password 'MasterPassword123' \
  --app-user tst_app_user \
  --app-password 'AppUserPassword123' \
  --db-name tst_fin_app_db \
  --schema public
```

> 💡 Works in **Linux shell**, **macOS Terminal**, **WSL**, or Docker containers with PostgreSQL tools installed.

