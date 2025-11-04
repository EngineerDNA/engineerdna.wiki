# Installation

EngineerDNA is distributed as a single binary with no dependencies. Choose your platform below.

---

## macOS

### Using Homebrew (Recommended)

```bash
brew install engineerdna
```

### Manual Installation

1. Download the latest release:
   ```bash
   curl -LO https://github.com/yourusername/engineerdna/releases/latest/download/engineerdna-darwin-amd64
   ```

2. Make it executable:
   ```bash
   chmod +x engineerdna-darwin-amd64
   ```

3. Move to PATH:
   ```bash
   sudo mv engineerdna-darwin-amd64 /usr/local/bin/engineerdna
   ```

4. Verify installation:
   ```bash
   engineerdna version
   ```

### Apple Silicon (M1/M2/M3)

Use `engineerdna-darwin-arm64` instead of `engineerdna-darwin-amd64`.

---

## Linux

### Using Install Script (Recommended)

```bash
curl -fsSL https://engineerdna.com/install.sh | sh
```

### Using Package Managers

**Debian/Ubuntu (apt):**
```bash
wget https://github.com/yourusername/engineerdna/releases/latest/download/engineerdna_1.0.0_amd64.deb
sudo dpkg -i engineerdna_1.0.0_amd64.deb
```

**Arch Linux (AUR):**
```bash
yay -S engineerdna
```

### Manual Installation

1. Download the binary:
   ```bash
   curl -LO https://github.com/yourusername/engineerdna/releases/latest/download/engineerdna-linux-amd64
   ```

2. Make it executable:
   ```bash
   chmod +x engineerdna-linux-amd64
   ```

3. Move to PATH:
   ```bash
   sudo mv engineerdna-linux-amd64 /usr/local/bin/engineerdna
   ```

---

## Windows

### Using Winget (Recommended)

```powershell
winget install engineerdna
```

### Using Chocolatey

```powershell
choco install engineerdna
```

### Manual Installation

1. Download [engineerdna-windows-amd64.exe](https://github.com/yourusername/engineerdna/releases/latest)
2. Rename to `engineerdna.exe`
3. Add to PATH or move to a directory already in PATH
4. Verify: `engineerdna version`

---

## Docker

```bash
docker pull engineerdna/engineerdna:latest

docker run -d \
  -p 3847:3847 \
  -v ~/.engineerdna:/root/.engineerdna \
  --name engineerdna \
  engineerdna/engineerdna:latest
```

Access at `http://localhost:3847`

---

## Build from Source

Requirements:
- Go 1.21+
- Node.js 18+
- Make

```bash
# Clone repository
git clone https://github.com/yourusername/engineerdna.git
cd engineerdna

# Build
make build

# Binary is in ./bin/engineerdna
./bin/engineerdna version
```

---

## Next Steps

After installation:

1. **Initialize EngineerDNA:**
   ```bash
   engineerdna init
   ```
   This creates `~/.engineerdna/` with config and database.

2. **Start the server:**
   ```bash
   engineerdna serve
   ```

3. **Open the UI:**
   ```
   http://localhost:3847
   ```

4. **Continue to [[Quick Start]]**

---

## Updating

### Homebrew
```bash
brew upgrade engineerdna
```

### Linux/macOS (manual)
```bash
curl -fsSL https://engineerdna.com/install.sh | sh
```

### Windows
```powershell
winget upgrade engineerdna
```

### Docker
```bash
docker pull engineerdna/engineerdna:latest
docker restart engineerdna
```

---

## Uninstalling

### Homebrew
```bash
brew uninstall engineerdna
```

### Linux/macOS
```bash
sudo rm /usr/local/bin/engineerdna
rm -rf ~/.engineerdna
```

### Windows
```powershell
winget uninstall engineerdna
```

Or manually delete the binary and `%USERPROFILE%\.engineerdna` folder.

---

## Troubleshooting

**"Command not found: engineerdna"**
- Ensure the binary is in your PATH
- Try running `./engineerdna` from the directory where you installed it

**"Permission denied"**
- Make the binary executable: `chmod +x engineerdna`
- On macOS, you may need to allow it in System Preferences → Security & Privacy

**"Port 3847 already in use"**
- Another process is using that port
- Stop the other process or use a different port:
  ```bash
  engineerdna serve --port 8080
  ```

**Still having issues?**
- [Open an issue](https://github.com/yourusername/engineerdna/issues)
- [Ask in Discussions](https://github.com/yourusername/engineerdna/discussions)