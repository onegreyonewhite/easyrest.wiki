### 📌 **How to Install Binaries**

#### **Step 1: Download the Release Binary from GitHub**
Find the latest release on your project's **GitHub Releases** page. If your repository is `github.com/onegreyonewhite/easyrest`, the release page is:

👉 [https://github.com/onegreyonewhite/easyrest/releases](https://github.com/onegreyonewhite/easyrest/releases)

To download the correct binary for your system, first, determine your platform and architecture:

```bash
uname -m && uname -s
```
- `x86_64` → `amd64`
- `aarch64` → `arm64`
- `Linux` → `linux`
- `Darwin` → `darwin` (macOS)

Set your architecture string:

```bash
BIN_ARCH="linux-amd64"  # Change based on your system
```

Now download the binaries (replace `VERSION` with the latest version, e.g., `v1.2.3`):

```bash
curl -L -o easyrest-plugin-sqlite https://github.com/onegreyonewhite/easyrest/releases/latest/download/easyrest-plugin-sqlite-$BIN_ARCH
curl -L -o easyrest-server https://github.com/onegreyonewhite/easyrest/releases/latest/download/easyrest-server-$BIN_ARCH
```

Make them executable:
```bash
chmod +x easyrest-plugin-sqlite easyrest-server
```

#### **Step 2: Choose a Directory in `PATH`**
Check which directories are in your `PATH`:
```bash
echo $PATH | tr ':' '\n'
```
Common options include:
- `/usr/local/bin` (for all users, requires `sudo`)
- `$HOME/.local/bin` (for the current user only)

Set your installation directory:
```bash
INSTALL_DIR="$HOME/.local/bin"
```
Create the directory if it doesn’t exist:
```bash
mkdir -p "$INSTALL_DIR"
```

#### **Step 3: Move Binaries to `PATH`**
Move the downloaded binaries to your chosen directory:

```bash
mv easyrest-plugin-sqlite "$INSTALL_DIR/easyrest-plugin-sqlite"
mv easyrest-server "$INSTALL_DIR/easyrest-server"
```

#### **Step 4: Verify Installation**
Check if the binaries are accessible:
```bash
which easyrest-plugin-sqlite
which easyrest-server
```
Run the binaries to confirm they work (if a `--version` flag is available):
```bash
easyrest-server --version
```

That’s it! Now `easyrest-plugin-sqlite` and `easyrest-server` can be executed from anywhere. 🚀