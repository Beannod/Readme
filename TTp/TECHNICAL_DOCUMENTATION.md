# TTp File Uploader - Technical Documentation

## Architecture Overview

TTp File Uploader is a Flask-based web application for secure file management. The system consists of:

```
┌─────────────────────────────────────────────────────────┐
│                    Web Interface                         │
│  (upload.html, gallery.html, login.html)               │
└──────────────────┬──────────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────────┐
│              Flask Application (Server.py)              │
│  • Route handling                                       │
│  • Session management                                   │
│  • EXIF extraction                                      │
│  • PDF processing                                       │
│  • WiFi management                                      │
└──────────────────┬──────────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────────┐
│             Database Layer (db.py)                      │
│  SQLite Database (uploads.db)                           │
└─────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
APP/
├── Server.py              # Main Flask application
├── db.py                  # Database operations
├── upload.html            # Upload interface
├── gallery.html           # Gallery view
├── login.html             # Login page
├── Start.bat              # Windows batch starter
└── secret_token.txt       # (Created at runtime)

uploads/                   # Default upload directory
uploads.db                 # SQLite database
uploads_log.json          # Upload history log
```

---

## Core Components

### 1. Server.py - Main Application

**Key Constants**:
```python
APP_VERSION = "3"
PORT = 5000
DEFAULT_PATH = r"D:\Software\TTp"
DEFAULT_FOLDER = "uploads"
```

**Runtime Configuration** (Interactive prompts):
- `SECRET_TOKEN`: Ephemeral QR token (10-char hex, auto-generated)
- `PASSWORD`: Admin authentication (default: "binod")
- `UPLOAD_PATH`: Base directory for uploads
- `UPLOAD_FOLDER`: Default upload folder name

### 2. Database Layer (db.py)

**Database Location**:
```
{UPLOAD_PATH}/uploads.db
```

**Table Structure** (`uploads` table):

| Column | Type | Purpose |
|--------|------|---------|
| id | INTEGER PRIMARY KEY | Unique identifier |
| filename | TEXT | UUID-based stored name |
| original | TEXT | Original filename |
| size | INTEGER | File size in bytes |
| upload_time | TEXT | ISO timestamp |
| exif_date | TEXT | EXIF capture date |
| exif_lat | REAL | GPS latitude |
| exif_lon | REAL | GPS longitude |
| exif_make | TEXT | Camera manufacturer |
| exif_model | TEXT | Camera model |
| exif_orientation | TEXT | Image orientation |
| exif_exposure | TEXT | Exposure time |
| exif_iso | TEXT | ISO sensitivity |
| exif_focal_length | TEXT | Focal length |
| exif_software | TEXT | Image processing software |
| exif_lens_model | TEXT | Lens information |
| exif_aperture | TEXT | F-number/aperture |
| exif_flash | TEXT | Flash settings |
| exif_white_balance | TEXT | White balance mode |
| exif_metering_mode | TEXT | Metering mode |
| exif_resolution | TEXT | Image resolution |
| folder | TEXT | Relative folder path |
| full_path | TEXT | Full filesystem path |
| captured_time | TEXT | Capture timestamp |
| captured_time_source | TEXT | EXIF or file_time |

---

## API Endpoints

### Authentication

#### GET `/login`
Login page with QR token validation.

**Parameters**:
- `token` (query): Ephemeral token from QR

**Response**: HTML login form or 403 if invalid token

**POST `/login`**
Authenticate with password.

**Form Data**:
- `password`: Admin password

**Response**: Redirect to `/` or 403 on failure

---

### Core Operations

#### GET `/`
Main upload interface (requires authentication).

**Returns**: HTML upload page with:
- QR code for mobile access
- WiFi SSID/password (if available)
- WiFi QR code
- Current folder selection
- File upload form

#### GET `/gallery`
Image gallery view (requires authentication).

**Returns**: HTML gallery page with metadata display

#### POST `/`
Upload files to the system.

**Form Data**:
- `file[]`: Multiple files
- `folder` (optional): Target folder name

**Returns**: JSON with upload status

**Validation**:
- Security checks via `security_ok()` (network + session)
- Folder name sanitization (no path traversal)
- Files saved with UUID prefix: `{UUID}_{original_name}`

---

### Folder Management

#### POST `/create-folder`
Create a new upload folder.

**JSON Body**:
```json
{
  "folder": "folder_name"
}
```

**Returns**: JSON with status and created folder name

**Validation**: No special characters, no path separators

#### GET `/folders`
List all available folders.

**Returns**: JSON with folder list and current folder

#### GET `/folder-items`
Get contents of folders (files and subdirectories).

**Parameters**:
- `folders`: Comma-separated folder list (max 20)

**Returns**: JSON with folder contents

**Response Format**:
```json
{
  "status": "ok",
  "folders": {
    "folder_name": [
      {
        "name": "filename.ext",
        "is_dir": false,
        "size": 12345,
        "mtime": 1234567890.123
      }
    ]
  }
}
```

---

### Statistics

#### GET `/stats`
Disk and folder statistics.

**Parameters**:
- `folder` (optional): Target folder (default: current)

**Returns**: JSON with:
- File count in folder
- Total folder size
- Disk total/used/free

---

### PDF Management

#### GET `/pdf-info`
Get PDF page count.

**Parameters**:
- `folder`: Folder name
- `file`: Filename

**Returns**: JSON with page count

#### GET `/pdf-page`
Render PDF page as PNG image.

**Parameters**:
- `folder`: Folder name
- `file`: Filename
- `page`: Page number (0-indexed)
- `zoom`: Zoom level (0.5-3.0, default: 1.5)

**Returns**: PNG image data

#### POST `/pdf-apply-highlights`
Apply yellow highlights to PDF pages.

**JSON Body**:
```json
{
  "folder": "folder_name",
  "file": "document.pdf",
  "highlights": [
    {
      "page": 0,
      "x0": 0.1,
      "y0": 0.2,
      "x1": 0.5,
      "y1": 0.4
    }
  ]
}
```

**Coordinates**: Normalized 0.0-1.0 within page bounds

**Returns**: JSON with number of highlights applied

---

### WiFi Management

#### POST `/start-hotspot`
Create Windows WiFi hotspot (Admin only).

**Returns**: JSON with:
- Auto-generated SSID: `Uploader_{random_4digits}`
- Generated password (12-char hex)
- Authentication type: WPA2

**Requirements**:
- Windows system
- WiFi adapter supporting hosted network
- Administrator privileges

---

### System

#### POST `/update-app`
Update application from Git repository.

**Process**:
1. Stash local changes
2. Git pull
3. Pop stashed changes

**Returns**: JSON with git output or error

#### GET `/test-alive`
Health check endpoint.

**Returns**: "Server is running", 200

#### GET `/uploads/<folder>/<filename>`
Download/view uploaded file.

**Returns**: File from disk or 404

---

## Security Implementation

### Network Validation

```python
def same_network(ip):
    """Validates client is on same network or localhost"""
    - Accepts loopback addresses (127.0.0.1)
    - Accepts private IP ranges (10.x, 172.16-31.x, 192.168.x)
    - Checks /24 subnet match
    - Rejects public IPs
```

### Session Management

```python
def security_ok():
    """Requires both network validation AND authenticated session"""
    return same_network(get_client_ip()) and is_logged_in()
```

### Path Security

```python
def _safe_folder_and_file(folder, filename):
    """Prevents directory traversal attacks"""
    - Strips path separators
    - Removes special characters: / \ : > < | ? *
    - Blocks . and .. references
    - Uses os.path.basename() for safety
```

### Filename Sanitization

```python
def safe_filename(name):
    """Prevents path injection in filenames"""
    return os.path.basename(name).replace("/", "_")
```

---

## EXIF Data Extraction

### Image Metadata

Automatically extracted for:
- **JPEG/TIFF**: Full EXIF support
- **HEIC**: EXIF parsing
- **PNG/GIF/WebP**: Resolution only

### Extracted Fields

**Camera Information**:
- Make, Model, Lens Model
- Aperture, ISO, Exposure Time
- Focal Length, Flash, White Balance
- Metering Mode, Orientation

**GPS Data**:
- Latitude, Longitude (DMS to degrees conversion)
- Coordinate reference (N/S, E/W)

**Capture Time**:
- DateTimeOriginal (primary)
- DateTime (fallback)
- File modification time (fallback)

**Image Properties**:
- Resolution (WxH)
- Software used

---

## Dependencies

### Python Packages

```
flask              # Web framework
Pillow (PIL)       # Image processing, EXIF
PyMuPDF (fitz)     # PDF rendering
qrcode             # QR code generation
```

### System Requirements

- Python 3.7+
- Windows (for WiFi hotspot features)
- SQLite (built-in)

---

## Data Flow

### File Upload Process

```
1. Client submits multipart form
   └─ Filename, file data, target folder

2. Server validates
   └─ Security check (network + session)
   └─ Folder name sanitization

3. Generate unique filename
   └─ UUID prefix + original name

4. Save to disk
   └─ CURRENT_FOLDER/{UUID}_{filename}

5. Extract metadata
   └─ EXIF data for images
   └─ Resolution for all images
   └─ Basic file info

6. Store in database
   └─ uploads table insert
   └─ Full path + relative path

7. Log to JSON
   └─ uploads_log.json append

8. Return status
   └─ JSON response with filename
```

### Gallery/Folder View

```
1. Client requests folder-items
2. Server lists filesystem
   └─ os.listdir(folder_path)
   └─ Sorts: directories first, then files
   └─ Includes: name, is_dir, size, mtime
3. Return JSON with file list
```

### PDF Rendering

```
1. Client requests pdf-page
2. Server opens PDF with PyMuPDF
3. Load specific page
4. Apply zoom matrix
5. Render to PNG
6. Return image binary
```

---

## Configuration Files

### start.bat

Checks system requirements:
- Python availability
- Required packages (pip, flask, pillow, etc.)
- Starts Server.py

### uploads.db

SQLite database created automatically:
- Stores upload metadata
- Indexed by ID (primary key)
- Backward-compatible migrations

### uploads_log.json

JSON log format:
```json
{
  "uploads": [
    {
      "filename": "550e8400_photo.jpg",
      "original": "photo.jpg",
      "size": 2048576,
      "upload_time": "2026-05-08T22:59:59",
      "exif": { ... },
      "folder": "uploads",
      "full_path": "/path/to/uploads/550e8400_photo.jpg"
    }
  ]
}
```

---

## Error Handling

### Common Error Responses

| Status | Cause | Resolution |
|--------|-------|-----------|
| 401 Unauthorized | Failed authentication | Log in with correct token/password |
| 403 Forbidden | Invalid QR token | Use fresh QR code from home page |
| 404 Not Found | File/folder doesn't exist | Verify folder/filename |
| 400 Bad Request | Invalid parameters | Check folder/file names, no special chars |
| 500 Server Error | Processing failure | Check logs, verify file format |

---

## Performance Considerations

### Optimizations

- **UUID Prefixes**: Ensures unique filenames, prevents collisions
- **Streaming Uploads**: Files saved directly without buffering
- **Lazy EXIF Parsing**: Only when needed, with try-catch
- **Page Caching**: PDF pages rendered on-demand
- **Network Validation**: Early rejection of unauthorized clients

### Limits

- **PDF Highlights**: Max 500 per request
- **Folder Listing**: Max 20 folders per request
- **Zoom Level**: Clamped 0.5-3.0 (PDF rendering)
- **Page Numbers**: Validated against page count

---

## Maintenance

### Database Maintenance

```python
# Check DB integrity
sqlite3 uploads.db "PRAGMA integrity_check;"

# Backup database
cp uploads.db uploads.db.backup

# View upload history
sqlite3 uploads.db "SELECT filename, original, upload_time FROM uploads ORDER BY id DESC LIMIT 10;"
```

### Cleanup

```python
# Clear uploads
rm -r uploads/*

# Reset database
rm uploads.db  # Recreates on next upload
```

### Git Integration

```bash
# Update app code
POST /update-app

# Manual update
git pull origin main
```

---

## Development Notes

### Adding New Endpoints

1. Define route handler with `@app.route()` or `@app.get()/@app.post()`
2. Check `security_ok()` for protected endpoints
3. Sanitize inputs using `_safe_folder_and_file()` or similar
4. Return JSON for API endpoints
5. Handle exceptions gracefully

### Extending EXIF Support

Edit `extract_exif_info()` in Server.py:
- Add new ExifTags mapping
- Update db.py schema if needed
- Test with sample images

### Custom Metadata

To add custom metadata:
1. Extend uploads table schema in db.py
2. Add extraction logic in Server.py
3. Update insert_upload() call with new fields
4. Migrate existing databases (ALTER TABLE)

---

## Version History

- **v3**: Current version (see APP_VERSION)
- PDF highlighting support
- WiFi hotspot integration
- EXIF metadata extraction
- Git-based updates

---

## Troubleshooting Guide

### Database Corruption

```
Error: database disk image malformed
Solution: Backup and delete uploads.db, restart server
```

### Module Import Errors

```
Error: No module named 'fitz'
Solution: pip install PyMuPDF
```

### Permission Denied (PDF Highlight)

```
Error: Cannot open file for writing
Solution: Ensure file not locked by other process
```

### Port Already in Use

```
Error: Address already in use
Solution: Kill process on port 5000 or change PORT constant
```

---

## References

- **Flask Documentation**: https://flask.palletsprojects.com/
- **PIL/Pillow**: https://pillow.readthedocs.io/
- **PyMuPDF**: https://pymupdf.readthedocs.io/
- **SQLite**: https://www.sqlite.org/docs.html
