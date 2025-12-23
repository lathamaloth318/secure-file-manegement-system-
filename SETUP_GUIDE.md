# Setup Guide - Step by Step

This guide will walk you through setting up the Secure File Management System from scratch.

## Prerequisites

### Windows
1. Install MinGW or GCC compiler:
   - Download from: http://mingw-w64.org/
   - Or use Visual Studio with C/C++ tools
2. Add GCC to PATH environment variable

### Linux
GCC is usually pre-installed. If not:
```bash
sudo apt-get update
sudo apt-get install build-essential
```

### Mac
Install Xcode Command Line Tools:
```bash
xcode-select --install
```

## Installation Steps

### Step 1: Download/Extract the Project

Place all files in a directory structure like this:
```
secure-file-management/
├── backend/
│   ├── secure_server.c
│   └── Makefile
└── frontend/
    ├── index.html
    ├── styles.css
    └── script.js
```

### Step 2: Compile the Backend

**Option A: Using Makefile (Linux/Mac)**
```bash
cd backend
make
```

**Option B: Manual Compilation (All platforms)**
```bash
cd backend
gcc -Wall -O2 -o secure_server secure_server.c
```

**Option C: Windows with MinGW**
```bash
cd backend
gcc -o secure_server.exe secure_server.c -lws2_32
```

### Step 3: Run the Server

**Linux/Mac:**
```bash
cd backend
./secure_server
```

**Windows:**
```bash
cd backend
secure_server.exe
```

### Step 4: Open the Frontend

**Option A: Direct File Open**
- Navigate to `frontend/` folder
- Double-click `index.html`
- It will open in your default browser

**Option B: Using Python HTTP Server (Recommended)**
```bash
cd frontend
python -m http.server 3000
```
Then open: http://localhost:3000

**Option C: Using Node.js HTTP Server**
```bash
cd frontend
npx http-server -p 3000
```
Then open: http://localhost:3000

## VS Code Setup

### Method 1: Using Terminal

1. Open VS Code
2. Open the project folder: `File > Open Folder`
3. Open integrated terminal: `Ctrl+`` (backtick) or `View > Terminal`
4. Navigate to backend:
   ```bash
   cd backend
   ```
5. Compile:
   ```bash
   make
   ```
   Or manually:
   ```bash
   gcc -o secure_server secure_server.c
   ```
6. Run:
   ```bash
   ./secure_server
   ```
7. Open another terminal tab (`+` button)
8. Open frontend in browser or serve it

### Method 2: Using Tasks

Create `.vscode/tasks.json`:
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build C Server",
      "type": "shell",
      "command": "gcc",
      "args": [
        "-Wall",
        "-O2",
        "-o",
        "secure_server",
        "secure_server.c"
      ],
      "options": {
        "cwd": "${workspaceFolder}/backend"
      },
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "Run Server",
      "type": "shell",
      "command": "./secure_server",
      "options": {
        "cwd": "${workspaceFolder}/backend"
      },
      "dependsOn": "Build C Server"
    }
  ]
}
```

Then use: `Terminal > Run Build Task` or `Ctrl+Shift+B`

## Testing the System

### 1. Register a User
- Open the frontend in browser
- Click "Register" tab
- Username: `testuser`
- Password: `test1234`
- Click "Register"

### 2. Login
- Enter the same credentials
- Click "Login"

### 3. Upload a File
- Create a test file (e.g., `test.txt` with some content)
- Select the file
- Enter encryption password: `mypassword123`
- Click "Upload & Encrypt"

### 4. Download the File
- Click "Download" next to your file
- Enter decryption password: `mypassword123`
- File should download successfully

## Verification

### Check Backend is Running
```bash
curl http://localhost:8080/files
```
Should return JSON array of files.

### Check Created Directories
Backend should create:
- `backend/encrypted/` - Contains encrypted files
- `backend/users.dat` - User database

## Common Issues

### Issue: "Permission Denied" when running server
**Solution:**
```bash
chmod +x secure_server
./secure_server
```

### Issue: "Port already in use"
**Solution:**
- Another program is using port 8080
- Find and stop it, or change PORT in secure_server.c

### Issue: "gcc: command not found"
**Solution:**
- Install GCC compiler (see Prerequisites)
- Add to PATH environment variable

### Issue: CORS errors in browser
**Solution:**
- Use a local HTTP server for frontend
- Or open frontend from `file://` protocol (may have limitations)

### Issue: Can't connect to backend
**Solution:**
- Verify backend server is running
- Check http://localhost:8080/files in browser
- Look for firewall blocking port 8080

## Next Steps

1. Try uploading different file types
2. Test with multiple users
3. Verify encryption by opening `.enc` files (should be gibberish)
4. Experiment with wrong passwords (download should fail)

## Advanced: Running on Different Port

Edit `secure_server.c`, line:
```c
#define PORT 8080
```

Change to desired port (e.g., `3000`), then recompile.

Also update `frontend/script.js`, line:
```javascript
const API_URL = "http://localhost:8080"
```

Change to match your new port.

## Development Workflow

1. Make changes to `secure_server.c`
2. Recompile: `make clean && make`
3. Restart server
4. Make changes to frontend files
5. Refresh browser (no rebuild needed)

Enjoy using your Secure File Management System!
