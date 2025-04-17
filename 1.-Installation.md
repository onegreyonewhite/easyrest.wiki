### 📌 **How to Install EasyREST and Plugins via Binaries**

#### **Step 1: Download the Release Binaries from GitHub**
1. Determine your platform and architecture:
   ```bash
   uname -m && uname -s
   ```
   - `x86_64` → `amd64`  
   - `aarch64` → `arm64`  
   - `Linux`   → `linux`  
   - `Darwin`  → `darwin` (macOS)  

2. Set your architecture string:
   ```bash
   BIN_ARCH="linux-amd64"  # Change based on your system (e.g., darwin-arm64)
   ```

3. Download `easyrest-server` and all official plugins:
   ```bash
   # Core server
   curl -L -o easyrest-server \
     https://github.com/onegreyonewhite/easyrest/releases/latest/download/easyrest-server-$BIN_ARCH

   # Built‑in SQLite plugin
   curl -L -o easyrest-plugin-sqlite \
     https://github.com/onegreyonewhite/easyrest/releases/latest/download/easyrest-plugin-sqlite-$BIN_ARCH

   # MySQL plugin
   curl -L -o easyrest-plugin-mysql \
     https://github.com/onegreyonewhite/easyrest-plugin-mysql/releases/latest/download/easyrest-plugin-mysql-$BIN_ARCH

   # PostgreSQL plugin
   curl -L -o easyrest-plugin-postgres \
     https://github.com/onegreyonewhite/easyrest-plugin-postgres/releases/latest/download/easyrest-plugin-postgres-$BIN_ARCH

   # Redis cache plugin
   curl -L -o easyrest-plugin-redis \
     https://github.com/onegreyonewhite/easyrest-plugin-redis/releases/latest/download/easyrest-plugin-redis-$BIN_ARCH
   ```

4. Make all downloaded files executable:
   ```bash
   chmod +x easyrest-server \
            easyrest-plugin-sqlite \
            easyrest-plugin-mysql \
            easyrest-plugin-postgres \
            easyrest-plugin-redis
   ```

#### **Step 2: Choose an Installation Directory in `PATH`**
1. View your current `PATH` entries:
   ```bash
   echo $PATH | tr ':' '\n'
   ```
2. Common directories:
   - `/usr/local/bin` (requires `sudo`)
   - `$HOME/.local/bin` (no sudo needed)
3. Set your install directory, for example:
   ```bash
   INSTALL_DIR="$HOME/.local/bin"
   mkdir -p "$INSTALL_DIR"
   ```

#### **Step 3: Move Binaries to Your `PATH`**
```bash
mv easyrest-server           "$INSTALL_DIR/easyrest-server"
mv easyrest-plugin-sqlite    "$INSTALL_DIR/easyrest-plugin-sqlite"
mv easyrest-plugin-mysql     "$INSTALL_DIR/easyrest-plugin-mysql"
mv easyrest-plugin-postgres  "$INSTALL_DIR/easyrest-plugin-postgres"
mv easyrest-plugin-redis     "$INSTALL_DIR/easyrest-plugin-redis"
```

#### **Step 4: Verify Installation**
1. Ensure each binary is found:
   ```bash
   which easyrest-server
   which easyrest-plugin-sqlite
   which easyrest-plugin-mysql
   which easyrest-plugin-postgres
   which easyrest-plugin-redis
   ```
2. Check versions (if supported):
   ```bash
   easyrest-server --version
   easyrest-plugin-sqlite --version
   easyrest-plugin-mysql --version
   easyrest-plugin-postgres --version
   easyrest-plugin-redis --version
   ```

---

🚀 Now you can invoke **easyrest-server** and connect to any of the installed plugins simply by configuring your YAML or environment variables as described in the main documentation.