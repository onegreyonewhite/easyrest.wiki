## 🏁 Overview

This guide covers:

- 📥 Loading your config
- 🗂️ File structure
- 🔍 Plugin types
- 🔌 Declaring plugins
- ⚙️ Plugin attributes
- 🔄 Hot‑reload with SIGHUP
- 💡 Example configs

---

## 📥 Loading Your Configuration

Use **command‑line** or **environment variable**:

### 1.1 Command‑Line Flag

```bash
easyrest-server --config /path/to/config.yaml
```

### 1.2 Environment Variable

```bash
export ER_CONFIG_FILE="/path/to/config.yaml"
easyrest-server
```

_After `kill -SIGHUP <pid>`, EasyREST re‑reads all YAML files and applies changes._

---

## 🗂️ Configuration File Structure

Your `config.yaml` has four top‑level sections:

```yaml
# 1. Server Settings
port: 8080
default_timezone: "UTC"
access_log: false
check_scope: true
token_secret: "your-jwt-secret"

# 2. CORS (optional)
cors:
  enabled: true
  origins: ["*"]
  methods: ["GET", "POST", "PATCH", "DELETE", "OPTIONS"]
  headers: ["Content-Type", "Authorization"]
  max_age: 3600

# 3. TLS (optional)
tls_enabled: false
tls_cert_file: "/path/to/cert.pem"
tls_key_file:  "/path/to/key.pem"

# 4. Plugins
plugin_configs:          # external YAML files
  - ./plugins/db.yaml
  - ./plugins/cache.yaml

plugins:                 # inline plugin definitions
  sqlite_test:
    uri: "sqlite://./data/test.db"
    title: "Test SQLite DB"
  mysql_main:
    uri: "mysql://user:pass@host:3306/main"
    enable_cache: true
    cache_name: mysql_cache
  redis_cache:
    uri: "redis://cache:6379/0"
```

1️⃣ **Server Settings**: HTTP port, JWT, logs, scope checks  
2️⃣ **CORS & TLS**: opt‑in cross‑origin / HTTPS  
3️⃣ **plugin_configs**: split plugins into files  
4️⃣ **plugins**: declare DB & Cache instances  

---

## 🔍 Plugin Types

| Role         | Interface                  | Responsibilities                          |
|--------------|----------------------------|-------------------------------------------|
| **DBPlugin**    | `easyrest.DBPlugin`        | SELECT, INSERT, UPDATE, DELETE           |
| **CachePlugin** | `easyrest.CachePlugin`     | Store & retrieve ETag values              |

- **SQLite / MySQL / PostgreSQL** implement **both** interfaces  
- **Redis** implements **only** `CachePlugin`  

---

## 🔌 Declaring Plugins

### 4.1 Inline Definitions

```yaml
plugins:
  postgres_main:
    uri: "postgres://user:pass@host:5433/db?sslmode=disable"
    title: "Primary Postgres"
    enable_cache: true
    cache_name: postgres_main
    public:
      table: ["public_view"]
    exclude:
      table: ["internal_logs"]
```

- `uri`: selects binary by scheme  
- `title`: optional name in API docs  
- `enable_cache`: enable ETag support  
- `cache_name`: which plugin to use as cache  
- `public` / `exclude`: expose or hide resources  

### 4.2 External Plugin Files

**plugins/db.yaml**

```yaml
- name: orders
  uri: "sqlite:///data/orders.db"
  title: "Orders DB"
  enable_cache: true
  cache_name: orders_cache
```

**plugins/cache.yaml**

```yaml
- name: orders_cache
  uri: "postgres://cache_user:pass@cachehost:5433/cache_db"
```

Then in **config.yaml**:

```yaml
plugin_configs:
  - plugins/db.yaml
  - plugins/cache.yaml
```

---

## ⚙️ Plugin Attributes Reference

| Attribute      | Type              | Description                                         |
|---------------:|-------------------|-----------------------------------------------------|
| `uri`          | string            | Connection scheme & details                         |
| `title`        | string (opt.)     | Custom API doc title                                |
| `enable_cache` | boolean (opt.)    | Enable HTTP ETag caching                            |
| `cache_name`   | string (opt.)     | Name of the cache plugin instance                   |
| `public`       | object (opt.)     | `{ table: [...], func: [...] }`—resources public    |
| `exclude`      | object (opt.)     | `{ table: [...], func: [...] }`—resources hidden    |

---

## 🔄 Hot‑Reloading with SIGHUP

To apply config changes without downtime:

```bash
kill -SIGHUP $(pidof easyrest-server)
```

On `SIGHUP`, EasyREST:

- Re‑reads all YAML files  
- Starts new plugin instances  
- Updates settings of running plugins  
- Continues serving existing requests  

---

## 💡 Example Configurations

### 7.1 Single‑File, Inline Plugins

```yaml
port: 8080
token_secret: "secret"
plugins:
  sqlite_test:
    uri: "sqlite://./data/test.db"
  mysql_main:
    uri: "mysql://user:pass@host:3306/main"
    enable_cache: true
    cache_name: redis_cache
  redis_cache:
    uri: "redis://cache:6379/0"
```

### 7.2 Split Config: External Files

**config.yaml**

```yaml
port: 8080
token_secret: "secret"
plugin_configs:
  - plugins/db.yaml
  - plugins/cache.yaml
```

**plugins/db.yaml**

```yaml
---
name: mysql_main
uri: "mysql://user:pass@host:3306/main"
enable_cache: true
cache_name: mysql_cache
---
name: sqlite_test
uri: "sqlite:///data/test.db"
```

**plugins/cache.yaml**

```yaml
---
name: mysql_cache
uri: "mysql://user:pass@host:3306/main"
---
name: redis_cache
uri: "redis://cache:6379/0"
```

Use SIGHUP to reload:

```bash
kill -SIGHUP $(pidof easyrest-server)
```
