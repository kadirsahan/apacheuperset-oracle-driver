# Oracle XE 21c Connection Guide for Apache Superset

## Oracle Database Details

- **Container Name**: oracle-xe-21c
- **Image**: gvenzl/oracle-xe:21
- **Host**: 172.17.0.1 (Docker bridge network - accessible from Kubernetes)
- **Port**: 1521
- **Service Names Available**:
  - `XE` - Container Database (CDB)
  - `XEPDB1` - Pluggable Database (PDB) - **Recommended**
  - `FREEPDB1` - Alternative Pluggable Database
  - `FREE` - Alternative Service

## Kubernetes Service Created

A Kubernetes Service has been created to expose Oracle to Superset:
- **Service Name**: `oracle-xe-external`
- **Namespace**: `superset`
- **DNS Name**: `oracle-xe-external.superset.svc.cluster.local`
- **Port**: 1521

## Step 1: Unlock SYSTEM Account or Create New User

The SYSTEM account is currently locked. Choose one of these options:

### Option A: Unlock SYSTEM Account

```bash
docker exec -it oracle-xe-21c sqlplus / as sysdba
```

Then run:
```sql
ALTER USER SYSTEM IDENTIFIED BY P@ssw0rd ACCOUNT UNLOCK;
EXIT;
```

### Option B: Create a New User (Recommended)

```bash
docker exec -it oracle-xe-21c sqlplus / as sysdba
```

Then run:
```sql
-- Connect to the pluggable database
ALTER SESSION SET CONTAINER = XEPDB1;

-- Create a new user for Superset
CREATE USER superset_user IDENTIFIED BY Superset123!;

-- Grant necessary privileges
GRANT CONNECT, RESOURCE TO superset_user;
GRANT CREATE SESSION TO superset_user;
GRANT SELECT ANY TABLE TO superset_user;
GRANT SELECT ANY DICTIONARY TO superset_user;

-- Optional: Grant DBA role if you need full access
-- GRANT DBA TO superset_user;

EXIT;
```

## Step 2: Apache Superset Connection Strings

### Using XEPDB1 (Pluggable Database - Recommended)

**With Service Name:**
```
oracle+oracledb://superset_user:Superset123!@oracle-xe-external.superset.svc.cluster.local:1521/?service_name=XEPDB1
```

**Or with SYSTEM account (after unlocking):**
```
oracle+oracledb://system:P@ssw0rd@oracle-xe-external.superset.svc.cluster.local:1521/?service_name=XEPDB1
```

### Using XE (Container Database)

```
oracle+oracledb://superset_user:Superset123!@oracle-xe-external.superset.svc.cluster.local:1521/?service_name=XE
```

### Using FREEPDB1 (Alternative PDB)

```
oracle+oracledb://superset_user:Superset123!@oracle-xe-external.superset.svc.cluster.local:1521/?service_name=FREEPDB1
```

## Step 3: Add Database Connection in Superset

1. Log in to Superset: http://superset.local
2. Navigate to: **Data → Databases**
3. Click **+ Database** button
4. Select **Oracle** from the list
5. Enter the connection string from above
6. Click **Test Connection**
7. If successful, click **Connect**

## Connection String Format Explained

```
oracle+oracledb://<username>:<password>@<host>:<port>/?service_name=<service>
```

- `oracle+oracledb://` - SQLAlchemy dialect for Oracle using oracledb driver
- `<username>` - Database username (e.g., superset_user, system)
- `<password>` - Database password
- `<host>` - Kubernetes service DNS name
- `<port>` - Oracle listener port (1521)
- `service_name` - Oracle service name (XEPDB1, XE, FREEPDB1)

## Troubleshooting

### Test Connection from Superset Pod

```bash
kubectl exec -n superset deployment/superset -- /app/.venv/bin/python -c "
import oracledb
conn = oracledb.connect(
    user='superset_user',
    password='Superset123!',
    dsn='oracle-xe-external.superset.svc.cluster.local:1521/XEPDB1'
)
print('Connection successful!')
print('Oracle version:', conn.version)
conn.close()
"
```

### Check Oracle Listener Status

```bash
docker exec oracle-xe-21c lsnrctl status
```

### Check Service Endpoint

```bash
kubectl get endpoints oracle-xe-external -n superset
```

## Security Notes

- Change default passwords immediately in production
- Use Kubernetes Secrets to store database credentials
- Consider using Oracle Wallet for secure credential storage
- Restrict user privileges to minimum required (principle of least privilege)

## Additional Resources

- Oracle connection documentation: https://python-oracledb.readthedocs.io/
- Superset database connections: https://superset.apache.org/docs/databases/installing-database-drivers
