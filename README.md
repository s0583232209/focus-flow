<div align="center">

# 🎯 FocusFlow

### Real-time attention measurement for video and reading, running entirely in your browser

**Watch a video or read a text, turn on the camera, and get a live attention score from 0 to 1. The video never leaves your device.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-Web-005CED?logo=onnx&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face_Landmarker-0097A7?logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Run-4285F4?logo=googlecloud&logoColor=white)

[Features](#-features) ·
[Quick start](#-quick-start) ·
[How it works](#-how-the-attention-model-works) ·
[Architecture](#-architecture) ·
[API](#-api-reference) ·
[Security](#-security) ·
[Cloud](#%EF%B8%8F-cloud-deployment) ·
[Contributing](#-contributing)

</div>

---

## 📖 About

**FocusFlow** is a full-stack web app that measures how focused you are while you watch a YouTube video or read a text. A face-landmark model and an attention model both run **inside the browser** (WebAssembly). Every 2 seconds the app computes a score, shows it next to the content, and saves **only the number and your position in the content** to the server. Afterwards you can review every session in your history, with a chart that shows exactly where your attention dropped.

The interface is fully in **Hebrew, right-to-left**, and the whole system starts with a single `docker compose up`.

> 🔒 **Privacy by design:** camera frames and the 478 face points are processed on your device and thrown away. The server only ever sees `{ position, score }`.

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 👤 | **Accounts** | Register, log in, log out, with strong password rules and failed-login lockout |
| 📚 | **Personal library** | Add YouTube videos (`watch`, `youtu.be`, `shorts`, `embed` links) or paste long texts |
| 🎥 | **Live attention score** | The camera feeds an on-device model; a new score every 2 seconds |
| 🙈 | **No-face detection** | Leave the frame and the app tells you right away. It never scores a partial window |
| 🔔 | **Low-focus alert** | Below 0.4 a banner offers to **rewind 15 seconds** or take a short break |
| 📈 | **Session history** | Every session with duration, number of readings, average score and a level label |
| 📊 | **Session detail chart** | SVG line chart of score vs. position, with a dashed "low attention" threshold |
| 🎛️ | **Camera picker** | Switch cameras (including OBS Virtual Camera) without reloading |
| ⚙️ | **Profile** | Change display name, change password (signs out every device), delete account and all data |
| 🛡️ | **User isolation** | Every query is scoped to the logged-in user; another user's data is a plain 404 |
| ☁️ | **Cloud-ready** | Stateless backend, same images run locally and on Google Cloud Run behind HTTPS |

### Score levels

| Score | Label | Meaning |
|:---:|:---:|---|
| `≥ 0.70` | 🟢 **קשוב** | Attentive |
| `0.40 – 0.69` | 🟡 **קשב חלקי** | Partly attentive |
| `< 0.40` | 🔴 **קשב נמוך** | Low attention (triggers the alert) |

---

## 🚀 Quick start

### Option A: run the published images (no code needed)

This is how the project is graded: two files and one command.

```bash
# in a folder that contains docker-compose.yml and .env
docker compose up
```

Then open **http://localhost:3000**. Images are pulled from Docker Hub (`<DOCKER_USER>/focusflow-backend:v1` and `focusflow-frontend:v1`, built for `linux/amd64`).

### Option B: build from source

**Requirements:** Docker Desktop (with Compose v2) and Git.

```bash
git clone https://github.com/s0583232209/focus-flow.git
cd focus-flow
cp .env.example .env          # then set JWT_SECRET to a random string of 32+ characters
docker compose -f docker-compose.dev.yml up --build
```

| Service | URL |
|---|---|
| 🌐 Web app | http://localhost:3000 |
| ⚡ API | http://localhost:8000 |
| 📘 Interactive API docs (Swagger) | http://localhost:8000/docs |
| ❤️ Health check | http://localhost:8000/health |

> 💡 Generate a secret with `python -c "import secrets; print(secrets.token_urlsafe(48))"`.
> If port 27017 is already taken on your machine, set `MONGO_HOST_PORT` in `.env` to another port.

### Option C: frontend hot reload

```bash
docker compose -f docker-compose.dev.yml up -d mongodb backend
cd frontend
npm ci
npm run dev                   # http://localhost:5173
```

### 🎬 Try it in 60 seconds

1. Open http://localhost:3000 → **"אין לכם חשבון? הרשמה"** and create an account.
2. In **"הספרייה שלי"** add a YouTube link.
3. Click **"פתיחה וצפייה"** → **"התחלת סשן"** → **"הפעלת מצלמה למדידת קשב"**.
4. After about 10 seconds the first score appears. Look away and watch it drop.
5. Click **"סיום סשן"** → **"לצפייה בהיסטוריה"** to see the chart.

> 🧪 **Testing without a real person?** Use **OBS Virtual Camera** with a looping video of a face, then choose it in **"בחירת מצלמה"**.

---

## 🧠 How the attention model works

```mermaid
flowchart LR
    CAM["📷 Camera<br/>getUserMedia"] --> VID["&lt;video&gt;"]
    VID -->|"10 fps"| MP["MediaPipe<br/>Face Landmarker<br/>(WASM)"]
    MP -->|"478 points × (x,y,z)<br/>= 1,434 floats"| BUF["Ring buffer<br/>100 frames<br/>= 10 seconds"]
    MP -.->|"no face for 1 s"| RESET["⚠️ 'No face detected'<br/>buffer reset"]
    BUF -->|"every 2 s<br/>[1, 100, 478, 3]"| ONNX["ONNX attention model<br/>onnxruntime-web (WASM)"]
    ONNX -->|"score 0..1"| UI["🎯 Score badge<br/>+ low-focus alert"]
    UI -->|"{ position, score }"| API[("FastAPI → MongoDB")]

    style CAM fill:#e0f2fe,stroke:#0284c7
    style ONNX fill:#ede9fe,stroke:#7c3aed
    style API fill:#dcfce7,stroke:#16a34a
    style RESET fill:#fef3c7,stroke:#d97706
```

| Step | What happens |
|---|---|
| **Sampling** | A 100 ms timer reads the current video frame, at the 10 fps rate the model was trained on |
| **Landmarks** | MediaPipe returns 478 raw face points. They are passed **as-is**: the model normalizes by itself |
| **Window** | A ring buffer holds the latest 100 frames (10 seconds), copied oldest-first before inference |
| **Inference** | Every 20 ticks (2 s) the ONNX model runs on tensor `[1, 100, 478, 3]`; a busy flag prevents overlapping runs |
| **No face** | 10 missing frames in a row → status `no_face`, buffer cleared, model **not** run. A score is never built from a window with gaps |
| **Output** | The score is clamped to `0..1`, shown in the UI and sent with the current position (seconds for video, scroll % for text) |

**Design choices worth knowing:**

- **Everything is local.** WASM binaries and model files (`face_landmarker.task`, `v1.onnx`, `v4_2.onnx`) ship inside the image. Nothing is downloaded from a CDN at runtime.
- **`numThreads = 1`.** Multi-threaded WASM needs COOP/COEP headers, which would break the YouTube iframe.
- **GPU first, CPU fallback.** MediaPipe tries the GPU delegate and falls back to CPU automatically.

More detail: [`frontend/src/attention/README.md`](frontend/src/attention/README.md).

---

## 🏗️ Architecture

### Local (Docker Compose)

```mermaid
flowchart LR
    B["🧑‍💻 Browser<br/>React SPA + on-device models"]
    subgraph compose["docker compose"]
        FE["frontend<br/>nginx :3000<br/>static SPA + CSP"]
        BE["backend<br/>FastAPI :8000<br/>uvicorn"]
        DB[("mongodb<br/>mongo:7<br/>named volume")]
    end
    B -->|"HTML / JS / WASM / models"| FE
    B -->|"REST + JWT<br/>/api/*"| BE
    BE -->|"PyMongo async"| DB
```

### Cloud (Google Cloud)

```mermaid
flowchart LR
    U["🌍 User<br/>https://domain"] --> LB["Global HTTPS<br/>Load Balancer<br/>managed TLS cert"]
    LB -->|"/api/* , /health"| BE["Cloud Run<br/>ff-backend"]
    LB -->|"everything else"| FE["Cloud Run<br/>ff-frontend"]
    BE --> ATLAS[("MongoDB Atlas")]
    SM["🔐 Secret Manager<br/>mongo-url · jwt-secret"] -.->|"secretAccessor only"| BE
```

The **same images** run in both places. In the cloud the frontend gets an **empty** `API_URL`, so it calls the API on the same origin through the load balancer. The backend keeps **no state in memory**: tokens, revocations and rate limits all live in MongoDB, so any number of instances can serve requests.

### Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite 6, React Router 6, plain JavaScript, hand-written CSS (RTL) |
| **On-device ML** | `@mediapipe/tasks-vision` (Face Landmarker), `onnxruntime-web` (WASM backend) |
| **Backend** | Python 3.12, FastAPI, Pydantic v2, pydantic-settings, uvicorn |
| **Database** | MongoDB 7 via PyMongo `AsyncMongoClient` (Atlas in the cloud) |
| **Auth** | `bcrypt` (cost 12), PyJWT (HS256) |
| **Serving** | nginx (SPA fallback, cache rules, security headers, `application/wasm`) |
| **Infra** | Docker, Docker Compose, Docker Hub, Google Cloud Run, Global HTTPS LB, Secret Manager |
| **Testing** | pytest, pytest-asyncio, httpx (70+ backend tests) |

---

## 📁 Project structure

```text
focus-flow/
├── backend/
│   ├── app/
│   │   ├── main.py               # FastAPI app, CORS, error handlers, /health
│   │   ├── config.py             # all settings from env vars (fails fast on weak JWT_SECRET)
│   │   ├── db.py                 # AsyncMongoClient lifecycle + indexes (unique, TTL)
│   │   ├── security.py           # bcrypt, password rules, JWT create/decode
│   │   ├── deps.py               # get_current_user: signature, expiry, revocation, token version
│   │   ├── errors.py             # every error → {"message": "..."}
│   │   ├── content_validation.py # strict YouTube URL parser, text limits
│   │   ├── routers/              # auth · users · content · sessions
│   │   └── schemas/              # Pydantic request/response models
│   ├── tests/                    # pytest suite (isolated focusflow_test DB)
│   └── Dockerfile                # python:3.12-slim, non-root user
├── frontend/
│   ├── src/
│   │   ├── api/client.js         # single fetch wrapper: Bearer token, 401 → /login
│   │   ├── attention/            # faceTracker · attentionModel · useAttention hook
│   │   ├── auth/                 # AuthContext, ProtectedRoute, password rules
│   │   ├── components/           # CameraPanel, ScoreBadge, ScoreChart, YouTubePlayer, TextReader…
│   │   └── pages/                # Register, Login, Library, Watch, History, SessionDetail, Profile
│   ├── public/models/            # face_landmarker.task, v1.onnx, v4_2.onnx
│   ├── nginx.conf                # SPA routing, caching, wasm MIME type
│   ├── security-headers.conf     # CSP, nosniff, Referrer-Policy, Permissions-Policy
│   ├── docker-entrypoint.sh      # writes config.js from API_URL at container start
│   └── Dockerfile                # node:20-alpine build → nginx:alpine
├── scripts/
│   ├── build-and-push.sh         # multi-arch-safe build (linux/amd64) + push to Docker Hub
│   ├── make-submission.sh        # builds the graded zip with a one-time JWT secret
│   ├── test-clean-run.sh         # runs the submission from an empty folder
│   └── gcp/                      # setup-secrets · deploy · setup-lb · teardown-lb
├── docs/                         # REQUIREMENTS, ACCEPTANCE, PROJECT_INFO draft, assignment briefs
├── docker-compose.dev.yml        # local development (builds from source)
├── docker-compose.yml            # submission (pulls :v1 images, no ports on Mongo)
├── .env.example                  # every variable, placeholders only
├── GIT_WORKFLOW.md               # branch / commit / PR rules
└── TASKS.md                      # numbered team tasks T00–T41
```

---

## 🔌 API reference

All routes except `/health` start with `/api`. Authenticated routes need `Authorization: Bearer <token>`.
Every error has the same shape: `{"message": "..."}`. IDs are strings named `id`; dates are UTC ISO 8601 ending in `Z`.

<details open>
<summary><b>Auth & users</b></summary>

| Method | Route | Auth | Description | Success |
|---|---|:---:|---|:---:|
| `GET` | `/health` | – | 200 only if MongoDB answers a ping, else 503 | `200` |
| `POST` | `/api/auth/register` | – | Create an account | `201` |
| `POST` | `/api/auth/login` | – | Returns `access_token`, `token_type`, `expires_in` | `200` |
| `POST` | `/api/auth/logout` | ✅ | Revokes the current token immediately | `204` |
| `GET` | `/api/users/me` | ✅ | Current user profile | `200` |
| `PATCH` | `/api/users/me` | ✅ | Change display name | `200` |
| `POST` | `/api/users/me/password` | ✅ | Change password, invalidates all tokens | `204` |
| `DELETE` | `/api/users/me` | ✅ | Delete account, content, sessions and login attempts | `204` |

</details>

<details open>
<summary><b>Content & sessions</b></summary>

| Method | Route | Auth | Description | Success |
|---|---|:---:|---|:---:|
| `GET` | `/api/content` | ✅ | Your library, newest first (text previews trimmed to 200 chars) | `200` |
| `POST` | `/api/content` | ✅ | Add `youtube` or `text` item | `201` |
| `GET` | `/api/content/{id}` | ✅ | One item, full text | `200` |
| `DELETE` | `/api/content/{id}` | ✅ | Delete item and its sessions | `204` |
| `POST` | `/api/sessions` | ✅ | Start a session on a content item | `201` |
| `POST` | `/api/sessions/{id}/readings` | ✅ | Add `{position, score}`; 409 if the session ended | `201` |
| `POST` | `/api/sessions/{id}/end` | ✅ | End session (idempotent), returns summary | `200` |
| `GET` | `/api/sessions` | ✅ | Session summaries (count + average, computed by aggregation) | `200` |
| `GET` | `/api/sessions/{id}` | ✅ | Summary + all readings | `200` |

</details>

<details>
<summary><b>Status codes</b></summary>

| Code | When |
|:---:|---|
| `400` | Wrong current password |
| `401` | Missing, invalid, expired or revoked token |
| `404` | Not found, invalid ID, **or belongs to another user** (deliberately identical) |
| `409` | Email already registered, or reading sent to an ended session |
| `422` | Validation error (weak password, bad YouTube link, score outside 0..1…) |
| `429` | 5 failed logins for the same email within 15 minutes |
| `503` | Database unreachable (`/health`) |

</details>

<details>
<summary><b>Example: a full session with curl</b></summary>

```bash
API=http://localhost:8000

curl -s -X POST $API/api/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"alice@test.com","password":"Passw0rd123","display_name":"Alice"}'

TOKEN=$(curl -s -X POST $API/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"alice@test.com","password":"Passw0rd123"}' | python -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

CID=$(curl -s -X POST $API/api/content -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"title":"Demo","type":"youtube","source":"https://youtu.be/dQw4w9WgXcQ"}' | python -c "import sys,json;print(json.load(sys.stdin)['id'])")

SID=$(curl -s -X POST $API/api/sessions -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"content_id\":\"$CID\"}" | python -c "import sys,json;print(json.load(sys.stdin)['id'])")

for s in 0.2 0.6 1.0; do
  curl -s -X POST $API/api/sessions/$SID/readings -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' -d "{\"position\":5,\"score\":$s}" > /dev/null
done

curl -s -X POST $API/api/sessions/$SID/end -H "Authorization: Bearer $TOKEN"
# → {"reading_count": 3, "average_score": 0.6, ...}
```

</details>

---

## 🔐 Security

| Area | Implementation |
|---|---|
| **Password storage** | `bcrypt` with `gensalt(rounds=12)`, random salt per password. Only the hash is stored; it is never returned or logged |
| **Password rules** | 8–72 bytes, at least one letter and one digit, must not contain the email name. Checked in the client **and** the server |
| **Tokens** | JWT HS256 (PyJWT), 60-minute expiry, claims `sub`, `ver`, `jti`, `iat`, `exp` |
| **Real logout** | The token's `jti` goes into `revoked_tokens` with a TTL index until it expires |
| **Sign out everywhere** | Changing the password bumps `token_version`, so every older token fails |
| **Brute-force protection** | 5 failed attempts per email in 15 minutes → `429`, stored in MongoDB with a 900 s TTL (works across instances) |
| **No user enumeration** | Same message for unknown email and wrong password |
| **Data isolation** | Every query filters by `owner_id` taken from the JWT, never from the body. Another user's resource → `404` |
| **Input validation** | Pydantic v2 on every body; `EmailStr`; YouTube host allow-list + `^[A-Za-z0-9_-]{11}$` ID (blocks `javascript:` and `youtube.com.evil.com`); `ObjectId` parsing |
| **XSS** | React escaping only, no `dangerouslySetInnerHTML`; strict Content-Security-Policy and `X-Content-Type-Options: nosniff` from nginx |
| **Secrets** | Env vars via `pydantic-settings`; the server refuses to start with a `JWT_SECRET` under 32 chars. Cloud secrets in Secret Manager with least-privilege access |
| **Containers** | Backend runs as a non-root user; `.env` and tests are excluded from images |
| **Camera data** | Camera turns on only after explicit consent; video and landmarks stay in the browser |

---

## 🧪 Testing

The backend suite runs against a real MongoDB, using a separate `focusflow_test` database that is dropped afterwards.

```bash
cd backend
python -m venv .venv
source .venv/Scripts/activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

docker compose -f ../docker-compose.dev.yml up -d mongodb
MONGO_URL=mongodb://localhost:27017 MONGO_DB=focusflow \
JWT_SECRET=test-secret-that-is-at-least-32-characters \
CORS_ORIGINS=http://localhost:3000 \
pytest -q
```

| Test file | Covers |
|---|---|
| `test_health.py` | `/health`, unknown routes, error shape |
| `test_security.py` | hashing, password rules, token expiry, wrong secret, missing claims |
| `test_auth.py` | register, duplicates (case-insensitive), login, lockout, no hash leaks |
| `test_me_logout.py` | auth dependency, forged tokens, logout revocation |
| `test_content.py` | YouTube parser (valid & malicious links), text limits, isolation |
| `test_sessions.py` | readings, averages, 409 after end, cross-user 404 on every route |
| `test_profile.py` | rename, password change, token invalidation, full account deletion |

Frontend: `cd frontend && npm ci && npm run build`. Full manual acceptance steps live in [`docs/ACCEPTANCE.md`](docs/ACCEPTANCE.md).

---

## ⚙️ Configuration

All settings come from environment variables (see [`.env.example`](.env.example)). **Never commit `.env`.**

| Variable | Used by | Example | Notes |
|---|---|---|---|
| `MONGO_URL` | backend | `mongodb://mongodb:27017` | Use the service name inside Docker, not `localhost` |
| `MONGO_DB` | backend | `focusflow` | |
| `JWT_SECRET` | backend | *(random, 32+ chars)* | Server will not start without it |
| `JWT_EXPIRE_MINUTES` | backend | `60` | |
| `CORS_ORIGINS` | backend | `http://localhost:3000,http://localhost:5173` | Comma-separated |
| `API_URL` | frontend | `http://localhost:8000` | Written to `config.js` at startup. **Empty in the cloud** = same origin |
| `GEMINI_API_KEY` | backend | *(empty)* | Optional, empty disables it |
| `DOCKER_USER` | scripts, compose | `your-docker-hub-user` | Image namespace on Docker Hub |
| `MONGO_HOST_PORT` | dev compose | `27018` | Optional, if 27017 is taken |

---

## ☁️ Cloud deployment

The scripts in [`scripts/`](scripts/README.md) deploy the exact same images to Google Cloud (region `me-west1`):

```bash
DOCKER_USER=<user> scripts/build-and-push.sh                        # 1. build linux/amd64 images and push
PROJECT_ID=<id> scripts/gcp/setup-secrets.sh                        # 2. Secret Manager + service account
PROJECT_ID=<id> DOCKER_USER=<user> DOMAIN=<host> scripts/gcp/deploy.sh   # 3. Cloud Run services
PROJECT_ID=<id> DOMAIN=<host> scripts/gcp/setup-lb.sh               # 4. static IP, NEGs, URL map, managed cert
```

- Secrets are typed hidden (`read -s`) and piped to `gcloud`, so they never reach the shell history.
- The backend service account has **only** `roles/secretmanager.secretAccessor` on its own secrets.
- `deploy.sh --grading` keeps one warm backend instance during the grading window.
- After grading: `scripts/gcp/teardown-lb.sh` removes the billable load balancer resources.

> 🌐 **Behind a TLS-filtering network?** `scripts/local-ca-base-images.sh` builds base images that trust your filter's CA, without touching the Dockerfiles. See [`scripts/README.md`](scripts/README.md).

---

## 🤝 Contributing

This project follows a strict, PR-based workflow. Read [`GIT_WORKFLOW.md`](GIT_WORKFLOW.md) first.

- 🌿 **One task = one branch = one PR.** Branch names like `feat/T13-content-api`, task IDs from [`TASKS.md`](TASKS.md).
- 🚫 **Never commit to `main`** and never commit secrets. Only `.env.example` with placeholders.
- 📝 **Conventional Commits** with a mandatory **"How to test"** section and a `Task: T<NN>` footer.
- ✅ Run `pytest -q` / `npm run build` before every commit; PRs use the [template](.github/pull_request_template.md).
- 👀 Merging is done by a human reviewer with **Squash and merge**.

---

## 📚 Documentation

| Document | Purpose |
|---|---|
| [`GIT_WORKFLOW.md`](GIT_WORKFLOW.md) | Branching, commit format, PR checklist |
| [`TASKS.md`](TASKS.md) | Every task T00–T41 with definition of done and verification steps |
| [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) | Each assignment requirement mapped to the task that implements it |
| [`docs/ACCEPTANCE.md`](docs/ACCEPTANCE.md) | Manual acceptance checklist, local and cloud |
| [`frontend/src/attention/README.md`](frontend/src/attention/README.md) | The on-device attention pipeline |
| [`scripts/README.md`](scripts/README.md) | Build, secrets, deploy and load balancer scripts |

---

<div align="center">

**FocusFlow** · Built as a bootcamp project (assignments 3 & 4)

React · FastAPI · MongoDB · MediaPipe · ONNX Runtime · Docker · Google Cloud

</div>
