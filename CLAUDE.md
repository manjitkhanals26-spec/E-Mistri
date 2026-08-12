# CLAUDE.md — e-Mistri

This file is the source of truth for how the **e-Mistri** project is structured, why each
technical decision was made, and what the build plan is. Claude (and any human contributor)
should read this before writing code in this repo.

---

## 1. Project Overview

**e-Mistri** is an AI-based personalized mechanic app. A user identifies their car via VIN
(Vehicle Identification Number) and gets:

1. **Smart Digital Garage** — servicing/maintenance schedule, a vehicle health dashboard,
   a "health score" for the car, and alerts for parts that need maintenance/replacement soon.
2. **Natural Language Symptom Checker (Chatbot)** — user describes a problem via text, audio,
   or video; the system analyzes it and diagnoses the likely issue.
3. **AI-Generated Repair Guides** — step-by-step guides for common small fixes (e.g. fixing a
   flat tyre), shown standalone or suggested after a chatbot diagnosis.

**Team:** 2–3 people, beginner level, college/personal project.
**Timeline:** 7 weeks, single GitHub repo (monorepo), starting from an empty repo today.

Because the team is learning as they go, every technical choice below favors **the option
with the best tutorials/documentation and lowest setup pain**, not the "most powerful" option.

---

## 2. Tech Stack & Why

| Layer | Choice | Why this and not something fancier |
|---|---|---|
| Frontend | Flutter | Already decided by team |
| Backend | FastAPI (Python) | Already decided by team |
| Database | PostgreSQL | Already decided by team |
| AI (chat/diagnosis) | DeepSeek API | Already decided by team |
| ORM | **SQLAlchemy 2.0 + Alembic** | Industry standard, huge number of tutorials, Alembic gives you version-controlled DB migrations (critical once 3 people touch the same DB) |
| Auth | **JWT (access + refresh token), via `fastapi-users` or hand-rolled with `passlib` + `python-jose`** | Stateless, works cleanly with a mobile app (no cookies/sessions to manage), extremely common pattern with tons of guides |
| VIN Decoding | **NHTSA vPIC API** (`https://vpic.nhtsa.dot.gov/api/`) | Free, no API key, no rate-limit headaches, official US government data source, returns make/model/year/engine from a VIN |
| Audio transcription | **OpenAI Whisper (open-source, run via `faster-whisper` or `openai-whisper` pip package)** or Whisper API if compute is a problem | Turns voice symptom reports into text so DeepSeek (a text model) can reason over them |
| Video input (v1) | Extract 1–3 key frames + let user add a short text caption; defer full video-AI to a stretch goal | Full video understanding is a hard research problem — not realistic in 7 weeks for a beginner team. Frame extraction gets 80% of the value for 20% of the effort. |
| Local dev environment | **Docker Compose** (Postgres + backend in containers) | Avoids "works on my machine" problems across 2–3 laptops |
| Flutter state management | **Provider** | Simplest official-Google-recommended state management option; Riverpod is "better" long-term but has a steeper learning curve — not worth it under this timeline |
| Backend hosting (for demo) | **Railway or Render** (free tier) | One-click deploy from GitHub, free Postgres included |

> **Open decision, revisit later:** If DeepSeek's API doesn't support audio/video natively,
> we pre-process (Whisper for audio, frame-caption for video) and always send DeepSeek **text**.
> Confirm DeepSeek's exact API capabilities before Week 5 — see Week 5 tasks.

---

## 3. Repo Structure (Monorepo)

```
e-mistri/
├── CLAUDE.md
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── backend/
│   ├── app/
│   │   ├── main.py                # FastAPI app entrypoint
│   │   ├── core/
│   │   │   ├── config.py          # env vars, settings
│   │   │   └── security.py        # JWT, password hashing
│   │   ├── db/
│   │   │   ├── base.py            # SQLAlchemy Base, session
│   │   │   └── session.py
│   │   ├── models/                # SQLAlchemy ORM models
│   │   │   ├── user.py
│   │   │   ├── vehicle.py
│   │   │   ├── maintenance.py
│   │   │   ├── part.py
│   │   │   ├── chat.py
│   │   │   └── repair_guide.py
│   │   ├── schemas/                # Pydantic request/response models
│   │   │   ├── user.py
│   │   │   ├── vehicle.py
│   │   │   └── ...
│   │   ├── routers/                # API route handlers, one file per feature
│   │   │   ├── auth.py
│   │   │   ├── vehicles.py
│   │   │   ├── garage.py
│   │   │   ├── chatbot.py
│   │   │   └── repair_guides.py
│   │   ├── services/                # business logic, kept OUT of routers
│   │   │   ├── vin_service.py       # calls NHTSA vPIC
│   │   │   ├── health_score_service.py
│   │   │   ├── ai_service.py        # calls DeepSeek
│   │   │   └── transcription_service.py  # Whisper
│   │   └── ai/
│   │       └── prompts.py           # all DeepSeek prompt templates live here
│   ├── alembic/                     # DB migrations
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
│
├── mobile/                          # Flutter app
│   ├── lib/
│   │   ├── main.dart
│   │   ├── core/                    # constants, theming, API client
│   │   ├── models/                  # Dart data models
│   │   ├── providers/               # Provider state classes
│   │   ├── screens/
│   │   │   ├── auth/
│   │   │   ├── garage/
│   │   │   ├── chatbot/
│   │   │   └── repair_guides/
│   │   └── widgets/                 # shared reusable widgets
│   ├── test/
│   └── pubspec.yaml
│
└── docs/
    └── api-notes.md                 # running notes on API contracts between FE/BE
```

**Rule of thumb for FastAPI:** routers only handle HTTP concerns (parse request, call a
service, return response). All actual logic (calling DeepSeek, computing health score,
decoding VIN) lives in `services/`. This keeps routers thin and testable.

---

## 4. Core Database Models (v1)

Keep these lean at first — add fields as features demand them, don't over-design upfront.

- **User**: id, email, hashed_password, name, created_at
- **Vehicle**: id, user_id (FK), vin, make, model, year, engine_type, mileage, last_updated
- **MaintenanceItem**: id, vehicle_id (FK), item_name (e.g. "Oil change"), interval_km,
  interval_months, last_done_date, last_done_mileage, next_due_date, next_due_mileage
- **Part**: id, vehicle_id (FK), part_name, condition_status (good/monitor/replace_soon),
  estimated_life_km, current_estimate_km
- **ChatSession**: id, user_id (FK), vehicle_id (FK, nullable), created_at
- **ChatMessage**: id, session_id (FK), sender (user/ai), content, input_type (text/audio/video), created_at
- **RepairGuide**: id, title, symptom_tags (array/text), steps (JSON or markdown), difficulty, related_parts

**Health score (v1 approach — keep it simple, not ML):** a rule-based weighted score out of 100
based on: how overdue maintenance items are, how many parts are flagged "replace_soon", and
mileage since last full service. Don't try to build a real ML model for this in 7 weeks —
a well-reasoned formula is a perfectly legitimate v1 and is explainable in a demo/viva.

---

## 5. AI / DeepSeek Integration Approach

1. **Text chatbot (symptom checker):** user message → optionally include vehicle context
   (make/model/year/mileage) → send as a system + user prompt to DeepSeek's chat completions
   endpoint → return diagnosis + confidence + suggested next step (e.g. "this sounds like
   brake pad wear — see repair guide" or "this needs a mechanic, don't drive it").
2. **Audio input:** audio file → Whisper transcribes to text → text goes through the same
   pipeline as (1). The user never has to know Whisper exists; it's invisible plumbing.
3. **Video input (v1, simplified):** extract a couple of frames (e.g. with `ffmpeg` or
   OpenCV) → ask user for a one-line caption of what they're showing → combine caption +
   frame description into the same text pipeline as (1). Full frame-by-frame video AI
   analysis is a stretch goal, not a Week 1–7 commitment.
4. **Repair guides:** for the MVP, **pre-write and store 10–15 guides** for the most common
   simple fixes (flat tyre, dead battery jump start, wiper blade replace, low coolant, etc.)
   as structured content in the `RepairGuide` table — optionally using DeepSeek to help you
   *draft* this content once, offline, not live per-request. Live guide generation per
   arbitrary problem is a stretch goal once the core loop works.
5. All prompt text lives in `backend/app/ai/prompts.py` so it's easy to iterate without
   digging through route/service code.

---

## 6. Auth Flow (v1)

- `POST /auth/signup` — email + password → hash password (bcrypt via passlib) → create user
- `POST /auth/login` — verify password → issue JWT access token (short-lived, ~30 min) +
  refresh token (long-lived, ~7 days)
- Protected routes require `Authorization: Bearer <token>` header
- Flutter stores tokens in `flutter_secure_storage` (not plain SharedPreferences)

---

## 7. Dev Environment

- `docker-compose.yml` spins up Postgres + backend together
- `.env.example` documents required variables (never commit real `.env`):
  ```
  DATABASE_URL=postgresql://postgres:postgres@db:5432/emistri
  JWT_SECRET=changeme
  DEEPSEEK_API_KEY=your_key_here
  ```
- Backend run locally: `docker compose up --build`
- Flutter run locally: `flutter run` (point `API_BASE_URL` at `http://localhost:8000` or
  your machine's local IP if testing on a physical phone)

---

## 8. Conventions

- **Branches:** `main` (always deployable) ← `dev` (integration) ← `feature/<short-name>`
  branches. Open a PR into `dev`, never commit directly to `main`.
- **Commits:** short imperative style — `add vehicle model`, `fix VIN lookup 404`, `wip chat UI`
- **Backend formatting/linting:** `black` + `ruff`
- **Flutter formatting:** `dart format`, `flutter_lints` enabled in `analysis_options.yaml`
- **Testing:** `pytest` for backend (at minimum: service-layer functions like health score
  calculation and VIN parsing), `flutter test` for widget tests on core screens. Don't aim
  for high coverage in 7 weeks — test the logic that's easy to get subtly wrong (health
  score math, JWT expiry, VIN decode edge cases).

---

## 9. Suggested Role Split (2–3 people)

Adjust to your team, but a workable split:
- **Person A — Backend/DB:** FastAPI routers, models, Alembic migrations, auth, VIN service
- **Person B — Frontend/Flutter:** all app screens, Provider state, API integration
- **Person C — AI integration:** DeepSeek prompts, Whisper pipeline, repair guide content,
  health score logic (works closely with Person A)

If only 2 people, merge B and C, or A and C — whichever pairing matches existing skills.

---

## 10. 7-Week Roadmap

### Week 1 — Foundations
- Set up monorepo structure above, `.gitignore`, `README.md`
- Docker Compose: Postgres + FastAPI "hello world" connected and running
- Flutter: blank app scaffolded, runs on emulator/device
- Agree on Git branching workflow, everyone pushes a test branch/PR
- Prototype: standalone script hitting NHTSA vPIC API with a sample VIN, confirm response shape
- **Deliverable:** backend responds on `/health`, DB connected, Flutter app boots, VIN decode
  works in a throwaway script/Postman

### Week 2 — Auth + Vehicle Core
- `User` model + Alembic migration
- Signup/login endpoints + JWT issuing
- `Vehicle` model, `POST /vehicles` endpoint that takes a VIN, calls `vin_service`, stores
  decoded make/model/year
- Flutter: signup/login screens, secure token storage, "Add Vehicle by VIN" screen
- **Deliverable:** a user can register, log in, and add a vehicle by typing its VIN — real
  make/model/year appears, pulled live from NHTSA

### Week 3 — Smart Garage: Backend
- `MaintenanceItem` and `Part` models + migrations
- Seed a default maintenance schedule template (e.g. oil every 10,000 km / 6 months, etc.)
  applied when a vehicle is added
- Health score calculation service (rule-based formula, documented clearly in code comments)
- `GET /garage/{vehicle_id}` endpoint returning dashboard payload: health score, upcoming
  maintenance, parts needing attention
- **Deliverable:** hitting the dashboard endpoint in Postman returns a real, computed payload

### Week 4 — Smart Garage: Frontend
- Flutter dashboard screen: health score visual (a simple gauge/progress ring is enough),
  maintenance schedule list, "parts needing attention" section
- Wire it to the Week 3 endpoint, handle loading/error states
- **Deliverable:** garage dashboard is fully functional end-to-end in the app

### Week 5 — Symptom Checker: Text + Audio
- Confirm DeepSeek API request/response shape and auth (get this early, it gates everything)
- `ai_service.py`: send a message + vehicle context to DeepSeek, return structured diagnosis
- `POST /chat/message` endpoint, `ChatSession`/`ChatMessage` models
- Add Whisper: `POST /chat/audio` endpoint — accept audio file, transcribe, feed into the
  same chat pipeline
- Flutter: chat UI (text bubble list + input box), mic button that records and uploads audio
- **Deliverable:** user can type or speak a symptom and get back an AI diagnosis in-app

### Week 6 — Symptom Checker: Video + Repair Guides
- Simple video handling: extract a frame or two (ffmpeg/OpenCV) + require a short caption
  from the user, feed into the chat pipeline
- Write/curate 10–15 `RepairGuide` entries covering common simple fixes
- `GET /repair-guides` and `GET /repair-guides/{id}` endpoints
- Link chatbot diagnosis output to a relevant guide when one exists (simple tag matching is fine)
- Flutter: guide list screen + guide detail screen (step-by-step layout), link from chat results
- **Deliverable:** video symptom flow works at a basic level; repair guides are browsable and
  linked from diagnoses

### Week 7 — Integration, Testing, Polish, Demo Prep
- Full end-to-end pass: signup → add vehicle → view dashboard → report a symptom → get
  diagnosis → view linked repair guide
- Fix bugs found during that pass, tidy up error handling and loading states everywhere
- Add a handful of `pytest`/`flutter test` tests on the riskiest logic (health score, auth)
- Seed realistic demo data (2–3 vehicles, populated maintenance history) so the demo doesn't
  start from an empty state
- Deploy backend to Railway/Render (optional but recommended for a live demo)
- Prepare a demo script/slides walking through all 3 features
- **Deliverable:** working, demo-ready MVP covering all three core features

---

## 11. Assumptions Made (revisit if wrong)

- DeepSeek is assumed to be accessed as a text-in/text-out chat completions API, similar to
  OpenAI's format. If it has native audio/video support, Week 5–6 can be simplified —
  confirm this against DeepSeek's actual docs before building the Whisper/frame pipeline.
- Health score is rule-based, not ML-based, for v1 — appropriate for a 7-week beginner timeline.
- Video "AI analysis" is intentionally simplified to frame extraction + user caption, not
  full video understanding.
- Repair guides are curated/pre-written for the MVP, not generated live per arbitrary query.

---

## 12. Commands Reference (fill in as the project grows)

```bash
# Backend
docker compose up --build          # start Postgres + FastAPI
alembic revision --autogenerate -m "message"   # create a migration
alembic upgrade head               # apply migrations
pytest                             # run backend tests

# Frontend
flutter pub get
flutter run
flutter test
```
