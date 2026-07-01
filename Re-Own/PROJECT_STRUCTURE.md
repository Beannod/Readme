# Re-Own Project Structure

This document describes the organization of the Re-Own project.

## Root Directory
```
Re-Own/
├── run.py                  # Main application launcher
├── restart.bat             # Quick restart script
├── README.md               # Project overview
└── .gitignore              # Git ignore rules
```

## Core Directories

### `/backend/` - Backend Application
```
backend/
├── requirements.txt        # Python dependencies
├── app/                    # FastAPI application
│   ├── main.py            # Application entry point
│   ├── database.py        # Database connection & utilities
│   ├── ai_error_tracker.py # AI error tracking
│   ├── core/              # Core functionality
│   │   ├── security.py    # Authentication & JWT
│   │   ├── dependencies.py # Dependency injection
│   │   ├── logging_config.py # Logging setup
│   │   ├── click_logger.py
│   │   └── frontend_error_logger.py
│   ├── models/            # SQLAlchemy models
│   │   ├── user.py
│   │   ├── property.py
│   │   ├── payment.py
│   │   └── ...
│   ├── routers/           # API endpoints
│   │   ├── auth.py
│   │   ├── properties.py
│   │   ├── leases.py
│   │   └── ...
│   └── schemas/           # Pydantic schemas
│       └── ...
├── database/              # Database scripts
│   ├── complete_database.sql      # Full DB schema
│   ├── stored_procedures_core.sql # Core procedures
│   ├── lookups_nepal.sql          # Nepal-specific data
│   ├── lookups_property.sql       # Property lookups
│   └── ...
└── scripts/               # Backend utility scripts
    ├── apply_sql.py       # Apply SQL scripts
    ├── probe_profiles.py
    └── reset_all_passwords_to_email.py
```

### `/frontend/` - Frontend Application
```
frontend/
└── public/
    ├── index.html         # Landing page
    ├── login.html         # Login page
    ├── owner.html         # Owner dashboard
    ├── renter.html        # Renter dashboard
    ├── js/                # JavaScript modules
    │   ├── api.js         # API client
    │   ├── properties.js
    │   └── ...
    ├── css/               # Stylesheets
    └── assets/            # Static assets
```

### `/mobile-app/` - React Native Mobile App
```
mobile-app/
├── App.tsx               # App entry point
├── package.json
├── src/
│   ├── screens/         # Screen components
│   ├── components/      # Reusable components
│   ├── navigation/      # Navigation setup
│   ├── services/        # API services
│   ├── types/           # TypeScript types
│   └── utils/           # Utilities
└── android/             # Android-specific code
```

### `/scripts/` - Project-Level Scripts
Utility scripts for project maintenance:
- `fix_passwords.py` - Password reset utility
- `test_procedure.py` - Procedure testing
- `serve_frontend.py` - Standalone frontend server

### `/tools/` - Development Tools
Testing and diagnostic tools:
- `db_check.py`, `db_diag.py` - Database diagnostics
- `login_test.py` - Authentication testing
- `test_*.py` - Various feature tests

### `/docs/` - Documentation
```
docs/
├── guides/              # User guides
│   └── QUICK_START.md   # Getting started guide
├── architecture/        # Architecture documentation
│   ├── system-architecture.md
│   ├── sequence-diagrams.md
│   └── COMPLETE_APPLICATION_DIAGRAM.md
├── SOFTWARE_FLOW.md     # Application flow documentation
├── CLEANUP_SUMMARY.md   # Maintenance history
└── TODO.md              # Project tasks
```

### `/logs/` - Application Logs
All runtime logs and tracking files:
- `ai_error_log.json` - AI-generated error tracking
- `sql_error_log.json` - SQL error tracking
- `health.json` - Health check status
- `reown_pids.json` - Process IDs
- `*.log` - Various application logs

### `/uploads/` - User Uploads
```
uploads/
└── property_docs/       # Property-related documents
```

### `/backups/` - Database Backups
Historical database scripts and backups organized by date.

## Environment Files
- `.env` - Environment configuration (not in repo)
- `.venv/` - Python virtual environment

## Quick Actions

### Starting the Application
```bash
python run.py
```

### Applying Database Changes
```bash
python backend/scripts/apply_sql.py backend/database/complete_database.sql
```

### Full System Reset
```bash
restart.bat
```

## Naming Conventions
- **Backend**: snake_case for Python files
- **Frontend**: kebab-case for HTML/CSS, camelCase for JS
- **Database**: snake_case for tables/columns
- **Routes**: kebab-case or snake_case URLs under `/api/`

## Port Configuration
- Backend API: `8000`
- Frontend: `8080`
- Mobile App Dev: Points to `http://127.0.0.1:8000/api`
