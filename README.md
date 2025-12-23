# Secure File Management System

A secure file management system with C backend and HTML/CSS/JavaScript frontend. Features include user authentication, file encryption/decryption, and secure file operations.

## Features

- **User Authentication**: Register and login with password-based authentication
- **File Encryption**: Files are encrypted with XOR cipher using user-provided password
- **Secure Storage**: All files stored in encrypted format on the server
- **File Operations**: Upload, download, list files with metadata
- **Simple Interface**: Clean and intuitive web interface
- **Cross-Platform**: Works on Windows, Linux, and Mac

## Project Structure

```
secure-file-management/
├── backend/
│   ├── secure_server.c    # Main C server with auth & encryption
│   ├── Makefile           # Build configuration
│   └── README.md          # Backend documentation
├── frontend/
│   ├── index.html         # Main web interface
│   ├── styles.css         # Styling
│   └── script.js          # Client-side logic
└── README.md              # This file
```

## Quick Start

### Step 1: Compile the C Backend

**On Linux/Mac:**
```bash
cd backend
make
```

**On Windows (using MinGW/GCC):**
```bash
cd backend
gcc -o secure_server.exe secure_server.c
```

### Step 2: Run the Backend Server

**On Linux/Mac:**
```bash
./secure_server
```

**On Windows:**
```bash
secure_server.exe
```

You should see:
```
===========================================
  Secure File Management Server Started
===========================================
Server URL: http://localhost:8080
Encrypted files: ./encrypted
Users database: users.dat
===========================================
```

### Step 3: Open the Frontend

1. Open `frontend/index.html` in your web browser
2. Or use a simple HTTP server:
   ```bash
   cd frontend
   # Python 3
   python -m http.server 3000
   # Then open http://localhost:3000
   ```

## How to Use

### 1. Register a New Account
- Click the "Register" tab
- Enter a username and password
- Click "Register"
- You'll be redirected to login

### 2. Login
- Enter your username and password
- Click "Login"
- You'll see the file management dashboard

### 3. Upload Files
- Click "Select File" and choose a file
- Enter an encryption password (IMPORTANT: Remember this!)
- Click "Upload & Encrypt"
- The file is encrypted and stored securely

### 4. Download Files
- Click "Download" next to any file
- Enter the decryption password (same as upload password)
- The file is decrypted and downloaded

### 5. View File Metadata
- All files show their name, size, and last modified date
- Click "Refresh" to update the file list

## Security Features

### Authentication
- Password-based user registration and login
- Passwords are hashed using a simple hash function
- User credentials stored in binary file (`users.dat`)

### Encryption
- Files encrypted using XOR cipher with user password
- Each file can have a different encryption password
- Files stored with `.enc` extension in encrypted format

### Access Control
- Users must login to access the system
- Each user has their own credentials
- Files are protected by encryption passwords

## Technical Details

### Backend (C)
- HTTP server on port 8080
- Socket programming for network communication
- File I/O for storing encrypted files
- Binary file format for user database

### Frontend (HTML/CSS/JS)
- Responsive design with gradient background
- Fetch API for backend communication
- Form validation and error handling
- Modal dialogs for secure password entry

### API Endpoints

- `POST /register` - Register new user
- `POST /login` - Authenticate user
- `GET /files` - List all encrypted files
- `POST /upload` - Upload and encrypt file
- `POST /download` - Download and decrypt file

## Important Notes

### Password Management
⚠️ **CRITICAL**: Remember your encryption passwords! If you forget the password used to encrypt a file, you cannot decrypt it.

### File Storage
- Encrypted files stored in `./encrypted` directory
- User database stored in `users.dat` file
- These are created automatically when the server starts

### VS Code Execution

To run in VS Code:

1. Open the project folder in VS Code
2. Open terminal (Ctrl+` or Cmd+`)
3. Compile: `cd backend && make`
4. Run server: `./secure_server`
5. Open `frontend/index.html` in browser

### Troubleshooting

**Server won't start:**
- Check if port 8080 is already in use
- Try running with sudo/administrator privileges (Linux/Mac)
- Make sure GCC is installed

**Connection error in browser:**
- Ensure the backend server is running
- Check browser console for CORS errors
- Try using a local HTTP server for the frontend

**Files won't upload:**
- Check if `encrypted` directory was created
- Verify file permissions
- Check server terminal for error messages

**Can't download files:**
- Make sure you're using the correct decryption password
- Check browser download settings
- Verify file exists in encrypted directory

## Limitations

This is a simple educational implementation with basic security:

- XOR encryption is not cryptographically secure (use for learning only)
- Password hashing is basic (production should use bcrypt/scrypt)
- No HTTPS (production should use SSL/TLS)
- Single-threaded server (production should handle concurrent connections)
- No database (production should use proper database)

## Building for Production

For a production system, consider:
- Using AES encryption instead of XOR
- Implementing bcrypt for password hashing
- Adding HTTPS/SSL support
- Using a proper database (PostgreSQL, MySQL)
- Implementing multi-threading
- Adding rate limiting and input validation
- Implementing file size limits
- Adding audit logging

## Development

### Modify the Code

**Backend changes:**
1. Edit `backend/secure_server.c`
2. Recompile: `make`
3. Restart server

**Frontend changes:**
1. Edit files in `frontend/` directory
2. Refresh browser

### Clean Build

```bash
cd backend
make clean
make
```

This removes compiled files and rebuilds from scratch.

## License

This project is for educational purposes. Feel free to modify and use as needed.

## Support

If you encounter issues:
1. Check that all prerequisites are installed (GCC compiler)
2. Verify the backend server is running on port 8080
3. Check browser console and server terminal for errors
4. Ensure file permissions are correct
