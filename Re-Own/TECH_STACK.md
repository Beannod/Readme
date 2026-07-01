# Re-Own — Technology Stack Reference

## Runtime Environments

| Component | Version |
|---|---|
| Python | 3.12.10 |
| Node.js | 24.13.1 |
| npm | 11.8.0 |
| TypeScript (mobile) | 4.8.4 |

---

## Backend (Python / FastAPI)

| Package | Version | Purpose |
|---|---|---|
| fastapi | 0.118.3 | Web framework / API |
| uvicorn | 0.37.0 | ASGI server |
| starlette | 0.48.0 | ASGI toolkit (FastAPI base) |
| pydantic | 2.12.0 | Data validation / schemas |
| pyodbc | 5.2.0 | SQL Server database driver |
| SQLAlchemy | 2.0.44 | ORM (optional, present) |
| passlib | 1.7.4 | Password hashing (pbkdf2_sha256) |
| python-jose | 3.5.0 | JWT token creation/verification |
| cryptography | 46.0.2 | Cryptographic primitives |
| python-multipart | 0.0.20 | File upload support |
| email-validator | 2.3.0 | Email validation |
| anyio | 4.11.0 | Async I/O |
| click | 8.3.0 | CLI utilities |

---

## Database

| Item | Detail |
|---|---|
| Engine | Microsoft SQL Server (SQLEXPRESS) |
| Connection | Named pipe via `pyodbc` |
| Access pattern | Stored procedures (`StoredProcedures.execute_sp`) |
| Schema file | `backend/database/complete_database.sql` |

---

## Frontend (Web)

| Item | Detail |
|---|---|
| Language | HTML5, CSS3, JavaScript (ES6+) |
| Framework | Vanilla (no framework) |
| UI Library | Bootstrap |
| Served on | Python `http.server` — port 8080 |
| Auth | JWT stored client-side, sent via `Authorization` header |

---

## Mobile App (React Native)

| Package | Version | Purpose |
|---|---|---|
| react-native | 0.72.6 | Mobile framework |
| react | 18.2.0 | UI library |
| @react-navigation/native | 6.1.9 | Navigation |
| @react-navigation/bottom-tabs | 6.5.11 | Tab navigation |
| @react-navigation/stack | 6.3.20 | Stack navigation |
| react-native-paper | 5.11.1 | Material UI components |
| react-native-vector-icons | 10.0.2 | Icons |
| @react-native-async-storage/async-storage | 1.23.1 | Local storage |
| rn-fetch-blob | 0.12.0 | File download/upload |
| react-native-gesture-handler | 2.13.4 | Gesture support |
| react-native-screens | 3.22.0 | Native screen management |

---

## Authentication & Security

| Item | Detail |
|---|---|
| Token type | JWT (JSON Web Token) |
| Token claim | `sid` (session ID) |
| Password hashing | `pbkdf2_sha256` via passlib |
| Session storage | Database-backed with sliding window expiry |
| CORS | Configured via FastAPI `CORSMiddleware` |

---

## Ports & Endpoints

| Service | Port | URL |
|---|---|---|
| FastAPI backend | 8000 | http://127.0.0.1:8000 |
| Static frontend | 8080 | http://127.0.0.1:8080 |
| API docs (Swagger) | 8000 | http://127.0.0.1:8000/docs |
| Health check | 8000 | http://127.0.0.1:8000/health |
| File uploads | 8000 | http://127.0.0.1:8000/uploads |

---

## Hosting Cost Estimate (Budget VPS)

| Item | Cost/mo |
|---|---|
| Hetzner CX22 VPS (2 vCPU, 4GB RAM, 40GB SSD) | ~$7 |
| Domain name (amortized) | ~$1 |
| SSL (Let's Encrypt) | $0 |
| SQL Server Express license | $0 |
| **Total** | **~$8/mo** |

> Note: SQL Server Express requires a Windows VPS (~$15–20/mo). To stay on Linux at $7/mo, migrate the database to PostgreSQL.

### One-Time Costs

| Item | Cost |
|---|---|
| Google Play Store (Android) | $25 (one-time) |
| Apple App Store (iOS, if added) | $99/yr |
| Domain name (1 year) | $10–$20 |

---

*Last updated: May 30, 2026*
