# TTp File Uploader - User Guide

## Overview

TTp File Uploader is a web-based file management system that allows secure file uploads, organization, and viewing. It includes features for image gallery viewing, PDF management, metadata extraction, and folder organization.

## Getting Started

### Starting the Server

1. Navigate to the `APP` folder
2. Run `Start.bat`
3. The system will prompt for configuration:
   - **QR token**: A unique identifier for secure access (auto-generated if left blank)
   - **Admin password**: Password for authentication (default: `binod`)
   - **Upload base path**: Where files will be stored (default: `D:\Software\TTp`)
   - **Upload folder name**: Default folder for uploads (default: `uploads`)

### Accessing the Application

Once the server starts, you'll see:
```
PC:    http://127.0.0.1:5000
PHONE: http://192.168.1.84:5000/login?token=<TOKEN>
```

- **PC Access**: Use http://127.0.0.1:5000 on your computer
- **Mobile Access**: Use the provided URL with the token for secure access from phones

---

## Core Features

### 1. **Login & Security**

- **QR Token Authentication**: Each session has a unique token displayed as a QR code
- **Password Protection**: Default password is `binod` (configurable at startup)
- **Network Security**: Only devices on the same local network can access the system

**Access Flow**:
1. Scan the QR code or use the direct link with token
2. Enter the admin password
3. Access the upload/gallery interface

### 2. **File Upload**

**Upload Page** (`/`):
- Drag-and-drop file upload interface
- Support for multiple files at once
- Select target folder for uploads
- Real-time upload progress display

**Supported File Types**:
- Images: JPG, PNG, GIF, WebP, BMP, TIFF
- PDFs: Full document support
- General files: All other formats accepted

**Metadata Captured**:
- Original filename
- File size
- Upload timestamp
- Camera EXIF data (for images)
  - Camera make/model
  - GPS coordinates (latitude/longitude)
  - Capture date/time
  - Aperture, ISO, focal length
  - Exposure, flash, white balance

### 3. **Gallery View**

**Gallery Page** (`/gallery`):
- Browse uploaded images in thumbnail grid
- View metadata for each image
- Search and filter capabilities
- Responsive design for mobile viewing

### 4. **Folder Management**

**Create New Folder**:
- Create custom folders for organizing uploads
- Move between folders during upload
- View all available folders and current selection

**View Folder Contents**:
- See all files in a folder
- File size and modification time
- Subdirectory listings
- Disk usage statistics

### 5. **PDF Management**

**PDF Viewer**:
- View multi-page PDF documents
- Page-by-page navigation
- Zoom controls (0.5x - 3.0x)
- Fast page rendering

**PDF Highlighting**:
- Add yellow highlights to PDF pages
- Highlight coordinates are saved to the document
- Persistent changes saved to the PDF file

### 6. **Statistics & Storage**

**View Statistics** (`/stats`):
- Total disk space information
- Used vs. free space
- Files count in selected folder
- Folder size in bytes

### 7. **WiFi Management** (Windows)

**Start WiFi Hotspot** (Admin feature):
- Create a temporary WiFi hotspot for device access
- Auto-generated SSID and password
- Share credentials via QR code
- One-click WiFi setup for mobile devices

### 8. **WiFi Information Display**

When accessing from your computer, the interface displays:
- Current connected WiFi SSID
- WiFi security type (WPA3/WPA2/WPA)
- WiFi QR code for easy mobile connection
- One-click hotspot creation

---

## Advanced Features

### File Database

All uploaded files are tracked in an SQLite database (`uploads.db`) containing:
- Original and stored filenames
- Upload timestamp
- File size
- Complete EXIF metadata for images
- Folder location
- Full file path
- Capture date/time and source

### Upload Log

JSON log of all uploads (`uploads_log.json`):
- Historical record of all file uploads
- EXIF and metadata information
- Folder tracking
- Useful for audits and recovery

### Application Update

**Update via Git**:
- Fetch latest version from remote repository
- Automatically stash and pop local changes
- One-click update from admin interface

---

## Browser Compatibility

- **Chrome/Chromium**: Full support (recommended)
- **Firefox**: Full support
- **Safari**: Full support
- **Mobile Browsers**: Fully responsive design

---

## Troubleshooting

### Cannot Access from Mobile

**Problem**: Phone cannot reach the server
- **Solution**: Ensure phone is on the same WiFi network as the PC
- **Check**: Verify the server is running and showing the correct IP address
- **Firewall**: Allow port 5000 through Windows Firewall if blocked

### QR Code Not Scanning

**Problem**: QR code difficult to scan
- **Solution**: Refresh the page to generate a new QR code
- **Alt**: Copy the direct URL from the address bar and share with phone

### Uploads Failing

**Problem**: File upload stops midway
- **Solution**: Check available disk space
- **File Size**: Very large files may timeout; upload in smaller batches
- **Network**: Ensure stable connection

### PDF Not Rendering

**Problem**: PDF pages show as blank
- **Solution**: PDF might be corrupted; try re-uploading
- **Format**: Ensure it's a valid PDF file format

### WiFi Hotspot Not Starting

**Problem**: Hotspot creation fails
- **Solution**: Only available on Windows systems
- **Admin**: Ensure running with administrator privileges
- **Driver**: WiFi adapter must support hosted network mode

---

## Security Notes

⚠️ **Important**:
- Default password (`binod`) should be changed in production
- QR tokens are ephemeral (expire when server stops)
- Only accessible from the same local network
- Files are stored unencrypted on disk
- Use HTTPS in production environments

---

## File Organization Best Practices

1. **Create project folders** for different types of uploads
2. **Use descriptive folder names** for easy identification
3. **Check storage space** before large uploads
4. **Backup important files** regularly
5. **Archive old uploads** to keep system responsive

---

## Support

For issues or feature requests, refer to:
- Application version: Check version number in the interface
- Server logs: Monitor console output while running
- Database: Check `uploads.db` for upload history
- Help: GitHub repository documentation

---

## Version Information

- **Current Version**: 3
- **Server Port**: 5000
- **Database**: SQLite (uploads.db)
- **Framework**: Flask (Python)
