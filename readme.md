# Complete Windows x86_64 Build Guide & Troubleshooting

This guide covers building NexaSDK on Windows x86_64, including all common issues and their solutions.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Complete Build Steps](#complete-build-steps)
4. [Troubleshooting Common Issues](#troubleshooting-common-issues)
5. [Verification](#verification)

---

## Prerequisites

### 1. Install Go

- **Required Version**: Go 1.25.1 or later
- Download from: https://golang.org/dl/
- Install to default location: `C:\Program Files\Go`
- Verify installation:
  ```powershell
  go version
  ```

### 2. Install MSYS2

- **Download**: Use winget or download from https://www.msys2.org/
- **Installation**:
  ```powershell
  winget install --id=MSYS2.MSYS2 -e
  ```

- **Default Installation Path**: `C:\msys64`

### 3. Add MSYS2 to PATH (Important!)

**Option A: Add via PowerShell (User PATH):**
```powershell
# Add permanently to user PATH
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\msys64\usr\bin;C:\msys64\mingw64\bin", "User")
```

**Option B: Add via System Properties:**
1. Open "System Properties" → "Environment Variables"
2. Edit "Path" variable (User or System)
3. Add these entries:
   - `C:\msys64\usr\bin`
   - `C:\msys64\mingw64\bin`
4. Restart your terminal/PowerShell

---

## Initial Setup

### Step 1: Update MSYS2 and Install Required Packages

**Important: Always use MSYS2 MINGW64 terminal (NOT regular MSYS or PowerShell for these steps)**

1. **Open MSYS2 MINGW64 terminal** (not regular MSYS terminal)
   - Start Menu → MSYS2 → MSYS2 MINGW64

2. **Update package database:**
   ```bash
   pacman -Syu
   ```
   
   **If you get "unable to lock database" error:**
   ```bash
   # Close all MSYS2 terminals first
   # Remove lock file
   rm /var/lib/pacman/db.lck
   # Or from PowerShell:
   # Remove-Item "C:\msys64\var\lib\pacman\db.lck" -Force
   ```

3. **Install required packages:**
   ```bash
   pacman -S make mingw-w64-x86_64-gcc mingw-w64-x86_64-binutils mingw-w64-x86_64-tools-git
   ```
   
   This installs:
   - `make` - Build tool
   - `mingw-w64-x86_64-gcc` - C/C++ compiler (GCC)
   - `mingw-w64-x86_64-binutils` - Binary utilities (dlltool, etc.)
   - `mingw-w64-x86_64-tools-git` - Additional tools including `gendef`

### Step 2: Configure Go Environment

**In PowerShell:**
```powershell
# Enable CGO (required for C library bindings)
go env -w CGO_ENABLED=1

# Set compiler to GCC (use relative path that will work in MSYS2)
go env -w CC=gcc
go env -w CXX=g++

# Verify configuration
go env CC CXX CGO_ENABLED
```

Should output:
```
gcc
g++
1
```

**Important:** If you see full paths like `C:/msys64/mingw64/bin/gcc.exe`, that's also fine, but using just `gcc` works better when building from MSYS2 bash.

---

## Complete Build Steps

### Step 1: Download Bridge Library

**In PowerShell:**
```powershell
cd D:\newNexa\nexa-sdk\runner

# Download the bridge library (precompiled C library)
make download
```

This will:
- Download `nexasdk-bridge.zip` from S3
- Extract to `runner/build/`
- Remove the zip and MSVC `.lib` file (we need MinGW import library instead)

**Expected output:** Bridge DLL files in `build/` directory including `nexa_bridge.dll`

### Step 2: Create MinGW Import Library

**Critical Step for Windows/MinGW:** On Windows with MinGW, we need to create an import library from the DLL.

**In MSYS2 MINGW64 terminal:**
```bash
# Navigate to build directory
cd /d/newNexa/nexa-sdk/runner/build

# Generate .def file from DLL (exports definitions)
gendef nexa_bridge.dll

# Verify .def file was created with content
head -20 nexa_bridge.def
# Should show exported functions like ml_asr_create, ml_llm_create, etc.

# Create MinGW import library from .def file
dlltool -d nexa_bridge.def -l libnexa_bridge.a

# Verify import library was created (should be ~40KB)
ls -lh libnexa_bridge.a
```

**Why this is needed:** 
- MinGW uses `.a` import libraries, not MSVC `.lib` files
- The DLL was compiled but no MinGW import library was provided
- CGO linker needs `libnexa_bridge.a` to resolve symbols

### Step 3: Build the Project

**IMPORTANT: Build MUST be done in MSYS2 MINGW64 terminal, NOT PowerShell!**

**In MSYS2 MINGW64 terminal:**
```bash
# Navigate to runner directory
cd /d/newNexa/nexa-sdk/runner

# Add Go to PATH for this session
export PATH="/c/Program Files/Go/bin:/c/msys64/mingw64/bin:$PATH"

# Verify Go is available
go version

# Configure CGO environment
export CGO_ENABLED=1
export CC=gcc
export CXX=g++

# Update Go config (if needed)
go env -w CGO_ENABLED=1
go env -w CC=gcc
go env -w CXX=g++

# Verify configuration
go env CC CXX CGO_ENABLED

# Build the project
make build
```

**Expected output:**
```
go build -ldflags "-s -w" -o build/nexa.exe ./cmd/nexa-launcher
go build -tags="sonic avx" -ldflags "-X 'main.Version=' -s -w" -o build/nexa-cli.exe ./cmd/nexa-cli
```

**Success indicators:**
- No errors
- Both executables created in `build/` directory

---

## Troubleshooting Common Issues

### Issue 1: "pacman: unable to lock database"

**Error:**
```
error: failed to synchronize all databases (unable to lock database)
```

**Cause:** Another pacman process is running or a lock file was left behind.

**Solution:**
```bash
# Check for running pacman processes
ps aux | grep pacman

# Remove lock file
rm /var/lib/pacman/db.lck

# Or from PowerShell:
# Remove-Item "C:\msys64\var\lib\pacman\db.lck" -Force -ErrorAction SilentlyContinue

# Try again
pacman -Syu
```

---

### Issue 2: "make: command not found"

**Error:**
```
make: command not found
```

**Cause:** MSYS2 `make` is not in PATH or not installed.

**Solution:**
```bash
# In MSYS2 terminal, install make
pacman -S make

# Verify it's in PATH
which make
# Should show: /usr/bin/make or /mingw64/bin/make
```

**Alternative:** Ensure MSYS2 paths are in your system PATH (see Prerequisites section).

---

### Issue 3: "CGO_ENABLED=0" errors or CGO not working

**Error:**
```
build constraints exclude all Go files in D:\newNexa\nexa-sdk\runner\nexa-sdk
```

**Cause:** CGO is disabled or not properly configured.

**Solution:**
```powershell
# Enable CGO
go env -w CGO_ENABLED=1

# Verify
go env CGO_ENABLED
# Should output: 1
```

---

### Issue 4: "C compiler not found" or "runtime/cgo: exit status 2"

**Error:**
```
runtime/cgo: C:\Program Files\Go\pkg\tool\windows_amd64\cgo.exe: exit status 2
```

**Cause:** GCC not found or not properly configured.

**Solutions:**

**A. Install GCC:**
```bash
# In MSYS2 terminal
pacman -S mingw-w64-x86_64-gcc

# Verify installation
gcc --version
```

**B. Configure Go to use GCC:**
```powershell
# In PowerShell
go env -w CC=gcc
go env -w CXX=g++

# Or use full path
go env -w CC=C:/msys64/mingw64/bin/gcc.exe
go env -w CXX=C:/msys64/mingw64/bin/g++.exe
```

**C. Ensure GCC is in PATH:**
```powershell
# Add to PATH
$env:Path += ";C:\msys64\mingw64\bin"

# Verify
gcc --version
```

**D. Build in MSYS2 bash (not PowerShell):**
```bash
# In MSYS2 terminal
export PATH="/c/msys64/mingw64/bin:$PATH"
go build ./cmd/nexa-cli
```

---

### Issue 5: "undefined reference to `ml_*`" errors

**Error:**
```
undefined reference to `ml_asr_create'
undefined reference to `ml_llm_create'
... (many more undefined references)
```

**Cause:** Import library `libnexa_bridge.a` is missing or invalid.

**Solution:**
```bash
# In MSYS2 terminal, navigate to build directory
cd /d/newNexa/nexa-sdk/runner/build

# Install gendef tool
pacman -S mingw-w64-x86_64-tools-git

# Generate .def file from DLL
gendef nexa_bridge.dll

# Create import library
dlltool -d nexa_bridge.def -l libnexa_bridge.a

# Verify it was created (should be ~40KB, not 1-2KB)
ls -lh libnexa_bridge.a

# Try building again
cd /d/newNexa/nexa-sdk/runner
make build
```

**Key Points:**
- The import library must exist in `build/` directory
- It must be created with `gendef` + `dlltool` (not empty .def file)
- Size should be ~40KB, not ~1-2KB

---

### Issue 6: Build works in PowerShell but fails in MSYS2 (or vice versa)

**Solution:** Always use MSYS2 MINGW64 terminal for building.

**Why:** 
- CGO works better in MSYS2 environment
- PATH resolution is more reliable
- DLL linking works correctly

**If you must use PowerShell:**
```powershell
# Ensure all paths are correct
$env:Path = "C:\msys64\mingw64\bin;C:\msys64\usr\bin;" + $env:Path
$env:CGO_ENABLED="1"
go env -w CC=C:/msys64/mingw64/bin/gcc.exe
go env -w CXX=C:/msys64/mingw64/bin/g++.exe

cd D:\newNexa\nexa-sdk\runner
make build
```

But **highly recommended to use MSYS2 bash** for consistency.

---

### Issue 7: "go: command not found" in MSYS2

**Error:**
```
-bash: go: command not found
```

**Cause:** Go is not in PATH in MSYS2 session.

**Solution:**
```bash
# Add Go to PATH in MSYS2
export PATH="/c/Program Files/Go/bin:$PATH"

# Verify
go version

# To make permanent, add to ~/.bashrc:
echo 'export PATH="/c/Program Files/Go/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

### Issue 8: "pexports: command not found" or "gendef: command not found"

**Error:**
```
-bash: gendef: command not found
```

**Solution:**
```bash
# Install tools package
pacman -S mingw-w64-x86_64-tools-git

# Verify
gendef --help
```

---

### Issue 9: Import library created but still getting undefined references

**Causes:**
- Empty or invalid .def file
- Wrong import library format
- Import library in wrong location

**Solution:**
```bash
# Check .def file has content
cat nexa_bridge.def | head -20
# Should show EXPORTS section with function names

# Remove old import library
rm -f libnexa_bridge.a

# Recreate properly
gendef nexa_bridge.dll
dlltool -d nexa_bridge.def -l libnexa_bridge.a

# Verify size (should be ~40KB)
ls -lh libnexa_bridge.a

# Ensure it's in the correct location
# Should be: runner/build/libnexa_bridge.a
pwd
ls -la libnexa_bridge.a
```

---

## Verification

### Step 1: Check Executables Were Created

**In MSYS2 terminal:**
```bash
cd /d/newNexa/nexa-sdk/runner
ls -lh build/*.exe
```

Should show:
- `build/nexa.exe`
- `build/nexa-cli.exe`

### Step 2: Test the CLI

**In MSYS2 terminal:**
```bash
# Check version (note: use 'version' command, not --version flag)
build/nexa-cli.exe version

# Show help
build/nexa-cli.exe --help

# List cached models (will be empty initially)
build/nexa-cli.exe list
```

### Step 3: Try Running a Model

```bash
# This will download and run a small model
build/nexa-cli.exe infer ggml-org/Qwen3-1.7B-GGUF
```

Or start the API server:
```bash
build/nexa-cli.exe serve --host 127.0.0.1:8080
```

---

## File Paths Reference (Windows x86_64)

### Important Directories

| Purpose | Path | Notes |
|---------|------|-------|
| **MSYS2 Installation** | `C:\msys64` | Default installation location |
| **MSYS2 Bin (system tools)** | `C:\msys64\usr\bin` | Contains `make`, `pacman`, etc. |
| **MinGW64 Bin (compilers)** | `C:\msys64\mingw64\bin` | Contains `gcc.exe`, `g++.exe`, `dlltool.exe`, `gendef.exe` |
| **MinGW64 Lib** | `C:\msys64\mingw64\lib` | Contains runtime libraries |
| **Go Installation** | `C:\Program Files\Go` | Default Go installation |
| **Go Bin** | `C:\Program Files\Go\bin` | Contains `go.exe` |
| **Project Root** | `D:\newNexa\nexa-sdk` | Your project location |
| **Runner Directory** | `D:\newNexa\nexa-sdk\runner` | Build happens here |
| **Build Output** | `D:\newNexa\nexa-sdk\runner\build` | Executables and DLLs |
| **Bridge Library** | `D:\newNexa\nexa-sdk\runner\build\nexa_bridge.dll` | Main DLL |
| **Import Library** | `D:\newNexa\nexa-sdk\runner\build\libnexa_bridge.a` | Must create this |
| **Model Cache** | `~/.cache/nexa.ai/nexa_sdk/models` | Default model storage |

### MSYS2 Path Conversion

| Windows Path | MSYS2 Path | Example |
|--------------|------------|---------|
| `C:\msys64\...` | `/c/msys64/...` | `/c/msys64/mingw64/bin/gcc` |
| `D:\newNexa\...` | `/d/newNexa/...` | `/d/newNexa/nexa-sdk/runner` |
| `C:\Program Files\...` | `/c/Program Files/...` | `/c/Program Files/Go/bin/go` |

---

## Quick Reference: Complete Build Command Sequence

**For a fresh build, run these commands in order:**

### 1. PowerShell - Initial Setup
```powershell
# Configure Go
go env -w CGO_ENABLED=1
go env -w CC=gcc
go env -w CXX=g++

# Download bridge library
cd D:\newNexa\nexa-sdk\runner
make download
```

### 2. MSYS2 MINGW64 - Create Import Library
```bash
# Install tools if needed
pacman -S mingw-w64-x86_64-tools-git

# Create import library
cd /d/newNexa/nexa-sdk/runner/build
gendef nexa_bridge.dll
dlltool -d nexa_bridge.def -l libnexa_bridge.a
ls -lh libnexa_bridge.a
```

### 3. MSYS2 MINGW64 - Build
```bash
# Setup environment
export PATH="/c/Program Files/Go/bin:/c/msys64/mingw64/bin:$PATH"
export CGO_ENABLED=1
export CC=gcc
export CXX=g++

# Build
cd /d/newNexa/nexa-sdk/runner
make build
```

### 4. Verify
```bash
build/nexa-cli.exe version
build/nexa-cli.exe list
```

---

## Summary of Key Learnings

1. **Always build in MSYS2 MINGW64 terminal**, not PowerShell (CGO works better)
2. **Create import library** (`libnexa_bridge.a`) from DLL using `gendef` + `dlltool`
3. **PATH is critical** - ensure both Go and GCC are in PATH
4. **Use `gcc` not full path** when configuring Go (works better across environments)
5. **Import library size matters** - ~40KB is correct, ~1-2KB means empty/invalid
6. **Verify each step** - check files are created and have correct sizes

---

## Next Steps After Successful Build

1. **Test with a model:**
   ```bash
   build/nexa-cli.exe infer ggml-org/Qwen3-1.7B-GGUF
   ```

2. **Start API server:**
   ```bash
   build/nexa-cli.exe serve --host 127.0.0.1:8080
   ```

3. **Pull models:**
   ```bash
   build/nexa-cli.exe pull <model-name>
   ```

4. **Add to PATH (optional):**
   ```powershell
   # Add build directory to PATH to use 'nexa' command directly
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";D:\newNexa\nexa-sdk\runner\build", "User")
   ```

---

## Getting Help

If you encounter issues not covered here:

1. Check the main README: `nexa-sdk/README.md`
2. Check runner README: `nexa-sdk/runner/README.md`
3. Enable debug logging:
   ```bash
   export NEXA_LOG=debug
   build/nexa-cli.exe <command>
   ```
4. Verify all prerequisites are installed correctly
5. Check file paths match your installation

---

**Last Updated:** Based on build experience with Go 1.25.3, MSYS2, and Windows x86_64

