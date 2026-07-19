# Park Patrol — MVP Specification

**EN:** Park Patrol — Report improper parking  
**MK:** Паркинг Патрола — Пријави непрописно паркирање

**Version:** 1.0 MVP  
**Date:** 2026-07-19  
**Target Launch:** Skopje, North Macedonia

---

## A. Product Brief

### Vision
Enable citizens of Skopje to report improperly parked vehicles with photo evidence, GPS location, and timestamps. Reports flow to city authorities/police for rapid enforcement action.

### User Roles

| Role | Description | Capabilities |
|------|-------------|--------------|
| **Citizen** | Anonymous or registered user reporting violations | Submit reports, view own report history, track status |
| **Moderator** | City staff reviewing incoming reports | Review, approve/reject, flag duplicates, add notes |
| **Authority** | Police/enforcement officers | View approved reports, dispatch, mark resolved, export evidence |
| **Admin** | System administrator | User management, settings, audit logs, analytics |

### User Flows

#### Flow 1: Citizen Submits Report
```
1. Open app → Tap "Report Violation"
2. Camera opens → Take photo of violation
3. App captures GPS automatically (or prompts for manual address if denied)
4. Optional: Add notes (e.g., "Blocking wheelchair ramp")
5. Review summary → Submit
6. Upload queued → Status indicator shows progress
7. Confirmation with report ID
```

#### Flow 2: Moderator Reviews Report
```
1. Login to dashboard → See pending reports queue
2. Click report → View photo, location on map, metadata
3. Decision: Approve / Reject / Flag as duplicate / Request more info
4. Add internal notes → Save
5. Approved reports move to Authority queue
```

#### Flow 3: Authority Takes Action
```
1. Login → See approved reports (list or map view)
2. Filter by area, time, priority
3. Select report → View full evidence package
4. Mark as: Dispatched / Resolved / Unable to Act
5. Add resolution notes
6. Export evidence PDF if needed for citation
```

### Screens (MVP)

#### Mobile App (Citizen)
1. **Home** — "Report Violation" CTA, recent reports (if logged in)
2. **Camera** — Full-screen camera with capture button
3. **Location Confirmation** — Map preview with GPS pin, manual address entry fallback
4. **Report Details** — Add optional notes, violation type dropdown
5. **Review & Submit** — Summary before upload
6. **Upload Status** — Progress indicator, retry option
7. **Report Confirmation** — Success message with report ID
8. **My Reports** — History list with status badges
9. **Settings** — Language, notifications, account

#### Web Dashboard (Moderator/Authority)
1. **Login**
2. **Report Queue** — Filterable table with thumbnails
3. **Map View** — Clustered pins, click for details
4. **Report Detail** — Full evidence, status workflow, notes
5. **User Management** (Admin only)
6. **Audit Log** (Admin only)
7. **Analytics** — Reports per day, resolution rate, hotspots

### MVP vs V2 Backlog

#### MVP (Phase 1)
- [ ] Photo capture with compression
- [ ] GPS location capture
- [ ] Manual address fallback
- [ ] Offline queue with retry
- [ ] Basic auth (email/password)
- [ ] Report submission
- [ ] Moderator review workflow
- [ ] Authority dispatch view
- [ ] Basic rate limiting
- [ ] Audit logging

#### V2 (Future)
- [ ] Push notifications for status updates
- [ ] Video support (short clips)
- [ ] AI-powered license plate detection
- [ ] Duplicate detection via image similarity
- [ ] Gamification (reporter stats)
- [ ] Public heatmap (anonymized)
- [ ] Integration with existing city systems
- [ ] Multi-language support (Albanian, English)
- [ ] Apple/Google sign-in
- [ ] Bulk export for legal proceedings

---

## B. Technical Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENTS                                         │
├─────────────────────┬─────────────────────┬─────────────────────────────────┤
│   iOS App           │   Android App       │   Web Dashboard                 │
│   (React Native)    │   (React Native)    │   (Next.js)                     │
└─────────┬───────────┴─────────┬───────────┴─────────────┬───────────────────┘
          │                     │                         │
          └─────────────────────┼─────────────────────────┘
                                │ HTTPS
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY / CDN                                  │
│                         (Cloudflare / AWS CloudFront)                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           BACKEND API                                        │
│                         (Node.js + Fastify)                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Auth Module  │  │ Reports API  │  │ Upload Svc   │  │ Admin API    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────────────────────┘
          │                     │                         │
          ▼                     ▼                         ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────────┐
│   PostgreSQL    │  │  Redis Cache    │  │   Object Storage (S3/R2)       │
│   (Primary DB)  │  │  + Job Queue    │  │   - Original photos             │
│                 │  │  (BullMQ)       │  │   - Compressed thumbnails       │
└─────────────────┘  └─────────────────┘  └─────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AUDIT LOG STORAGE                                    │
│                    (Append-only table / S3 archive)                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Mobile App** | React Native + Expo | Citizen-facing app for iOS/Android |
| **Web Dashboard** | Next.js 14 (App Router) | Moderator/Authority interface |
| **API Server** | Node.js + Fastify | REST API, business logic |
| **Database** | PostgreSQL 15 | Primary data store |
| **Cache/Queue** | Redis + BullMQ | Rate limiting, job queue |
| **Object Storage** | Cloudflare R2 / AWS S3 | Photo storage |
| **CDN** | Cloudflare | Static assets, DDoS protection |
| **Auth** | JWT + refresh tokens | Stateless authentication |

### Security Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SECURITY LAYERS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  1. TLS 1.3 everywhere (in transit)                                         │
│  2. Cloudflare WAF + rate limiting                                          │
│  3. JWT with short expiry (15min) + refresh tokens (7 days)                 │
│  4. Pre-signed URLs for uploads (expire in 5 min)                           │
│  5. File validation (type, size, dimensions)                                │
│  6. Input sanitization + parameterized queries                              │
│  7. Row-level security in PostgreSQL                                        │
│  8. Encryption at rest (S3 SSE, PostgreSQL TDE)                             │
│  9. Audit logging for all state changes                                     │
│ 10. Secrets in environment (not code)                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## C. Data Model

### Entity Relationship Diagram

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│    users     │       │   reports    │       │    assets    │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │──┐    │ id (PK)      │──┐    │ id (PK)      │
│ email        │  │    │ user_id (FK) │  │    │ report_id(FK)│
│ phone_hash   │  └───>│ status       │  └───>│ type         │
│ role         │       │ lat/lng      │       │ url          │
│ created_at   │       │ address      │       │ hash_sha256  │
│ verified_at  │       │ notes        │       │ size_bytes   │
└──────────────┘       │ created_at   │       │ created_at   │
                       │ device_ts    │       └──────────────┘
                       │ loc_source   │
                       └──────────────┘
                              │
                              ▼
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│ audit_logs   │       │status_history│       │ rate_limits  │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ id (PK)      │       │ id (PK)      │       │ key (PK)     │
│ entity_type  │       │ report_id(FK)│       │ count        │
│ entity_id    │       │ old_status   │       │ window_start │
│ action       │       │ new_status   │       └──────────────┘
│ actor_id     │       │ changed_by   │
│ changes_json │       │ notes        │
│ ip_address   │       │ created_at   │
│ created_at   │       └──────────────┘
└──────────────┘
```

### SQL Schema (PostgreSQL)

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "postgis";

-- Enum types
CREATE TYPE user_role AS ENUM ('citizen', 'moderator', 'authority', 'admin');
CREATE TYPE report_status AS ENUM (
  'pending',      -- Just submitted
  'under_review', -- Moderator looking at it
  'approved',     -- Ready for authority
  'rejected',     -- Invalid/spam
  'dispatched',   -- Authority sent someone
  'resolved',     -- Action taken
  'closed'        -- Final state
);
CREATE TYPE location_source AS ENUM ('gps', 'manual', 'ip_geolocation');
CREATE TYPE asset_type AS ENUM ('photo_original', 'photo_compressed', 'photo_thumbnail');

-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  phone_hash VARCHAR(64), -- For optional SMS verification
  role user_role NOT NULL DEFAULT 'citizen',
  is_verified BOOLEAN NOT NULL DEFAULT FALSE,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  locale VARCHAR(5) DEFAULT 'mk',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  verified_at TIMESTAMPTZ,
  last_login_at TIMESTAMPTZ
);

-- Reports table
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  short_id VARCHAR(10) UNIQUE NOT NULL, -- Human-readable ID like "RP-A3X9K2"
  status report_status NOT NULL DEFAULT 'pending',
  
  -- Location data
  location GEOGRAPHY(POINT, 4326), -- PostGIS point
  location_source location_source NOT NULL,
  address_text VARCHAR(500),
  
  -- Timestamps
  device_timestamp TIMESTAMPTZ NOT NULL, -- From reporter's device
  server_timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(), -- Server receipt time
  
  -- Content
  notes TEXT,
  violation_type VARCHAR(100),
  
  -- Metadata
  device_info JSONB, -- OS, app version, etc.
  ip_address INET,
  
  -- Moderation
  moderator_id UUID REFERENCES users(id),
  moderator_notes TEXT,
  reviewed_at TIMESTAMPTZ,
  
  -- Authority
  authority_id UUID REFERENCES users(id),
  resolution_notes TEXT,
  resolved_at TIMESTAMPTZ,
  
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Assets table (photos)
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  report_id UUID NOT NULL REFERENCES reports(id) ON DELETE CASCADE,
  type asset_type NOT NULL,
  
  -- Storage
  storage_key VARCHAR(500) NOT NULL, -- S3/R2 key
  storage_bucket VARCHAR(100) NOT NULL,
  cdn_url VARCHAR(500),
  
  -- Integrity
  hash_sha256 VARCHAR(64) NOT NULL,
  hash_md5 VARCHAR(32),
  size_bytes BIGINT NOT NULL,
  
  -- Image metadata
  mime_type VARCHAR(50) NOT NULL,
  width INT,
  height INT,
  exif_data JSONB, -- Stripped of sensitive data
  
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Status history (immutable audit trail)
CREATE TABLE status_history (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  report_id UUID NOT NULL REFERENCES reports(id) ON DELETE CASCADE,
  old_status report_status,
  new_status report_status NOT NULL,
  changed_by UUID REFERENCES users(id),
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Audit logs (immutable, append-only)
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  entity_type VARCHAR(50) NOT NULL, -- 'report', 'user', 'asset'
  entity_id UUID NOT NULL,
  action VARCHAR(50) NOT NULL, -- 'create', 'update', 'delete', 'view'
  actor_id UUID REFERENCES users(id),
  actor_role user_role,
  changes JSONB, -- {field: {old: x, new: y}}
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_reports_status ON reports(status);
CREATE INDEX idx_reports_user ON reports(user_id);
CREATE INDEX idx_reports_location ON reports USING GIST(location);
CREATE INDEX idx_reports_created ON reports(created_at DESC);
CREATE INDEX idx_reports_short_id ON reports(short_id);
CREATE INDEX idx_assets_report ON assets(report_id);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_logs_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_logs_created ON audit_logs(created_at DESC);

-- Row-level security
ALTER TABLE reports ENABLE ROW LEVEL SECURITY;

CREATE POLICY citizen_own_reports ON reports
  FOR SELECT TO citizen
  USING (user_id = current_setting('app.current_user_id')::UUID);

CREATE POLICY moderator_all_reports ON reports
  FOR ALL TO moderator
  USING (TRUE);

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER reports_updated_at
  BEFORE UPDATE ON reports
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

## D. API Design

### Authentication

**Strategy:** JWT access tokens (15 min) + HTTP-only refresh tokens (7 days)

```
Authorization: Bearer <access_token>
```

### Base URL
```
Production: https://api.parkpatrol.mk/v1
Staging:    https://api-staging.parkpatrol.mk/v1
```

### Endpoints

#### Authentication

```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "locale": "mk"
}

Response 201:
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "role": "citizen",
    "isVerified": false
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g..."
}
```

```http
POST /auth/login
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response 200:
{
  "user": {...},
  "accessToken": "...",
  "refreshToken": "..."
}
```

```http
POST /auth/refresh
{
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g..."
}

Response 200:
{
  "accessToken": "...",
  "refreshToken": "..."
}
```

#### Upload (Pre-signed URLs)

```http
POST /uploads/request
Authorization: Bearer <token>

{
  "filename": "photo_001.jpg",
  "contentType": "image/jpeg",
  "size": 2048576
}

Response 200:
{
  "uploadId": "up_123abc",
  "uploadUrl": "https://storage.parkpatrol.mk/uploads/tmp/...",
  "fields": {
    "key": "tmp/550e8400.../photo_001.jpg",
    "policy": "...",
    "signature": "..."
  },
  "expiresAt": "2026-07-19T12:05:00Z"
}
```

```http
POST /uploads/{uploadId}/confirm
Authorization: Bearer <token>

{
  "sha256": "abc123def456..."
}

Response 200:
{
  "assetId": "550e8400-e29b-41d4-a716-446655440001",
  "status": "processed",
  "urls": {
    "original": "https://cdn.parkpatrol.mk/assets/...",
    "thumbnail": "https://cdn.parkpatrol.mk/assets/.../thumb.jpg"
  }
}
```

#### Reports

```http
POST /reports
Authorization: Bearer <token>

{
  "assetIds": ["550e8400-e29b-41d4-a716-446655440001"],
  "location": {
    "lat": 41.9981,
    "lng": 21.4254,
    "source": "gps",
    "accuracy": 10.5
  },
  "address": "ул. Македонија 5, Центар",
  "deviceTimestamp": "2026-07-19T11:30:00+02:00",
  "notes": "Блокира тротоар",
  "violationType": "sidewalk_parking"
}

Response 201:
{
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "shortId": "RP-A3X9K2",
  "status": "pending",
  "createdAt": "2026-07-19T11:30:05Z"
}
```

```http
GET /reports
Authorization: Bearer <token>
Query: ?status=pending&limit=20&offset=0

Response 200:
{
  "data": [
    {
      "id": "...",
      "shortId": "RP-A3X9K2",
      "status": "pending",
      "thumbnailUrl": "https://cdn.parkpatrol.mk/...",
      "location": {"lat": 41.9981, "lng": 21.4254},
      "address": "ул. Македонија 5",
      "createdAt": "2026-07-19T11:30:05Z"
    }
  ],
  "pagination": {
    "total": 150,
    "limit": 20,
    "offset": 0
  }
}
```

```http
GET /reports/{id}
Authorization: Bearer <token>

Response 200:
{
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "shortId": "RP-A3X9K2",
  "status": "pending",
  "location": {
    "lat": 41.9981,
    "lng": 21.4254,
    "source": "gps"
  },
  "address": "ул. Македонија 5, Центар",
  "notes": "Блокира тротоар",
  "violationType": "sidewalk_parking",
  "assets": [
    {
      "id": "...",
      "type": "photo_original",
      "url": "https://cdn.parkpatrol.mk/...",
      "hash": "abc123..."
    }
  ],
  "deviceTimestamp": "2026-07-19T11:30:00+02:00",
  "serverTimestamp": "2026-07-19T11:30:05Z",
  "statusHistory": [
    {
      "status": "pending",
      "changedAt": "2026-07-19T11:30:05Z"
    }
  ]
}
```

```http
PATCH /reports/{id}/status
Authorization: Bearer <token>
Role: moderator, authority

{
  "status": "approved",
  "notes": "Valid violation, clear evidence"
}

Response 200:
{
  "id": "...",
  "status": "approved",
  "updatedAt": "2026-07-19T11:45:00Z"
}
```

#### Admin Endpoints

```http
GET /admin/reports/export
Authorization: Bearer <token>
Role: authority, admin
Query: ?from=2026-07-01&to=2026-07-19&format=csv

Response 200: (CSV file download)
```

```http
GET /admin/audit-logs
Authorization: Bearer <token>
Role: admin
Query: ?entityType=report&entityId=...&limit=50

Response 200:
{
  "data": [
    {
      "id": "...",
      "entityType": "report",
      "action": "update",
      "changes": {"status": {"old": "pending", "new": "approved"}},
      "actor": {"id": "...", "email": "mod@skopje.gov.mk"},
      "createdAt": "2026-07-19T11:45:00Z"
    }
  ]
}
```

### Rate Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| POST /auth/* | 5 | 1 min |
| POST /reports | 10 | 1 hour |
| POST /uploads/* | 20 | 1 hour |
| GET /* | 100 | 1 min |
| Admin endpoints | 200 | 1 min |

### Error Responses

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request body",
    "details": [
      {"field": "location.lat", "message": "Must be between -90 and 90"}
    ]
  }
}
```

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid input |
| UNAUTHORIZED | 401 | Missing/invalid token |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| RATE_LIMITED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |

---

## E. Mobile Implementation Plan

### Recommended Stack: React Native + Expo

**Rationale:**
- Single codebase for iOS + Android
- Expo provides managed camera, location, file system APIs
- Over-the-air updates for quick fixes
- Strong ecosystem, good docs
- JavaScript/TypeScript familiar to web developers

### Project Structure

```
mobile/
├── app/                    # Expo Router screens
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── (main)/
│   │   ├── index.tsx       # Home
│   │   ├── report/
│   │   │   ├── camera.tsx
│   │   │   ├── location.tsx
│   │   │   ├── details.tsx
│   │   │   └── review.tsx
│   │   ├── history.tsx
│   │   └── settings.tsx
│   └── _layout.tsx
├── components/
│   ├── ui/                 # Buttons, inputs, cards
│   ├── Camera/
│   ├── LocationPicker/
│   └── UploadStatus/
├── services/
│   ├── api.ts              # API client
│   ├── auth.ts             # Auth state
│   ├── upload.ts           # Upload queue
│   └── location.ts         # GPS helpers
├── stores/
│   ├── authStore.ts        # Zustand auth
│   ├── reportStore.ts      # Draft reports
│   └── uploadStore.ts      # Upload queue
├── utils/
│   ├── imageCompressor.ts
│   ├── hash.ts
│   └── offline.ts
└── app.config.ts
```

### Key Modules

#### 1. Camera Module
```typescript
// services/camera.ts
import * as ImagePicker from 'expo-image-picker';
import * as ImageManipulator from 'expo-image-manipulator';

export async function capturePhoto(): Promise<PhotoResult> {
  const { status } = await ImagePicker.requestCameraPermissionsAsync();
  if (status !== 'granted') throw new Error('Camera permission denied');
  
  const result = await ImagePicker.launchCameraAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    quality: 1, // Max quality for original
    exif: true,
  });
  
  if (result.canceled) throw new Error('Cancelled');
  
  const original = result.assets[0];
  
  // Create compressed version for upload
  const compressed = await ImageManipulator.manipulateAsync(
    original.uri,
    [{ resize: { width: 1920 } }], // Max 1920px wide
    { compress: 0.8, format: ImageManipulator.SaveFormat.JPEG }
  );
  
  return {
    originalUri: original.uri,
    compressedUri: compressed.uri,
    width: original.width,
    height: original.height,
    exif: original.exif,
  };
}
```

#### 2. Location Module
```typescript
// services/location.ts
import * as Location from 'expo-location';

export async function getCurrentLocation(): Promise<LocationResult> {
  const { status } = await Location.requestForegroundPermissionsAsync();
  
  if (status !== 'granted') {
    return { source: 'manual', requiresInput: true };
  }
  
  const location = await Location.getCurrentPositionAsync({
    accuracy: Location.Accuracy.High,
  });
  
  return {
    source: 'gps',
    lat: location.coords.latitude,
    lng: location.coords.longitude,
    accuracy: location.coords.accuracy,
    timestamp: location.timestamp,
  };
}

// Reverse geocoding for display
export async function reverseGeocode(lat: number, lng: number): Promise<string> {
  const [result] = await Location.reverseGeocodeAsync({ latitude: lat, longitude: lng });
  if (!result) return '';
  return `${result.street || ''} ${result.streetNumber || ''}, ${result.district || result.city || ''}`.trim();
}
```

#### 3. Upload Queue (Offline Support)
```typescript
// stores/uploadStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';
import NetInfo from '@react-native-community/netinfo';

interface UploadTask {
  id: string;
  reportData: ReportDraft;
  status: 'queued' | 'uploading' | 'success' | 'error';
  retryCount: number;
  error?: string;
  createdAt: number;
}

interface UploadStore {
  tasks: UploadTask[];
  addTask: (report: ReportDraft) => void;
  processQueue: () => Promise<void>;
  retryTask: (id: string) => void;
}

export const useUploadStore = create<UploadStore>()(
  persist(
    (set, get) => ({
      tasks: [],
      
      addTask: (reportData) => {
        const task: UploadTask = {
          id: uuid(),
          reportData,
          status: 'queued',
          retryCount: 0,
          createdAt: Date.now(),
        };
        set((state) => ({ tasks: [...state.tasks, task] }));
        get().processQueue();
      },
      
      processQueue: async () => {
        const netInfo = await NetInfo.fetch();
        if (!netInfo.isConnected) return;
        
        const { tasks } = get();
        const queued = tasks.filter(t => t.status === 'queued');
        
        for (const task of queued) {
          set((state) => ({
            tasks: state.tasks.map(t => 
              t.id === task.id ? { ...t, status: 'uploading' } : t
            )
          }));
          
          try {
            await uploadReport(task.reportData);
            set((state) => ({
              tasks: state.tasks.map(t =>
                t.id === task.id ? { ...t, status: 'success' } : t
              )
            }));
          } catch (error) {
            set((state) => ({
              tasks: state.tasks.map(t =>
                t.id === task.id ? {
                  ...t,
                  status: 'error',
                  error: error.message,
                  retryCount: t.retryCount + 1
                } : t
              )
            }));
          }
        }
      },
      
      retryTask: (id) => {
        set((state) => ({
          tasks: state.tasks.map(t =>
            t.id === id ? { ...t, status: 'queued', error: undefined } : t
          )
        }));
        get().processQueue();
      },
    }),
    {
      name: 'upload-queue',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);

// Listen for network changes
NetInfo.addEventListener((state) => {
  if (state.isConnected) {
    useUploadStore.getState().processQueue();
  }
});
```

#### 4. Upload Service with Pre-signed URLs
```typescript
// services/upload.ts
import * as FileSystem from 'expo-file-system';
import * as Crypto from 'expo-crypto';

export async function uploadReport(draft: ReportDraft): Promise<Report> {
  // 1. Request pre-signed URL
  const uploadRequest = await api.post('/uploads/request', {
    filename: `report_${Date.now()}.jpg`,
    contentType: 'image/jpeg',
    size: draft.photoSize,
  });
  
  // 2. Calculate hash before upload
  const fileContent = await FileSystem.readAsStringAsync(draft.compressedUri, {
    encoding: FileSystem.EncodingType.Base64,
  });
  const hash = await Crypto.digestStringAsync(
    Crypto.CryptoDigestAlgorithm.SHA256,
    fileContent
  );
  
  // 3. Upload to pre-signed URL
  await FileSystem.uploadAsync(uploadRequest.uploadUrl, draft.compressedUri, {
    httpMethod: 'PUT',
    uploadType: FileSystem.FileSystemUploadType.BINARY_CONTENT,
    headers: {
      'Content-Type': 'image/jpeg',
    },
  });
  
  // 4. Confirm upload with hash
  const asset = await api.post(`/uploads/${uploadRequest.uploadId}/confirm`, {
    sha256: hash,
  });
  
  // 5. Create report
  const report = await api.post('/reports', {
    assetIds: [asset.assetId],
    location: draft.location,
    address: draft.address,
    deviceTimestamp: draft.timestamp,
    notes: draft.notes,
    violationType: draft.violationType,
  });
  
  return report;
}
```

### Dependencies (package.json)

```json
{
  "dependencies": {
    "expo": "~51.0.0",
    "expo-camera": "~15.0.0",
    "expo-image-picker": "~15.0.0",
    "expo-image-manipulator": "~12.0.0",
    "expo-location": "~17.0.0",
    "expo-file-system": "~17.0.0",
    "expo-crypto": "~13.0.0",
    "expo-secure-store": "~13.0.0",
    "expo-router": "~3.5.0",
    "@react-native-community/netinfo": "^11.0.0",
    "zustand": "^4.5.0",
    "react-query": "^5.0.0",
    "axios": "^1.6.0"
  }
}
```

---

## F. Web/Admin Dashboard Plan

### Stack
- **Framework:** Next.js 14 (App Router)
- **UI:** shadcn/ui + Tailwind CSS
- **State:** TanStack Query (server state) + Zustand (client state)
- **Maps:** Mapbox GL JS or Leaflet
- **Tables:** TanStack Table
- **Auth:** NextAuth.js with JWT strategy

### Project Structure

```
dashboard/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx          # Sidebar + header
│   │   ├── page.tsx            # Overview/stats
│   │   ├── reports/
│   │   │   ├── page.tsx        # List view
│   │   │   └── [id]/page.tsx   # Detail view
│   │   ├── map/page.tsx        # Map view
│   │   ├── users/page.tsx      # Admin only
│   │   └── audit/page.tsx      # Admin only
│   └── api/auth/[...nextauth]/route.ts
├── components/
│   ├── ui/                     # shadcn components
│   ├── reports/
│   │   ├── ReportTable.tsx
│   │   ├── ReportDetail.tsx
│   │   ├── StatusBadge.tsx
│   │   └── StatusWorkflow.tsx
│   ├── map/
│   │   ├── ReportMap.tsx
│   │   └── ReportMarker.tsx
│   └── layout/
│       ├── Sidebar.tsx
│       └── Header.tsx
├── lib/
│   ├── api.ts
│   ├── auth.ts
│   └── utils.ts
└── types/
    └── index.ts
```

### Key Views

#### 1. Report Queue (List View)
```tsx
// components/reports/ReportTable.tsx
export function ReportTable() {
  const { data, isLoading } = useQuery({
    queryKey: ['reports', filters],
    queryFn: () => api.getReports(filters),
  });

  return (
    <div className="space-y-4">
      {/* Filters */}
      <div className="flex gap-4">
        <StatusFilter value={status} onChange={setStatus} />
        <DateRangePicker value={dateRange} onChange={setDateRange} />
        <SearchInput value={search} onChange={setSearch} />
      </div>
      
      {/* Table */}
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>ID</TableHead>
            <TableHead>Photo</TableHead>
            <TableHead>Location</TableHead>
            <TableHead>Status</TableHead>
            <TableHead>Submitted</TableHead>
            <TableHead>Actions</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          {data?.reports.map((report) => (
            <TableRow key={report.id}>
              <TableCell>{report.shortId}</TableCell>
              <TableCell>
                <img src={report.thumbnailUrl} className="w-16 h-16 object-cover rounded" />
              </TableCell>
              <TableCell>{report.address || `${report.location.lat.toFixed(4)}, ${report.location.lng.toFixed(4)}`}</TableCell>
              <TableCell><StatusBadge status={report.status} /></TableCell>
              <TableCell>{formatDate(report.createdAt)}</TableCell>
              <TableCell>
                <Link href={`/reports/${report.id}`}>
                  <Button variant="outline" size="sm">Review</Button>
                </Link>
              </TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </div>
  );
}
```

#### 2. Map View
```tsx
// components/map/ReportMap.tsx
import Map, { Marker, Popup } from 'react-map-gl';

export function ReportMap() {
  const { data } = useQuery({
    queryKey: ['reports', 'map', bounds],
    queryFn: () => api.getReportsInBounds(bounds),
  });

  return (
    <Map
      initialViewState={{
        latitude: 41.9981,
        longitude: 21.4254,
        zoom: 13
      }}
      style={{ width: '100%', height: '100%' }}
      mapStyle="mapbox://styles/mapbox/streets-v12"
    >
      {data?.reports.map((report) => (
        <Marker
          key={report.id}
          latitude={report.location.lat}
          longitude={report.location.lng}
        >
          <div 
            className={cn(
              "w-4 h-4 rounded-full border-2 border-white shadow",
              statusColors[report.status]
            )}
            onClick={() => setSelected(report)}
          />
        </Marker>
      ))}
      
      {selected && (
        <Popup
          latitude={selected.location.lat}
          longitude={selected.location.lng}
          onClose={() => setSelected(null)}
        >
          <ReportPopupCard report={selected} />
        </Popup>
      )}
    </Map>
  );
}
```

#### 3. Report Detail with Status Workflow
```tsx
// components/reports/ReportDetail.tsx
export function ReportDetail({ reportId }: { reportId: string }) {
  const { data: report } = useQuery({
    queryKey: ['report', reportId],
    queryFn: () => api.getReport(reportId),
  });
  
  const updateStatus = useMutation({
    mutationFn: (data: StatusUpdate) => api.updateReportStatus(reportId, data),
    onSuccess: () => queryClient.invalidateQueries(['report', reportId]),
  });

  return (
    <div className="grid grid-cols-2 gap-6">
      {/* Left: Photo + Map */}
      <div className="space-y-4">
        <Card>
          <img 
            src={report.assets[0].url} 
            className="w-full rounded-lg cursor-zoom-in"
            onClick={() => openLightbox(report.assets[0].url)}
          />
        </Card>
        <Card className="h-64">
          <MiniMap lat={report.location.lat} lng={report.location.lng} />
        </Card>
      </div>
      
      {/* Right: Details + Actions */}
      <div className="space-y-4">
        <Card>
          <CardHeader>
            <CardTitle>Report {report.shortId}</CardTitle>
            <StatusBadge status={report.status} />
          </CardHeader>
          <CardContent className="space-y-2">
            <DetailRow label="Location" value={report.address} />
            <DetailRow label="GPS Source" value={report.location.source} />
            <DetailRow label="Device Time" value={formatDate(report.deviceTimestamp)} />
            <DetailRow label="Server Time" value={formatDate(report.serverTimestamp)} />
            <DetailRow label="Notes" value={report.notes || '—'} />
            <DetailRow label="File Hash" value={report.assets[0].hash.slice(0, 16) + '...'} />
          </CardContent>
        </Card>
        
        {/* Status Actions */}
        <Card>
          <CardHeader>
            <CardTitle>Take Action</CardTitle>
          </CardHeader>
          <CardContent>
            <StatusWorkflow 
              currentStatus={report.status}
              onUpdate={(status, notes) => updateStatus.mutate({ status, notes })}
            />
          </CardContent>
        </Card>
        
        {/* Status History */}
        <Card>
          <CardHeader>
            <CardTitle>History</CardTitle>
          </CardHeader>
          <CardContent>
            <Timeline events={report.statusHistory} />
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

#### 4. Export Functionality
```tsx
// app/(dashboard)/reports/page.tsx
export function ExportButton() {
  const handleExport = async (format: 'csv' | 'pdf') => {
    const blob = await api.exportReports({ 
      ...currentFilters, 
      format 
    });
    downloadBlob(blob, `reports-${Date.now()}.${format}`);
  };

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline">
          <Download className="w-4 h-4 mr-2" />
          Export
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent>
        <DropdownMenuItem onClick={() => handleExport('csv')}>
          Export as CSV
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => handleExport('pdf')}>
          Export as PDF (with photos)
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

---

## G. Deployment Plan

### Recommended Cloud: Cloudflare + Supabase (Cost-Optimized)

For a pilot in Skopje with limited budget, this stack minimizes costs while maintaining reliability.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DEPLOYMENT ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                      │
│  │   Mobile    │    │  Dashboard  │    │    API      │                      │
│  │   (Expo)    │    │  (Vercel)   │    │  (Railway)  │                      │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘                      │
│         │                  │                  │                              │
│         └──────────────────┼──────────────────┘                              │
│                            │                                                 │
│                            ▼                                                 │
│                   ┌─────────────────┐                                        │
│                   │   Cloudflare    │                                        │
│                   │   (CDN + WAF)   │                                        │
│                   └────────┬────────┘                                        │
│                            │                                                 │
│         ┌──────────────────┼──────────────────┐                              │
│         │                  │                  │                              │
│         ▼                  ▼                  ▼                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                      │
│  │  Supabase   │    │ Cloudflare  │    │   Upstash   │                      │
│  │  Postgres   │    │     R2      │    │    Redis    │                      │
│  │             │    │  (Storage)  │    │   (Queue)   │                      │
│  └─────────────┘    └─────────────┘    └─────────────┘                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Service Selection

| Component | Service | Monthly Cost (Pilot) | Rationale |
|-----------|---------|---------------------|-----------|
| **Database** | Supabase (Free → Pro) | $0–$25 | PostgreSQL + PostGIS, auth built-in, 500MB free |
| **API Hosting** | Railway | $5–$20 | Simple deploys, scales automatically |
| **Dashboard** | Vercel | $0–$20 | Free for small teams, great Next.js support |
| **Object Storage** | Cloudflare R2 | ~$5 | No egress fees (critical for photos) |
| **CDN/WAF** | Cloudflare (Free) | $0 | DDoS protection, SSL, caching |
| **Redis/Queue** | Upstash | $0–$10 | Serverless Redis, pay-per-request |
| **Mobile** | Expo EAS | $0–$29 | Free builds, OTA updates |
| **Monitoring** | Sentry (Free) | $0 | Error tracking, 5k events/mo |
| **Logging** | Axiom (Free) | $0 | 500GB ingest/mo |

**Estimated Monthly Cost:** $10–$100 for pilot phase

### Alternative: AWS (More Control, Higher Cost)

| Component | Service | Monthly Cost |
|-----------|---------|--------------|
| Database | RDS PostgreSQL (db.t3.micro) | ~$15 |
| API | ECS Fargate or Lambda | ~$20–$50 |
| Storage | S3 + CloudFront | ~$10–$30 |
| Queue | SQS | ~$1 |
| Cache | ElastiCache Redis | ~$15 |

### Environment Configuration

```yaml
# docker-compose.yml (local development)
version: '3.8'
services:
  db:
    image: postgis/postgis:15-3.3
    environment:
      POSTGRES_DB: parkpatrol
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  api:
    build: ./api
    ports:
      - "3001:3001"
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/parkpatrol
      REDIS_URL: redis://redis:6379
      JWT_SECRET: dev-secret-change-in-prod
      R2_BUCKET: parkpatrol-dev
      R2_ACCESS_KEY_ID: ${R2_ACCESS_KEY_ID}
      R2_SECRET_ACCESS_KEY: ${R2_SECRET_ACCESS_KEY}
    depends_on:
      - db
      - redis

volumes:
  pgdata:
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test

  deploy-api:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: railwayapp/railway-deploy@v1
        with:
          railway_token: ${{ secrets.RAILWAY_TOKEN }}
          service: api

  deploy-dashboard:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          working-directory: ./dashboard
```

### Monitoring Setup

```typescript
// api/src/monitoring.ts
import * as Sentry from '@sentry/node';
import { logger } from './logger';

// Initialize Sentry
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // 10% of transactions
});

// Health check endpoint
app.get('/health', async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    storage: await checkStorage(),
  };
  
  const healthy = Object.values(checks).every(Boolean);
  res.status(healthy ? 200 : 503).json({ status: healthy ? 'ok' : 'degraded', checks });
});

// Request logging
app.addHook('onResponse', (request, reply) => {
  logger.info({
    method: request.method,
    url: request.url,
    statusCode: reply.statusCode,
    responseTime: reply.getResponseTime(),
    userId: request.user?.id,
  });
});
```

---

## H. Risks & Mitigations

### 1. Legal/Regulatory Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **GDPR/Data Protection Compliance** | High | Minimize PII; document lawful basis (legitimate interest for public safety); implement data retention (auto-delete after 1 year); provide deletion requests |
| **Evidence Admissibility** | Medium | Hash all files; maintain chain of custody via audit logs; timestamp from multiple sources; document location source |
| **Liability for False Reports** | Medium | Terms of service with clear penalties; require account verification; moderation before authority action |
| **Cross-border Data Transfers** | Low | Use EU-based hosting (Cloudflare EU, AWS Frankfurt) |

### 2. Operational Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **System Downtime** | High | Multi-region failover; offline queue on mobile; health monitoring with PagerDuty |
| **Data Loss** | Critical | Daily backups to separate region; immutable audit logs in S3; 30-day retention |
| **Scale Issues** | Medium | Start with rate limits; auto-scaling on Railway/Vercel; queue for async processing |
| **Staff Overwhelm** | Medium | Prioritization system; batch actions; daily limits per moderator |

### 3. Abuse/Misuse Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Spam/Fake Reports** | High | Rate limits (10/hour per user); email verification; moderator review before authority sees |
| **Duplicate Reports** | Medium | Geofencing: flag reports within 50m + 30min window; visual duplicate detection (v2) |
| **Harassment via Reporting** | High | Never expose reporter identity; flag patterns (same vehicle/location); human review required |
| **Photo Manipulation** | Medium | Hash verification; EXIF validation; flag re-uploaded photos |
| **Malicious Uploads** | High | File type validation; virus scanning; size limits; content moderation (v2) |

### 4. Privacy Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Reporter Identification** | High | No public display of reporter; minimal data collection; separate auth from reports in DB |
| **Vehicle Owner Harassment** | Medium | Authority-only access to photos; watermark with "Official Use Only" |
| **Location Tracking** | Medium | Don't track user location history; only store per-report |
| **Data Breach** | Critical | Encryption at rest; minimal PII; security audits; breach response plan |

### 5. Technical Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **GPS Spoofing** | Medium | Cross-reference with IP geolocation; flag mismatches; manual verification for suspicious |
| **API Abuse** | High | Rate limiting; WAF rules; API keys for mobile; CORS restrictions |
| **Third-party Dependencies** | Low | Pin versions; regular updates; fallback providers |

### Terms of Service Key Points

```markdown
## Terms of Service (Summary)

1. **Accurate Reporting**: Users must submit truthful reports with genuine 
   photos taken at the time of violation.

2. **No Harassment**: Repeated reports targeting specific individuals or 
   vehicles without valid violations is prohibited.

3. **Account Suspension**: False reports, spam, or abuse results in immediate 
   account suspension.

4. **Legal Cooperation**: We may share data with law enforcement upon valid 
   legal request.

5. **No Guarantee of Action**: Submitting a report does not guarantee 
   enforcement action.

6. **Data Retention**: Reports are retained for 12 months, then anonymized 
   or deleted.

7. **Privacy**: Reporter identity is never shared publicly. Photos may be 
   used for enforcement purposes only.
```

---

## I. Task Breakdown

### Epic 1: Project Setup & Infrastructure (Week 1)
| Story | Estimate | Priority |
|-------|----------|----------|
| Set up monorepo (Turborepo) with API, mobile, dashboard | 4h | P0 |
| Configure PostgreSQL + PostGIS schema | 4h | P0 |
| Set up Cloudflare R2 bucket + CDN | 2h | P0 |
| Configure Redis/Upstash for queue + rate limiting | 2h | P0 |
| Set up CI/CD pipelines | 4h | P0 |
| Configure Sentry + logging | 2h | P1 |

### Epic 2: Authentication & Users (Week 1-2)
| Story | Estimate | Priority |
|-------|----------|----------|
| Implement JWT auth with refresh tokens | 6h | P0 |
| User registration with email verification | 4h | P0 |
| Password reset flow | 3h | P1 |
| Role-based access control (RBAC) | 4h | P0 |
| Rate limiting middleware | 3h | P0 |

### Epic 3: Mobile App Core (Week 2-3)
| Story | Estimate | Priority |
|-------|----------|----------|
| Expo project setup + navigation | 4h | P0 |
| Camera capture with compression | 6h | P0 |
| GPS location capture + fallback | 6h | P0 |
| Manual address entry with autocomplete | 4h | P1 |
| Report creation form | 4h | P0 |
| Offline queue with persistence | 8h | P0 |
| Upload progress UI | 3h | P0 |
| Report history screen | 4h | P1 |
| Settings + language toggle | 2h | P2 |

### Epic 4: Backend API (Week 2-3)
| Story | Estimate | Priority |
|-------|----------|----------|
| Pre-signed upload URL generation | 4h | P0 |
| Upload confirmation + hash validation | 4h | P0 |
| Image processing (thumbnail, strip EXIF) | 4h | P0 |
| Report CRUD endpoints | 6h | P0 |
| Status workflow logic | 4h | P0 |
| Audit logging middleware | 4h | P0 |
| Duplicate detection (geo + time) | 6h | P1 |
| Export endpoints (CSV, PDF) | 4h | P1 |

### Epic 5: Admin Dashboard (Week 3-4)
| Story | Estimate | Priority |
|-------|----------|----------|
| Next.js project setup + auth | 4h | P0 |
| Report list view with filters | 6h | P0 |
| Report detail view | 4h | P0 |
| Status change workflow UI | 4h | P0 |
| Map view with clusters | 6h | P1 |
| User management (admin) | 4h | P1 |
| Audit log viewer (admin) | 3h | P1 |
| Analytics dashboard | 4h | P2 |
| Export functionality | 3h | P1 |

### Epic 6: Testing & QA (Week 4-5)
| Story | Estimate | Priority |
|-------|----------|----------|
| API integration tests | 6h | P0 |
| Mobile E2E tests (Detox) | 8h | P1 |
| Dashboard E2E tests (Playwright) | 4h | P1 |
| Security audit | 4h | P0 |
| Load testing | 3h | P1 |
| Accessibility audit | 2h | P2 |

### Epic 7: Launch Prep (Week 5)
| Story | Estimate | Priority |
|-------|----------|----------|
| App Store submission | 4h | P0 |
| Play Store submission | 4h | P0 |
| Production deployment | 4h | P0 |
| Documentation | 4h | P1 |
| Authority training materials | 4h | P1 |

### Timeline Summary

```
Week 1: Infrastructure + Auth
Week 2: Mobile core + API foundations  
Week 3: Mobile completion + Dashboard start
Week 4: Dashboard completion + Integration
Week 5: Testing + Launch prep
Week 6: Buffer + Pilot launch
```

**Total Estimate:** ~160 hours (1 developer) or ~80 hours (2 developers parallel)

---

## J. Database Schema (Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["postgresqlExtensions"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [uuidOssp(map: "uuid-ossp"), postgis]
}

enum UserRole {
  citizen
  moderator
  authority
  admin
}

enum ReportStatus {
  pending
  under_review
  approved
  rejected
  dispatched
  resolved
  closed
}

enum LocationSource {
  gps
  manual
  ip_geolocation
}

enum AssetType {
  photo_original
  photo_compressed
  photo_thumbnail
}

model User {
  id            String    @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  email         String    @unique @db.VarChar(255)
  passwordHash  String    @map("password_hash") @db.VarChar(255)
  phoneHash     String?   @map("phone_hash") @db.VarChar(64)
  role          UserRole  @default(citizen)
  isVerified    Boolean   @default(false) @map("is_verified")
  isActive      Boolean   @default(true) @map("is_active")
  locale        String    @default("mk") @db.VarChar(5)
  createdAt     DateTime  @default(now()) @map("created_at") @db.Timestamptz
  updatedAt     DateTime  @updatedAt @map("updated_at") @db.Timestamptz
  verifiedAt    DateTime? @map("verified_at") @db.Timestamptz
  lastLoginAt   DateTime? @map("last_login_at") @db.Timestamptz

  reports         Report[]        @relation("ReportUser")
  moderatedReports Report[]       @relation("ReportModerator")
  handledReports   Report[]       @relation("ReportAuthority")
  statusChanges    StatusHistory[]
  auditLogs        AuditLog[]

  @@map("users")
}

model Report {
  id              String        @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  shortId         String        @unique @map("short_id") @db.VarChar(10)
  userId          String?       @map("user_id") @db.Uuid
  status          ReportStatus  @default(pending)
  
  // Location - stored as JSON, use raw query for PostGIS operations
  latitude        Float?
  longitude       Float?
  locationSource  LocationSource @map("location_source")
  addressText     String?       @map("address_text") @db.VarChar(500)
  
  // Timestamps
  deviceTimestamp DateTime      @map("device_timestamp") @db.Timestamptz
  serverTimestamp DateTime      @default(now()) @map("server_timestamp") @db.Timestamptz
  
  // Content
  notes           String?       @db.Text
  violationType   String?       @map("violation_type") @db.VarChar(100)
  
  // Metadata
  deviceInfo      Json?         @map("device_info")
  ipAddress       String?       @map("ip_address") @db.VarChar(45)
  
  // Moderation
  moderatorId     String?       @map("moderator_id") @db.Uuid
  moderatorNotes  String?       @map("moderator_notes") @db.Text
  reviewedAt      DateTime?     @map("reviewed_at") @db.Timestamptz
  
  // Authority
  authorityId     String?       @map("authority_id") @db.Uuid
  resolutionNotes String?       @map("resolution_notes") @db.Text
  resolvedAt      DateTime?     @map("resolved_at") @db.Timestamptz
  
  createdAt       DateTime      @default(now()) @map("created_at") @db.Timestamptz
  updatedAt       DateTime      @updatedAt @map("updated_at") @db.Timestamptz

  user            User?         @relation("ReportUser", fields: [userId], references: [id], onDelete: SetNull)
  moderator       User?         @relation("ReportModerator", fields: [moderatorId], references: [id])
  authority       User?         @relation("ReportAuthority", fields: [authorityId], references: [id])
  assets          Asset[]
  statusHistory   StatusHistory[]

  @@index([status])
  @@index([userId])
  @@index([createdAt(sort: Desc)])
  @@map("reports")
}

model Asset {
  id            String    @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  reportId      String    @map("report_id") @db.Uuid
  type          AssetType
  
  // Storage
  storageKey    String    @map("storage_key") @db.VarChar(500)
  storageBucket String    @map("storage_bucket") @db.VarChar(100)
  cdnUrl        String?   @map("cdn_url") @db.VarChar(500)
  
  // Integrity
  hashSha256    String    @map("hash_sha256") @db.VarChar(64)
  hashMd5       String?   @map("hash_md5") @db.VarChar(32)
  sizeBytes     BigInt    @map("size_bytes")
  
  // Image metadata
  mimeType      String    @map("mime_type") @db.VarChar(50)
  width         Int?
  height        Int?
  exifData      Json?     @map("exif_data")
  
  createdAt     DateTime  @default(now()) @map("created_at") @db.Timestamptz

  report        Report    @relation(fields: [reportId], references: [id], onDelete: Cascade)

  @@index([reportId])
  @@map("assets")
}

model StatusHistory {
  id          String        @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  reportId    String        @map("report_id") @db.Uuid
  oldStatus   ReportStatus? @map("old_status")
  newStatus   ReportStatus  @map("new_status")
  changedById String?       @map("changed_by") @db.Uuid
  notes       String?       @db.Text
  createdAt   DateTime      @default(now()) @map("created_at") @db.Timestamptz

  report      Report        @relation(fields: [reportId], references: [id], onDelete: Cascade)
  changedBy   User?         @relation(fields: [changedById], references: [id])

  @@index([reportId])
  @@map("status_history")
}

model AuditLog {
  id          String    @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  entityType  String    @map("entity_type") @db.VarChar(50)
  entityId    String    @map("entity_id") @db.Uuid
  action      String    @db.VarChar(50)
  actorId     String?   @map("actor_id") @db.Uuid
  actorRole   UserRole? @map("actor_role")
  changes     Json?
  ipAddress   String?   @map("ip_address") @db.VarChar(45)
  userAgent   String?   @map("user_agent") @db.Text
  createdAt   DateTime  @default(now()) @map("created_at") @db.Timestamptz

  actor       User?     @relation(fields: [actorId], references: [id])

  @@index([entityType, entityId])
  @@index([actorId])
  @@index([createdAt(sort: Desc)])
  @@map("audit_logs")
}
```

---

## K. API Skeleton (Fastify + TypeScript)

```typescript
// api/src/index.ts
import Fastify from 'fastify';
import cors from '@fastify/cors';
import jwt from '@fastify/jwt';
import rateLimit from '@fastify/rate-limit';
import { authRoutes } from './routes/auth';
import { reportRoutes } from './routes/reports';
import { uploadRoutes } from './routes/uploads';
import { adminRoutes } from './routes/admin';
import { errorHandler } from './plugins/errorHandler';
import { auditLogger } from './plugins/auditLogger';

const app = Fastify({ logger: true });

// Plugins
await app.register(cors, { origin: process.env.CORS_ORIGINS?.split(',') });
await app.register(jwt, { secret: process.env.JWT_SECRET! });
await app.register(rateLimit, { max: 100, timeWindow: '1 minute' });
await app.register(errorHandler);
await app.register(auditLogger);

// Routes
await app.register(authRoutes, { prefix: '/v1/auth' });
await app.register(reportRoutes, { prefix: '/v1/reports' });
await app.register(uploadRoutes, { prefix: '/v1/uploads' });
await app.register(adminRoutes, { prefix: '/v1/admin' });

// Health check
app.get('/health', async () => ({ status: 'ok', timestamp: new Date().toISOString() }));

await app.listen({ port: parseInt(process.env.PORT || '3001'), host: '0.0.0.0' });
```

```typescript
// api/src/routes/reports.ts
import { FastifyPluginAsync } from 'fastify';
import { z } from 'zod';
import { prisma } from '../lib/prisma';
import { authenticate, authorize } from '../plugins/auth';
import { generateShortId } from '../lib/utils';

const createReportSchema = z.object({
  assetIds: z.array(z.string().uuid()).min(1).max(5),
  location: z.object({
    lat: z.number().min(-90).max(90),
    lng: z.number().min(-180).max(180),
    source: z.enum(['gps', 'manual', 'ip_geolocation']),
    accuracy: z.number().optional(),
  }).optional(),
  address: z.string().max(500).optional(),
  deviceTimestamp: z.string().datetime(),
  notes: z.string().max(2000).optional(),
  violationType: z.string().max(100).optional(),
});

const updateStatusSchema = z.object({
  status: z.enum(['under_review', 'approved', 'rejected', 'dispatched', 'resolved', 'closed']),
  notes: z.string().max(2000).optional(),
});

export const reportRoutes: FastifyPluginAsync = async (app) => {
  // Create report
  app.post('/', {
    preHandler: [authenticate],
    schema: { body: createReportSchema },
  }, async (request, reply) => {
    const data = createReportSchema.parse(request.body);
    const userId = request.user.id;

    // Verify assets belong to user and are unattached
    const assets = await prisma.asset.findMany({
      where: { id: { in: data.assetIds }, reportId: null },
    });
    if (assets.length !== data.assetIds.length) {
      return reply.code(400).send({ error: { code: 'INVALID_ASSETS', message: 'Invalid or already used assets' } });
    }

    const report = await prisma.$transaction(async (tx) => {
      const report = await tx.report.create({
        data: {
          shortId: generateShortId(),
          userId,
          latitude: data.location?.lat,
          longitude: data.location?.lng,
          locationSource: data.location?.source || 'manual',
          addressText: data.address,
          deviceTimestamp: new Date(data.deviceTimestamp),
          notes: data.notes,
          violationType: data.violationType,
          ipAddress: request.ip,
          deviceInfo: request.headers['user-agent'] ? { userAgent: request.headers['user-agent'] } : undefined,
        },
      });

      // Attach assets
      await tx.asset.updateMany({
        where: { id: { in: data.assetIds } },
        data: { reportId: report.id },
      });

      // Initial status history
      await tx.statusHistory.create({
        data: {
          reportId: report.id,
          newStatus: 'pending',
          changedById: userId,
        },
      });

      return report;
    });

    return reply.code(201).send({
      id: report.id,
      shortId: report.shortId,
      status: report.status,
      createdAt: report.createdAt,
    });
  });

  // List reports
  app.get('/', { preHandler: [authenticate] }, async (request, reply) => {
    const { status, limit = 20, offset = 0 } = request.query as any;
    const userId = request.user.id;
    const role = request.user.role;

    const where = role === 'citizen' 
      ? { userId } 
      : status ? { status } : {};

    const [reports, total] = await Promise.all([
      prisma.report.findMany({
        where,
        include: { assets: { where: { type: 'photo_thumbnail' }, take: 1 } },
        orderBy: { createdAt: 'desc' },
        take: Math.min(limit, 100),
        skip: offset,
      }),
      prisma.report.count({ where }),
    ]);

    return {
      data: reports.map(r => ({
        id: r.id,
        shortId: r.shortId,
        status: r.status,
        thumbnailUrl: r.assets[0]?.cdnUrl,
        location: r.latitude && r.longitude ? { lat: r.latitude, lng: r.longitude } : null,
        address: r.addressText,
        createdAt: r.createdAt,
      })),
      pagination: { total, limit, offset },
    };
  });

  // Get single report
  app.get('/:id', { preHandler: [authenticate] }, async (request, reply) => {
    const { id } = request.params as { id: string };
    const userId = request.user.id;
    const role = request.user.role;

    const report = await prisma.report.findUnique({
      where: { id },
      include: {
        assets: true,
        statusHistory: { orderBy: { createdAt: 'asc' } },
      },
    });

    if (!report) {
      return reply.code(404).send({ error: { code: 'NOT_FOUND', message: 'Report not found' } });
    }

    // Citizens can only see their own reports
    if (role === 'citizen' && report.userId !== userId) {
      return reply.code(403).send({ error: { code: 'FORBIDDEN', message: 'Access denied' } });
    }

    return {
      id: report.id,
      shortId: report.shortId,
      status: report.status,
      location: report.latitude && report.longitude
        ? { lat: report.latitude, lng: report.longitude, source: report.locationSource }
        : null,
      address: report.addressText,
      notes: report.notes,
      violationType: report.violationType,
      assets: report.assets.map(a => ({
        id: a.id,
        type: a.type,
        url: a.cdnUrl,
        hash: a.hashSha256,
      })),
      deviceTimestamp: report.deviceTimestamp,
      serverTimestamp: report.serverTimestamp,
      statusHistory: report.statusHistory.map(h => ({
        status: h.newStatus,
        notes: h.notes,
        changedAt: h.createdAt,
      })),
    };
  });

  // Update status (moderator/authority only)
  app.patch('/:id/status', {
    preHandler: [authenticate, authorize(['moderator', 'authority', 'admin'])],
  }, async (request, reply) => {
    const { id } = request.params as { id: string };
    const data = updateStatusSchema.parse(request.body);
    const userId = request.user.id;

    const report = await prisma.report.findUnique({ where: { id } });
    if (!report) {
      return reply.code(404).send({ error: { code: 'NOT_FOUND', message: 'Report not found' } });
    }

    const updated = await prisma.$transaction(async (tx) => {
      const updated = await tx.report.update({
        where: { id },
        data: {
          status: data.status,
          ...(data.status === 'approved' || data.status === 'rejected' ? {
            moderatorId: userId,
            moderatorNotes: data.notes,
            reviewedAt: new Date(),
          } : {}),
          ...(data.status === 'resolved' ? {
            authorityId: userId,
            resolutionNotes: data.notes,
            resolvedAt: new Date(),
          } : {}),
        },
      });

      await tx.statusHistory.create({
        data: {
          reportId: id,
          oldStatus: report.status,
          newStatus: data.status,
          changedById: userId,
          notes: data.notes,
        },
      });

      return updated;
    });

    return { id: updated.id, status: updated.status, updatedAt: updated.updatedAt };
  });
};
```

```typescript
// api/src/routes/uploads.ts
import { FastifyPluginAsync } from 'fastify';
import { z } from 'zod';
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { prisma } from '../lib/prisma';
import { authenticate } from '../plugins/auth';
import { processImage } from '../lib/imageProcessor';

const s3 = new S3Client({
  region: 'auto',
  endpoint: process.env.R2_ENDPOINT,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
});

const requestUploadSchema = z.object({
  filename: z.string().max(255),
  contentType: z.enum(['image/jpeg', 'image/png', 'image/heic', 'image/webp']),
  size: z.number().max(20 * 1024 * 1024), // 20MB max
});

export const uploadRoutes: FastifyPluginAsync = async (app) => {
  // Request pre-signed URL
  app.post('/request', { preHandler: [authenticate] }, async (request, reply) => {
    const data = requestUploadSchema.parse(request.body);
    const userId = request.user.id;
    const uploadId = crypto.randomUUID();
    const key = `uploads/${userId}/${uploadId}/${data.filename}`;

    const command = new PutObjectCommand({
      Bucket: process.env.R2_BUCKET,
      Key: key,
      ContentType: data.contentType,
      ContentLength: data.size,
    });

    const uploadUrl = await getSignedUrl(s3, command, { expiresIn: 300 }); // 5 min

    // Store pending upload
    await prisma.$executeRaw`
      INSERT INTO pending_uploads (id, user_id, storage_key, expires_at)
      VALUES (${uploadId}, ${userId}, ${key}, NOW() + INTERVAL '5 minutes')
    `;

    return {
      uploadId,
      uploadUrl,
      expiresAt: new Date(Date.now() + 5 * 60 * 1000).toISOString(),
    };
  });

  // Confirm upload
  app.post('/:uploadId/confirm', { preHandler: [authenticate] }, async (request, reply) => {
    const { uploadId } = request.params as { uploadId: string };
    const { sha256 } = request.body as { sha256: string };
    const userId = request.user.id;

    // Verify pending upload
    const pending = await prisma.$queryRaw<any[]>`
      SELECT * FROM pending_uploads 
      WHERE id = ${uploadId} AND user_id = ${userId} AND expires_at > NOW()
    `;

    if (!pending.length) {
      return reply.code(400).send({ error: { code: 'INVALID_UPLOAD', message: 'Upload not found or expired' } });
    }

    const storageKey = pending[0].storage_key;

    // Process image (create thumbnail, extract metadata)
    const processed = await processImage(storageKey, sha256);

    // Create asset record
    const asset = await prisma.asset.create({
      data: {
        type: 'photo_original',
        storageKey,
        storageBucket: process.env.R2_BUCKET!,
        cdnUrl: `${process.env.CDN_URL}/${storageKey}`,
        hashSha256: sha256,
        sizeBytes: processed.size,
        mimeType: processed.mimeType,
        width: processed.width,
        height: processed.height,
        exifData: processed.exif,
      },
    });

    // Clean up pending
    await prisma.$executeRaw`DELETE FROM pending_uploads WHERE id = ${uploadId}`;

    return {
      assetId: asset.id,
      status: 'processed',
      urls: {
        original: asset.cdnUrl,
        thumbnail: processed.thumbnailUrl,
      },
    };
  });
};
```

---

## L. Pilot Launch Checklist

### Pre-Launch (2-4 weeks before)

#### Data Governance
- [ ] Draft Data Processing Agreement (DPA) with city/police
- [ ] Define data retention policy (recommended: 12 months active, then archive/delete)
- [ ] Establish data access roles (who can see what)
- [ ] Document lawful basis for processing (legitimate interest: public safety)
- [ ] Create privacy policy (Macedonian + English)
- [ ] Set up data deletion request process
- [ ] Configure audit log retention (minimum 2 years for legal compliance)

#### Legal
- [ ] Terms of Service reviewed by legal counsel
- [ ] Liability disclaimers for false reports
- [ ] Agreement with city on evidence handling procedures
- [ ] Clarify: who owns the data? (City or platform)
- [ ] Define SLA for report review times

#### Roles & Responsibilities
| Role | Person/Team | Responsibility |
|------|-------------|----------------|
| System Admin | [TBD] | Technical operations, user management |
| Lead Moderator | [City staff] | Review queue management, training |
| Moderators (2-3) | [City staff] | Daily report review |
| Authority Lead | [Police liaison] | Dispatch coordination, feedback |
| Data Protection Officer | [TBD] | GDPR compliance, breach response |

#### Moderation Process
```
1. Report received → Auto-queue (pending)
2. Moderator reviews within 24 hours (SLA)
   - Check: Is photo clear? Is location valid? Is it a real violation?
   - Approve → Moves to Authority queue
   - Reject → Notify user (if logged in) with reason
   - Flag duplicate → Link to original, close
3. Authority reviews approved reports
   - Dispatch (if actionable) → Update status
   - Resolve (action taken) → Add resolution notes
   - Unable to act → Document reason, close
4. Weekly review meeting: metrics, patterns, feedback
```

#### Training
- [ ] Create moderator training guide (20-page PDF)
- [ ] Record 15-min video walkthrough of dashboard
- [ ] Define escalation paths (unclear cases, appeals)
- [ ] Test run with 50 sample reports (fake data)

### Technical Launch Readiness

#### Infrastructure
- [ ] Production environment deployed
- [ ] SSL certificates configured
- [ ] Database backups verified (test restore)
- [ ] Monitoring alerts configured (downtime, error rate)
- [ ] Rate limits tested
- [ ] Load test completed (target: 100 concurrent users)

#### Security
- [ ] Penetration test completed (or deferred to v1.1)
- [ ] Secrets rotated from dev
- [ ] Admin accounts created with strong passwords
- [ ] 2FA enabled for all staff accounts
- [ ] IP allowlist for admin dashboard (optional)

#### Mobile Apps
- [ ] iOS app submitted to App Store
- [ ] Android app submitted to Play Store
- [ ] Both apps approved and ready to publish
- [ ] App store descriptions in Macedonian + English
- [ ] Screenshots prepared

### Launch Day

#### Communications
- [ ] Press release prepared
- [ ] Social media posts scheduled
- [ ] City website updated with app links
- [ ] Support email configured (support@parkpatrol.mk)
- [ ] FAQ page published

#### Monitoring
- [ ] War room scheduled (first 48 hours)
- [ ] On-call rotation defined
- [ ] Rollback procedure documented
- [ ] Emergency contact list distributed

### Post-Launch (Week 1-2)

- [ ] Daily metrics review (reports/day, review time, resolution rate)
- [ ] User feedback collection
- [ ] Bug triage process active
- [ ] First moderation team sync (day 3)
- [ ] Adjust rate limits based on real usage
- [ ] Document lessons learned

### Success Metrics (Pilot)

| Metric | Target (Month 1) |
|--------|------------------|
| Reports submitted | 500+ |
| Reports reviewed within 24h | 90%+ |
| Reports actioned by authority | 30%+ |
| App crashes | <1% of sessions |
| Uptime | 99.5%+ |
| False/spam reports | <10% |

---

## Assumptions

1. **Legal Authority**: City/police have legal basis to act on citizen reports
2. **Staff Availability**: 2-3 moderators available for daily review
3. **Network**: Most users have mobile data/WiFi; offline support is backup
4. **Language**: Primary UI in Macedonian; English secondary
5. **Budget**: ~€500-1000/month for infrastructure during pilot
6. **Timeline**: MVP launchable in 5-6 weeks with 1-2 developers
7. **Scope**: Skopje only initially; other municipalities later
8. **Integration**: No integration with existing city systems in MVP
9. **Identity**: Anonymous reporting allowed; verified accounts optional but encouraged

---

*Document Version: 1.0*  
*Last Updated: 2026-07-19*  
*Author: Park Patrol Technical Team*
