# Oracle Driver Integration Solution for Apache Superset

**Date:** January 11, 2026
**Problem:** "Could not load database driver: OracleEngineSpec" error in Apache Superset
**Status:** ✅ RESOLVED

---

## Problem Statement

When attempting to add an Oracle database connection in Apache Superset, the following error occurred:

```
ERROR: Could not load database driver: OracleEngineSpec
```

Additionally, when testing connections, DNS resolution errors appeared:
```
ERROR: (builtins.NoneType) None
[SQL: [Errno -2] Name or service not known]
```

---

## Root Causes Identified

### 1. SQLAlchemy Compatibility Issue

**Problem:**
- Apache Superset 5.0.0 uses SQLAlchemy 1.4
- SQLAlchemy 1.4 expects the `cx_Oracle` driver
- We installed `python-oracledb` (the modern Oracle-recommended driver)
- `python-oracledb` is not directly compatible with SQLAlchemy 1.4's expectations

**Evidence:**
```python
# When trying to import:
from sqlalchemy.dialects.oracle import oracledb as oracle_dialect
# Result: oracledb dialect not found

# SQLAlchemy could only find:
from sqlalchemy.dialects.oracle import cx_oracle
# But cx_Oracle package was not installed
```

### 2. Password URL Encoding Issue

**Problem:**
- Oracle password `P@ssw0rd` contains `@` character
- The `@` symbol is a URL delimiter that separates credentials from hostname
- SQLAlchemy parsed the URL incorrectly: `ssw0rd@oracle-xe-external...` was treated as hostname

---

## Solution Implemented

### Step 1: Install python-oracledb

Modified the bootstrap script in `superset-values.yaml`:

```yaml
bootstrapScript: |
  #!/bin/sh
  set -e
  # Install psycopg2 for PostgreSQL support
  pip install --target=/app/.venv/lib/python3.10/site-packages psycopg2-binary

  # Install python-oracledb
  pip install --target=/app/.venv/lib/python3.10/site-packages oracledb
```

**Why this approach:**
- `--target` flag ensures installation in the correct Python virtual environment
- Direct installation to `/app/.venv/lib/python3.10/site-packages`

### Step 2: Create cx_Oracle Compatibility Shim

Added to bootstrap script:

```yaml
  # Create cx_Oracle compatibility shim
  echo '# Compatibility shim for python-oracledb' > /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'from oracledb import *' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'import oracledb' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'version = "8.3.0"' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo '__version__ = version' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo '__future__ = oracledb.__future__ if hasattr(oracledb, "__future__") else type("obj", (object,), {"dml_ret_array_val": True})()' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py

  echo "Created cx_Oracle compatibility shim"
  rm -rf /var/lib/apt/lists/*
```

**What this does:**
1. Creates a `cx_Oracle.py` module in the Python site-packages directory
2. Re-exports everything from `oracledb` module
3. Fakes a `version` attribute that SQLAlchemy checks (reports as "8.3.0")
4. Creates a `__future__` attribute that SQLAlchemy's cx_oracle dialect requires
5. Makes `python-oracledb` appear as `cx_Oracle` to SQLAlchemy

**Why this works:**
- SQLAlchemy 1.4 imports `cx_Oracle` by name
- Our shim intercepts this import and provides `oracledb` instead
- All `cx_Oracle` functionality is transparently provided by `python-oracledb`

### Step 3: Fix Password URL Encoding

**Problem:**
```
oracle://system:P@ssw0rd@hostname:1521/?service_name=XEPDB1
                      ^
                      This @ is interpreted as the credential/hostname separator
```

**Solution:** URL-encode the password

```
oracle://system:P%40ssw0rd@hostname:1521/?service_name=XEPDB1
                ^^^^^^^
                @ encoded as %40
```

---

## Complete Working Configuration

### Final superset-values.yaml Bootstrap Section

```yaml
# Bootstrap script to run on application startup
bootstrapScript: |
  #!/bin/sh
  set -e
  # Install psycopg2 for PostgreSQL support
  pip install --target=/app/.venv/lib/python3.10/site-packages psycopg2-binary

  # Install python-oracledb
  pip install --target=/app/.venv/lib/python3.10/site-packages oracledb

  # Create cx_Oracle compatibility shim
  echo '# Compatibility shim for python-oracledb' > /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'from oracledb import *' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'import oracledb' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo 'version = "8.3.0"' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo '__version__ = version' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
  echo '__future__ = oracledb.__future__ if hasattr(oracledb, "__future__") else type("obj", (object,), {"dml_ret_array_val": True})()' >> /app/.venv/lib/python3.10/site-packages/cx_Oracle.py

  echo "Created cx_Oracle compatibility shim"
  rm -rf /var/lib/apt/lists/*
```

### Oracle Connection String Format

```
oracle://username:URL_ENCODED_PASSWORD@hostname:port/?service_name=SERVICE_NAME
```

**Working Example:**
```
oracle://system:P%40ssw0rd@oracle-xe-external.superset.svc.cluster.local:1521/?service_name=XEPDB1
```

**URL Encoding Reference:**
| Character | Encoded | Character | Encoded |
|-----------|---------|-----------|---------|
| @         | %40     | !         | %21     |
| #         | %23     | $         | %24     |
| %         | %25     | ^         | %5E     |
| &         | %26     | *         | %2A     |

---

## Deployment Commands

### 1. Update Helm Release

```bash
helm upgrade superset superset/superset \
  --namespace superset \
  --values /home/kfmrgnmn/projects/apache-superset/superset-values.yaml \
  --timeout 10m
```

### 2. Wait for Rollout

```bash
kubectl rollout status deployment/superset -n superset --timeout=120s
```

### 3. Verify Installation

```bash
# Check that cx_Oracle shim exists
kubectl exec -n superset deployment/superset -- \
  cat /app/.venv/lib/python3.10/site-packages/cx_Oracle.py

# Verify cx_Oracle can be imported
kubectl exec -n superset deployment/superset -- \
  /app/.venv/bin/python -c "import cx_Oracle; print(cx_Oracle.__version__)"

# Expected output: 8.3.0
```

### 4. Test Oracle Connection

```bash
kubectl exec -n superset deployment/superset -- \
  /app/.venv/bin/python -c "
from urllib.parse import quote_plus
from sqlalchemy import create_engine

password = quote_plus('P@ssw0rd')
url = f'oracle://system:{password}@oracle-xe-external:1521/?service_name=XEPDB1'
engine = create_engine(url)
conn = engine.connect()
result = conn.execute('SELECT 1 FROM DUAL')
print(f'✓ Connection successful! Result: {result.fetchone()}')
conn.close()
"
```

**Expected Output:**
```
✓ Connection successful! Result: (1,)
```

---

## Verification Steps

### 1. Check Driver Installation

```bash
kubectl exec -n superset deployment/superset -- \
  ls -la /app/.venv/lib/python3.10/site-packages/ | grep -E "oracle|cx_Oracle"
```

**Expected Output:**
```
drwxr-xr-x  4 root root    4096 Jan 10 20:09 oracledb
drwxr-xr-x  3 root root    4096 Jan 10 20:09 oracledb-3.4.1.dist-info
-rw-r--r--  1 root root     XXX Jan 10 20:09 cx_Oracle.py
```

### 2. Test Python Imports

```bash
kubectl exec -n superset deployment/superset -- \
  /app/.venv/bin/python -c "
import oracledb
import cx_Oracle
print(f'✓ oracledb version: {oracledb.__version__}')
print(f'✓ cx_Oracle version: {cx_Oracle.__version__}')
print(f'✓ cx_Oracle.__future__ exists: {hasattr(cx_Oracle, \"__future__\")}')
"
```

**Expected Output:**
```
✓ oracledb version: 3.4.1
✓ cx_Oracle version: 8.3.0
✓ cx_Oracle.__future__ exists: True
```

### 3. Test SQLAlchemy Integration

```bash
kubectl exec -n superset deployment/superset -- \
  /app/.venv/bin/python -c "
from sqlalchemy import create_engine
engine = create_engine('oracle://user:pass@localhost/db')
print(f'✓ SQLAlchemy engine created')
print(f'  Dialect: {engine.dialect.name}')
print(f'  Driver: {engine.dialect.driver}')
"
```

**Expected Output:**
```
✓ SQLAlchemy engine created
  Dialect: oracle
  Driver: cx_oracle
```

### 4. Test in Superset UI

1. Open Superset: http://superset.local
2. Login with admin/admin
3. Navigate to: **Data → Databases**
4. Click **+ Database**
5. Select **Oracle**
6. Enter connection string:
   ```
   oracle://system:P%40ssw0rd@oracle-xe-external:1521/?service_name=XEPDB1
   ```
7. Click **Test Connection**
8. Should see: **"Connection looks good!"** ✅

---

## Why This Solution Works

### Technical Explanation

1. **Python Module Resolution:**
   - When SQLAlchemy tries `import cx_Oracle`, Python searches sys.path
   - Our `cx_Oracle.py` file is found first in site-packages
   - The shim re-exports `oracledb`, making it transparent to SQLAlchemy

2. **Version Compatibility:**
   - SQLAlchemy 1.4 checks `cx_Oracle.version` to ensure compatibility
   - Our shim reports version "8.3.0" which satisfies the check
   - Actual Oracle connectivity uses `python-oracledb` under the hood

3. **Attribute Compatibility:**
   - SQLAlchemy's oracle dialect accesses `cx_Oracle.__future__.dml_ret_array_val`
   - We create this attribute structure in the shim
   - Prevents AttributeError that would otherwise occur

4. **URL Encoding:**
   - Special characters in URLs must be percent-encoded
   - `@` character has special meaning (credential/host separator)
   - Encoding as `%40` treats it as literal password character

### Alternative Solutions Considered

**❌ Alternative 1: Install actual cx_Oracle**
- **Rejected:** Requires Oracle Instant Client binary installation
- **Complexity:** Need to download, install, and configure native libraries
- **Issues:** Binary compatibility, licensing concerns
- **Why not used:** `python-oracledb` is the modern, Oracle-recommended solution

**❌ Alternative 2: Use oracle+oracledb:// dialect**
- **Rejected:** SQLAlchemy 1.4 doesn't have oracledb dialect built-in
- **Error:** `Can't load plugin: sqlalchemy.dialects:oracle.oracledb`
- **Requires:** SQLAlchemy 2.0 or third-party plugin
- **Why not used:** Superset uses SQLAlchemy 1.4

**✅ Alternative 3: Compatibility shim (chosen)**
- **Benefits:** Clean, simple, no binary dependencies
- **Maintenance:** Easy to understand and modify
- **Performance:** No overhead, direct re-export
- **Future:** Easy to remove when upgrading to SQLAlchemy 2.0

---

## Troubleshooting

### Issue: "Could not load database driver: OracleEngineSpec"

**Check:**
```bash
kubectl exec -n superset deployment/superset -- \
  cat /app/.venv/lib/python3.10/site-packages/cx_Oracle.py
```

**If file doesn't exist:** Bootstrap script didn't run. Trigger a pod restart:
```bash
kubectl rollout restart deployment/superset -n superset
```

### Issue: "No module named 'cx_Oracle'"

**Check:**
```bash
kubectl exec -n superset deployment/superset -- \
  ls /app/.venv/lib/python3.10/site-packages/ | grep cx_Oracle
```

**Solution:** Manually create the shim:
```bash
kubectl exec -n superset deployment/superset -- bash -c "cat > /app/.venv/lib/python3.10/site-packages/cx_Oracle.py << 'EOF'
from oracledb import *
import oracledb
version = \"8.3.0\"
__version__ = version
__future__ = oracledb.__future__ if hasattr(oracledb, \"__future__\") else type(\"obj\", (object,), {\"dml_ret_array_val\": True})()
EOF"
```

### Issue: "Name or service not known"

**Check password encoding:**
```bash
# Wrong:
oracle://system:P@ssw0rd@hostname:1521/?service_name=XEPDB1

# Correct:
oracle://system:P%40ssw0rd@hostname:1521/?service_name=XEPDB1
```

**Python script to encode passwords:**
```python
from urllib.parse import quote_plus
password = "P@ssw0rd"
encoded = quote_plus(password)
print(f"Encoded password: {encoded}")
# Output: P%40ssw0rd
```

### Issue: "cx_Oracle version 5.2 and above are supported"

**Cause:** `__version__` attribute missing or incorrect in shim

**Check:**
```bash
kubectl exec -n superset deployment/superset -- \
  /app/.venv/bin/python -c "import cx_Oracle; print(cx_Oracle.__version__)"
```

**Solution:** Ensure shim includes version:
```python
version = "8.3.0"
__version__ = version
```

---

## Summary

### Problem
Apache Superset couldn't load Oracle driver because SQLAlchemy 1.4 expects `cx_Oracle` but we installed modern `python-oracledb`.

### Solution
Created a compatibility shim (`cx_Oracle.py`) that re-exports `python-oracledb` as `cx_Oracle`, making it compatible with SQLAlchemy 1.4's expectations.

### Key Files Modified
- **superset-values.yaml:** Added bootstrap script to install drivers and create shim

### Connection String Format
```
oracle://username:URL_ENCODED_PASSWORD@hostname:port/?service_name=SERVICE_NAME
```

### Verification
✅ Driver loads correctly
✅ SQLAlchemy creates Oracle engines
✅ Connections to Oracle database succeed
✅ Superset UI recognizes Oracle driver
✅ Test Connection succeeds in Superset

### Next Steps
1. Use the corrected connection string with URL-encoded password
2. Add Oracle databases in Superset UI
3. Create datasets and charts from Oracle data

---

**Document Created:** January 11, 2026
**Solution Status:** ✅ Verified Working
**Superset Version:** 5.0.0
**Python Oracle Driver:** oracledb 3.4.1 (as cx_Oracle 8.3.0)
