# VialReport

Android mobile application for citizen reporting of road incidents, with a REST backend and AI-based photo validation. Citizens report issues (potholes, damaged traffic lights, flooding, etc.), administrators manage the status of each report, and work crews handle resolution.

**Deployed backend:** https://proyecto-vialreport-8it4.onrender.com/
**Repository:** https://github.com/dajozu2513/Proyecto-VialReport

---

## Stack

| Layer | Technology |
|---|---|
| Android (Frontend) | Kotlin 2.0.21 + Jetpack Compose (BOM 2025.08) |
| Navigation | Jetpack Navigation 2.9.3 |
| DI | Hilt 2.57.1 |
| HTTP | Retrofit 2.11 + OkHttp 4.12 |
| Maps | OSMDroid 6.1.20 |
| Images | Coil 2.7.0 |
| Backend | Ktor 2.3.7 (Kotlin/JVM) |
| Database | MongoDB Atlas (coroutine driver 5.1) |
| Auth | JWT (Auth0 java-jwt 4.4) |
| AI Validation | Google Gemini 1.5 Flash |
| Deployment | Render (Docker) |

---

## Repository Structure

```
VialReport/
├── Frontend/          — Android app (Kotlin + Jetpack Compose)
└── Backend/           — Ktor server (JVM)
    ├── app/src/main/  — Kotlin code
    ├── Dockerfile
    ├── .env.example
    └── VialReport.postman_collection.json
```

## Implemented Features

- Register / Login / Logout with JWT
- Incident reporting with GPS location and automatic reverse geocoding
- Photo upload with Gemini AI validation (rejects images unrelated to road incidents)
- Map view with status-based markers (OSMDroid)
- Admin panel with statistics and status management
- Status change history per report
- Profile editing
- Photo deletion by owner or admin

## Roles

| Role | Permissions |
|---|---|
| `citizen` | Creates and views their own reports |
| `admin` | Views all reports, changes statuses, accesses statistics |
| `crew_member` | Pending frontend implementation |

## REST API (summary)

```
POST   /auth/register
POST   /auth/login
GET    /auth/me
PUT    /auth/me
GET    /incident-types
GET    /reports
POST   /reports
GET    /reports/{id}
PUT    /reports/{id}
PUT    /reports/{id}/status          — admin
DELETE /reports/{id}
POST   /reports/{id}/photos
DELETE /reports/{id}/photos/{photoId}
GET    /map/reports
GET    /admin/stats                  — admin
GET    /notifications
```

Full Postman collection available at `Backend/VialReport.postman_collection.json`.

## Backend Configuration

Copy `.env.example` to `.env` and fill in:

```env
PORT=8080
MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/
JWT_SECRET=<long-random-string>
JWT_ISSUER=vialreport-api
JWT_AUDIENCE=vialreport-client
GEMINI_API_KEY=<key-from-aistudio.google.com>
UPLOAD_DIR=./uploads
```

### Run Backend Locally

```powershell
$env:MONGODB_URI  = "mongodb+srv://..."
$env:JWT_SECRET   = "my-secret"
$env:JWT_ISSUER   = "vialreport-api"
$env:JWT_AUDIENCE = "vialreport-client"
.\gradlew :app:run
```

### Docker

```bash
docker build -t vialreport-backend .
docker run -p 8080:8080 \
  -e MONGODB_URI="..." \
  -e JWT_SECRET="..." \
  -e JWT_ISSUER="vialreport-api" \
  -e JWT_AUDIENCE="vialreport-client" \
  vialreport-backend
```

### Frontend

Open `Frontend/` in Android Studio and run **Build → Build APK(s)**, or run directly on an emulator/device.

## Design System

Dark Jade color palette: `#2D6A4F` (primary), `#F1EFE8` (background), with dark mode support. `dynamicColor = false` — the theme is never overridden by the system wallpaper.

---

Developed by **Joel Soto**
Course: Mobile Platforms — Universidad Nacional de Costa Rica, 2026
