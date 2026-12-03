# ShikshaSetu

**An offline-capable school attendance and timetable system for rural classrooms.**

ShikshaSetu is a full-stack React, Vite, Express, and Progressive Web App (PWA) platform built for intermittent or zero-connectivity school environments. A teacher opens an assigned period, checks the roster, optionally uses on-device person detection on a classroom photograph as a visual headcount aid, and records attendance offline in IndexedDB for later replay. A principal manages the school directory, schedules weekly lessons and cover teachers via a local CP-SAT solver, reviews period completion, rectifies records with an audit trail, and sends school or role-targeted announcements.

- **Repository:** https://github.com/pabitra-hota/ShikshaSetu
- **Live Deployment:** https://shikshasetu-swart.vercel.app *(health endpoint `/api/health` live; latest `main` Vercel proxy uses `SCHOOL_API_ORIGIN` in [api/index.js](api/index.js) to forward API traffic to a persistent Express host such as [render.yaml](render.yaml))*
- **Stack:** React 19, Vite 6, Tailwind CSS 4, TanStack Query 5, Dexie (IndexedDB), MediaPipe Tasks Vision (`EfficientDet-Lite0 INT8`), Express 4, Zod 4, `jose` JWT, `bcryptjs`, Python OR-Tools `9.14.6206` CP-SAT, file-locked JSON persistence (`data/school.json`)
- **Automated Tests:** `25 / 25` passing across 8 test suites via `npm test` (`node --test tests/*.test.js`)

## Abstract

A rural school may need to record attendance while its internet connection is unavailable. A paper register can also make it difficult for a principal to distinguish a missing attendance submission from an absent student. ShikshaSetu connects a weekly timetable to dated, teacher-confirmed attendance sessions. The browser can hold attendance locally for later synchronization. A school-scoped API maintains the authoritative register and produces period-level reports. The project uses two computational techniques for different tasks. A pretrained object detector assists with a visual headcount. A local constraint solver builds weekly schedules subject to staff availability, teaching groups and existing commitments. The project demonstrates these workflows with fictional school data. Field accuracy, speed on school hardware and educational impact require separate evaluation.

**Keywords:** rural education, attendance register, React, offline-first PWA, IndexedDB, person detection, constraint programming, timetable scheduling.

## Reading guide

| Reader | Start here |
|---|---|
| Teacher or evaluator | [Classroom walkthrough](#classroom-walkthrough) and [photo counting](#how-photo-counting-works) |
| Principal | [Roles and screens](#roles-and-screens), [timetables](#how-timetables-work) and [reports](#reports-and-announcements) |
| Developer | [Local setup](#local-setup), [project structure](#project-structure), [architecture](#architecture-and-source-map), [API](#http-api) and [data dictionary](#data-dictionary) |
| Deployment & QA | [Operation and deployment](#operation-deployment-and-troubleshooting), [verification](#verification-and-evaluation) and [limitations and roadmap](#limitations-and-roadmap) |

## Project structure

```text
ShikshaSetu/
├── api/
│   └── index.js                 # Vercel serverless /api proxy forwarding to SCHOOL_API_ORIGIN
├── client/
│   └── src/
│       ├── App.jsx              # Client routes, auth guards, offline/sync providers
│       ├── pages/               # Landing, Login, Dashboard, Attendance, Timetable, Sync, Reports, etc.
│       ├── components/          # UI layout, dashboard cards, photo bounding boxes, PWA prompts
│       ├── hooks/               # Notification polling, school directory queries, sync engine hooks
│       └── lib/                 # IndexedDB offline store, sync replay, MediaPipe detector, validation
├── server/
│   ├── index.js                 # Express server mounting /api/* routes and built SPA assets
│   ├── routes/                  # 14 route modules (auth, attendance, timetable, school-planner, sync, etc.)
│   └── lib/                     # File-locked JSON store, query helpers, JWT/RBAC auth, solver runner
├── scripts/
│   ├── seed.js                  # Demo school seed script (fictional staff, classes, students)
│   ├── seed-school-routine.js   # Weekly routine seed script
│   ├── import-sqlite.js         # Legacy SQLite-to-JSON importer
│   ├── solve-school-week.py     # Full-week CP-SAT school planner solver (OR-Tools)
│   └── solve-timetable.py       # Single-class/section CP-SAT timetable solver (OR-Tools)
├── tests/                       # 8 Node test suites (25 tests covering sync, AI review, RBAC, storage, solver)
├── DATABASE.md                  # JSON storage operations, lock recovery, SQLite import, venv setup
├── vercel.json                  # Vercel SPA + serverless proxy configuration
├── render.yaml                  # Persistent-disk Express + Python solver deployment blueprint
├── vite.config.js               # Vite 6 config + custom service worker precache manifest generator
├── .env.example                 # Environment template (JSON_DATABASE_PATH, JWT_SECRET)
└── package.json                 # Node >= 18 scripts, dependencies, and test entrypoint
```

## Local setup

Run commands from the directory containing this README and `package.json`. Use Node.js and npm. The package declares Node 18 or newer. Node 22.13 or newer also supports the optional SQLite importer. Python 3.12 with a virtual environment is a supported setup for automatic scheduling. Initial dependency installation requires access to the packages.

```sh
npm ci
cp .env.example .env
python3 -m venv .scheduler-venv
.scheduler-venv/bin/python -m pip install -r requirements-scheduler.txt
```

On Windows PowerShell, use `Copy-Item .env.example .env`, create the environment with `py -3.12 -m venv .scheduler-venv`, install with `.\.scheduler-venv\Scripts\python.exe -m pip install -r requirements-scheduler.txt` and set `SCHEDULER_PYTHON` to that executable's absolute path. Preserve an existing configured `.env`.

For a **new demo database only**, run `npm run db:seed`. For an existing installation, keep its configured data file and skip initialization. Then run `npm run dev` and open `http://localhost:5173`. The public landing page leads to classroom login. The Vite development server proxies API calls to Express on port `4000`, with health checks exposed at `http://localhost:4000/api/health`. To verify the automated test suite locally, run `npm test` (runs 25 unit and integration tests via `node --test tests/*.test.js`).

| Command | Purpose |
|---|---|
| `npm run dev` | Start the API watcher and Vite together |
| `npm run dev:client` / `npm run dev:server` | Start one process for debugging |
| `npm test` | Run the Node test suite. Install the solver for the scheduling integration test |
| `npm run build` / `npm run vercel-build` | Produce the browser distribution in `dist/` |
| `npm start` | Serve the built frontend and API together in production mode |
| `npm run preview` | Preview the frontend build. A working API is still required for school workflows |
| `npm run db:seed-school-routine` | Populate the supported demo routine in an existing demo school. This writes school records |
| `npm run db:import -- /path/to/old.db` | Import a previous SQLite installation into a new JSON target |

### Demo school and accounts

The demo represents Gram Panchayat Model School, Sundarpur. Grades 1–8 each have Section A and Section B. Each section has a class lead. The demo defines 16 leads, two English faculty members and one substitute. Leads can also teach other lessons within their teaching group. The routine setup creates four sample pupils for a section with no active enrolment. Existing rosters can have different sizes. The login page's **Demo Quick-Fill Accounts** fills the credentials. Select **Access Classroom** to sign in.

| Demo role | Email | What to demonstrate |
|---|---|---|
| Principal | `admin@ruralshiksha.gov.in` | School timetable, reporting, corrections and announcements |
| Class 5 lead | `anita.das@ruralshiksha.gov.in` | Section roster, assigned period and attendance review |
| Middle-school English faculty | `dev.malik@ruralshiksha.gov.in` | Subject teaching within grades 6–8 |
| Primary substitute | `priya.nair@ruralshiksha.gov.in` | A principal-assigned cover period for a particular date |

These fictional accounts use `Password@123` in the seeded demo. The [demo staff directory](client/src/lib/demo-staff.js) lists every teacher by name, group or grade, section, email and specialization. Public quick-fill credentials and sample accounts belong in a demonstration installation. A deployment containing real school records needs private accounts and a separate access review.

## Roles and screens

The API uses `ADMIN` for the principal and `TEACHER` for staff. A section lead, subject teacher and substitute share the teacher role. Their assignments determine which periods they can open. Teaching-group membership alone does not grant permission to mark every pupil in that group.

| Screen | Principal | Teacher |
|---|---|---|
| Dashboard, `/dashboard` | School overview, class summaries, follow-ups and dated period submission status | Own classroom and scheduled work, with a route into attendance |
| Timetable, `/timetable` | Manual period editor, date-specific cover, automatic preview and apply | Assigned periods and effective cover duties |
| Classes, `/classes` | Class and section setup, rosters and section schedules | Accessible class and section details |
| Students, `/students`, `/students/:id` | Directory, profile, individual maintenance and bulk import | Accessible students and their scoped records |
| Staff and settings, `/teachers`, `/settings` | Staff accounts, teaching group, class assignments and school configuration | Administration restricted to the principal |
| Attendance, `/attendance` | School oversight and authorized corrections | Select assigned period, count a photo if useful, review and submit |
| Reports, `/reports` | School-wide and filtered class or section reports | Accessible records marked through the teacher's account |
| Sync, `/sync` | Inspect work queued on the current device and account | Review pending uploads, retry and handle conflicts |
| Messages, `/notifications` | Compose, edit, withdraw and manage message history | Read announcements, manage personal history and see unread count |

The public routes are `/` and `/login`. React Router handles client-side navigation. The shared layout includes a theme switch, connection/sync state and notifications. Desktop navigation uses a sticky sidebar. Narrow screens use mobile navigation and scrollable content for wide tables. Light and dark themes share selection and focus treatments, including translucent navigation surfaces. Theme preference is applied on load and kept on the device. The initial theme is dark.

## Classroom walkthrough

1. The principal creates or selects the school class, its section and teacher. Each teacher has a primary (grades 1–5) or middle (grades 6–8) teaching group. The principal schedules a subject, weekday, start/end time and teacher for the section.
2. The teacher signs in and opens the dashboard for a school date. Date selection uses the Indian school day. Selecting a period identifies a particular timetable entry, date and roster. A date-specific cover assignment changes who is authorized for that occurrence.
3. The teacher can open a classroom photo to get a visual estimate, or proceed directly to the roster. Each pupil needs a deliberate status selection. The register supports **Present**, **Absent**, **Late** and **Excused**. A missing decision stays unmarked.
4. Submission associates each student's decision with a dated session. A student attending Hindi and Mathematics on the same day has two distinct period records. A legacy daily record remains recognizable as legacy attendance.
5. Completion is evaluated against the active roster. A period with an incomplete roster remains **Not marked**. The principal can inspect submitted work and see the actual marker and time. Offline work can appear as saved locally to the teacher before the principal can see it.
6. A principal can rectify a stored attendance status and supply a reason. The correction audit preserves the change. Keeping snapshots of historical period details lets reports distinguish what was taught from subsequent schedule edits.

### How photo counting works

The [detector implementation](client/src/lib/ai/detectPeople.js) runs **EfficientDet-Lite0 INT8**, a pretrained object-detection model, through MediaPipe Tasks Vision in the browser. The model is served from `/models/efficientdet-lite0-int8.tflite`. The JavaScript loader and WebAssembly binary are bundled with the project. CPU inference works on still images and requires no external inference service. The school must first install or cache the app and its assets on the device for offline use.

1. A teacher chooses a classroom picture. The detector keeps the `person` category with a score threshold of 0.30.
2. It runs on the full image. For pictures at least 640 × 400 pixels, it also examines four overlapping corner crops. Each crop spans about 62% of the original width and 68% of the height. The longest crop edge used for inference is capped at 640 pixels.
3. The detector converts the crop boxes back to original-image coordinates, rejects clipped crop-edge candidates and merges likely duplicates in descending confidence order. The overlap thresholds are 0.43 intersection-over-union or 0.80 intersection over the smaller box.
4. The [photo counter](client/src/components/school/PhotoCount.jsx) displays the count and boxes. A teacher can add a box for a missed pupil, remove a duplicate or an adult, and undo a correction.

The displayed number is an **estimate of visible people**. A teacher in the frame can be counted. Crowding, occlusion, posture, blur and distance can affect the result. The score threshold is a detector setting, not an accuracy measurement. The counting workflow does not identify pupils, reconcile people to a register or submit attendance. The repository retains older face-related utilities and data fields. Describe photo-based individual identification as future work. No custom training dataset or measured recognition accuracy is established by the presence of a model.

## How timetables work

**Manual scheduling.** A principal can add, edit or retire a weekly period with a section, subject, teacher, day and start/end time. The server checks teaching group and overlapping assignments for the section and teacher. A one-day absence uses date-specific substitute coverage. A recurring staff or time change belongs in the weekly editor. This distinction keeps a one-day substitute from receiving future weeks by mistake.

**One-section automatic schedule.** The principal chooses five daily lessons and their eligible teachers. The local Google OR-Tools CP-SAT solver constructs a six-day plan, considering other school bookings. A preview shows the proposed subjects, teachers, times and changes. Periods protected by attendance or coverage are accounted for. The principal reviews and applies the result separately.

**School-wide automatic schedule.** The principal selects all grades, grades 1–5, or grades 6–8. The planner reads the school's classes, sections, leads, teacher groups, subjects, assignments and existing periods. It uses subject and assignment information to choose among eligible teachers. It considers bookings outside the selected scope. Each day's target sections are planned together so a teacher cannot be scheduled in two places at once. Preserve/rearrange preferences guide selection among feasible choices. Custom periods overlapping the standard grid can require manual review.

Previewing does not modify the live routine. The server validates the current school state again before applying a plan. A stale preview, unavailable teacher or infeasible set of constraints can require a new preview or an assignment change. The solver runs locally on the Express host after setup. It is a constraint-programming algorithm and requires no pretrained timetable model. See the [single-section solver](scripts/solve-timetable.py), [school-wide solver](scripts/solve-school-week.py) and [school planner API](server/routes/school-planner.js).

| Demo timetable | Time |
|---|---|
| Period 1 | 07:00–07:45 |
| Period 2 | 07:45–08:30 |
| Period 3 | 08:30–09:15 |
| Meal break | 09:15–09:30 |
| Period 4 | 09:30–10:15 |
| Period 5 | 10:15–11:00 |

The scheduled teaching grid runs Monday through Saturday. Five lessons × six days × sixteen sections gives **480 weekly teaching slots** in a fully populated demo. This is a schedule capacity, not a student count. Grades 1–2 use Hindi, English, Mathematics, Environmental Studies and Art & Craft. Grades 3–5 use General Knowledge in the fifth slot of the curriculum. Grades 6–8 use Hindi, English, Mathematics, Science and Social Studies. The [school-week definition](server/lib/school-week.js) is the reference for grade subjects and lesson times.

## Reports and announcements

**Attendance analytics.** Choose a date range and, where permitted, a class and section. The reports endpoint aggregates the filtered records into totals, per-student summaries and detailed audit entries. Period details include subject, time and teacher where available. The percentage is the rounded value of `100 × (present + late) / total recorded marks`, or zero for an empty total. Excused records remain in the denominator. A pupil with four present periods and one late period therefore has 100% by this definition. Missing submissions are visible through period completion and do not automatically add absences to the denominator. The screen supports export and printing. See [report calculations](server/routes/reports.js) and the [reports screen](client/src/pages/Reports.jsx).

**Announcements.** The principal can select all teachers or one teacher in the school and send a message up to 2,000 characters. The teacher's bell shows the unread count. The client polls every ten seconds while active and refreshes on window focus. Reading stores a receipt for that version. A teacher can move a read message into personal history. Editing a live announcement increments its version and clears previous receipts, so it appears unread again even to someone who archived it. Withdrawing hides it from recipients. Permanent deletion from principal history removes the announcement and its receipts. Version checks reject actions on stale copies. Delivery uses the app and its API, without a mobile push or SMS service.

## Architecture and source map

```text
Teacher / principal browser
  React + Router ── fetch / React Query ── /api ── Express routes
       │                                              │
       ├── IndexedDB via Dexie (offline queue)         ├── JSON transactions → private school.json
       ├── service worker (shell/model assets)         └── Python / OR-Tools → timetable preview
       └── MediaPipe + local model → editable count
```

| Layer | Technology and responsibility | Source |
|---|---|---|
| Client entry and routing | JavaScript/JSX, React 19, Vite 6, React Router 6 | [App routes](client/src/App.jsx), [client entry](client/src/main.jsx) |
| Interface | Tailwind CSS 4, shared theme styles, Lucide icons, Recharts charts | [Styles](client/src/index.css), [components](client/src/components), [pages](client/src/pages) |
| State | Context for shared app concerns, local React state for forms and interactions, TanStack Query for suitable server reads | [Providers](client/src/components/providers), [hooks](client/src/hooks) |
| Offline | Dexie 4 over IndexedDB, service worker and PWA manifest | [Device schema](client/src/lib/offline/db.js), [sync logic](client/src/lib/sync), [service worker](client/public/sw.js) |
| HTTP and identity | Express 4, JSON REST endpoints, cookie-parser, bcryptjs and jose; Zod schemas for input | [API entry](server/index.js), [authorization scope](server/lib/access.js), [validation](server/lib/validation.js) |
| Persistence | Private JSON snapshot, repository operations, file locking and atomic writes | [Storage](server/lib/db.js), [query adapter](server/lib/json-queries.js), [models](server/lib/models.js) |
| Scheduling | Python and OR-Tools 9.14.6206 called by the backend | [Solver dependency](requirements-scheduler.txt), [runner](server/lib/run-solver.js) |
| Build and hosting | Vite development proxy, Express static serving, optional Vercel frontend and persistent Render API | [Vite](vite.config.js), [Vercel](vercel.json), [Render](render.yaml) |

### Offline lifecycle and trust boundaries

- A user first connects and signs in, then opens the relevant roster and timetable so the device has the data needed for work. A fresh browser without a cached app, account or roster needs an initial connection.
- Dexie stores students, classes, sections, timetable entries, attendance, queue operations and app metadata. Device attendance uses a session key and student ID. Queue entries carry an operation ID and owner. The service worker caches the app shell and assets and bypasses API responses.
- A teacher can record work locally and later synchronize it under the appropriate account. The API verifies permissions and processes operation IDs to handle retries. The sync screen provides feedback and conflict review. A lost network response and a successful final write are different events, which is why replay protection matters.
- Signing in, delivering announcements, generating schedules and viewing up-to-date school-wide reports require a reachable API. A school's local server can be reachable on its network even with no public internet. Clearing browser storage before upload can lose pending device work.
- The server verifies a signed HS256 session cookie named `shikshasetu_session` with a seven-day lifetime, HttpOnly and SameSite=Lax; production uses Secure cookies. Passwords are stored as bcrypt hashes. API handlers enforce school, role and assignment scope. Browser UI visibility alone is insufficient authorization.

## HTTP API

Paths below are relative to `/api`. Calls from the browser use the session cookie. IDs generally refer to database records. Individual route handlers are the reference for payload shapes, validation messages and error responses.

| Resource | Methods and paths | Meaning |
|---|---|---|
| Health and auth | `GET /health`, `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` | Process health, authenticate, restore session, clear cookie |
| Dashboard | `GET /dashboard` | Scoped school or teacher overview |
| Students | `GET, POST /students`, `POST /students/import`, `GET, PUT, DELETE /students/:id` | Directory, bulk import and individual profile operations |
| Classes and staff | `GET, POST /classes`, `GET, POST /teachers`, `PATCH /teachers/:id` | Classes, sections and staff administration |
| Weekly timetable | `GET, POST /timetable`, `PATCH, DELETE /timetable/:id`, `PUT /timetable/:id/coverage` | Read or manage periods and dated cover |
| Automatic timetable | `POST /timetable/automatic/preview`, `POST /timetable/automatic/apply`; `POST /timetable/automatic/school/preview`, `POST /timetable/automatic/school/apply` | Generate and apply a section or group plan |
| Attendance and sync | `GET, POST /attendance`, `PATCH /attendance/:id/rectify`, `POST /sync` | Read/submit marks, audited correction, queued batch upload |
| Reports | `GET /reports` | Optional `startDate`, `endDate`, `classId`, `sectionId` filters, with server-enforced scope |
| Notifications | `GET, POST /notifications`, `POST, PATCH, DELETE /notifications/:id` | List/send, acknowledge version, edit, archive/withdraw or permanently delete |
| School administration | `GET, PATCH /settings`, `POST /setup/school-routine` | Settings and demo routine setup |

For example, a principal posts `{"recipientId":null,"message":"Monday's staff meeting starts at noon."}` to `/api/notifications` for a broadcast. A private message uses the recipient's **user ID**. A teacher acknowledges the item with `POST /api/notifications/:id` and `{"version":1}` if version 1 is still current. A stale version returns HTTP 409. Full handlers are in [server/routes](server/routes).

## Data dictionary

The server stores related collections in one private file, normally `data/school.json`. IDs link accounts to profiles, staff to classes or periods, students to enrolments and marks to dated sessions. The weekly timetable entry is a recurring plan. Coverage is an exception on one date. An attendance session is an occurrence with historical snapshots. An attendance record is one pupil's decision. These distinctions matter when explaining daily reports or changing a teacher after a lesson.

The following inventory lists persisted fields and unique keys from the project's model definitions. A plus sign joins fields that are unique together. Field types, defaults and relationship definitions are in [models.js](server/lib/models.js).

| Collection | Fields | Unique keys |
|---|---|---|
| `announcementReceipt` | id, announcementId, userId, readVersion, deletedAt | id, announcementId + userId |
| `announcement` | id, schoolId, recipientId, recipientName, version, editedAt, deletedAt, senderName, message, createdAt | id |
| `school` | id, name, code, district, state, address, phone, createdAt, updatedAt | id, code |
| `schoolSettings` | id, schoolId, academicYear, attendanceCutoffTime, allowOfflineAttendance, requireTeacherConfirmation, aiConfidenceThreshold, offlineRetentionDays, createdAt, updatedAt | id, schoolId |
| `user` | id, email, name, passwordHash, role, schoolId, createdAt, updatedAt | id, email |
| `teacher` | id, userId, schoolId, teachingGroup, employeeId, phone, specialization, createdAt, updatedAt | id, userId |
| `class` | id, schoolId, name, gradeLevel, createdAt, updatedAt | id |
| `section` | id, name, classId, classTeacherId, createdAt, updatedAt | id |
| `timetableCoverage` | id, schoolId, timetableEntryId, date, teacherId, assignedByUserId, createdAt, updatedAt | id, timetableEntryId + date |
| `timetableEntry` | id, schoolId, teacherId, classId, sectionId, subject, dayOfWeek, startTime, endTime, isActive, createdAt, updatedAt | id |
| `student` | id, studentId, name, rollNumber, schoolId, classId, gender, dob, guardianName, guardianPhone, address, photoUrl, status, createdAt, updatedAt | id, studentId |
| `enrollment` | id, studentId, sectionId, academicYear, rollNumber, isActive, createdAt, updatedAt | id, studentId + academicYear |
| `biometricReference` | id, studentId, descriptor, photoThumbnail, qualityScore, isActive, createdAt, updatedAt | id |
| `attendance` | id, studentId, sectionId, sessionId, date, status, verifiedByAi, aiConfidence, verificationMethod, markedByUserId, deviceId, syncStatus, offlineCreated, clientRecordedAt, remarks, createdAt, updatedAt | id, sessionId + studentId |
| `attendanceSession` | id, sessionKey, schoolId, sectionId, timetableEntryId, isLegacy, date, timetableEntryIdSnapshot, subjectSnapshot, teacherIdSnapshot, teacherNameSnapshot, classNameSnapshot, sectionNameSnapshot, dayOfWeekSnapshot, startTimeSnapshot, endTimeSnapshot, markedByUserId, markedAt, createdAt, updatedAt | id, sessionKey, timetableEntryId + date |
| `attendanceCorrectionLog` | id, attendanceId, previousStatus, newStatus, reason, correctedByUserId, correctedAt | id |
| `device` | id, deviceId, userId, deviceName, browserInfo, lastSyncAt, createdAt, updatedAt | id, deviceId |
| `syncOperation` | id, operationId, deviceId, userId, entityType, batchSize, status, conflictDetails, errorMessage, syncedAt | id, operationId |

## Operation, deployment and troubleshooting

| Setting | Where and why |
|---|---|
| `JSON_DATABASE_PATH` | Express host. Absolute or project-relative path to the private JSON database |
| `JWT_SECRET` | Express host. Set a strong private signing secret for real deployments |
| `PORT` | Express HTTP listener, defaults to 4000 |
| `SCHEDULER_PYTHON` | Express host. Path to the Python interpreter with OR-Tools installed |
| `NODE_ENV` | Production mode enables secure session cookies. Use HTTPS for deployed accounts |
| `SCHOOL_API_ORIGIN` | Vercel frontend. HTTPS origin of the reachable persistent school API |

The simplest installation serves the Vite build and Express API from one host. Express falls back to the SPA entry point for direct page URLs. For split hosting, Vercel serves the client and [forwards API calls](api/index.js) to a persistent Express deployment. The [Render blueprint](render.yaml) provides a persistent disk. Keep the database outside the static build. A stateless function's temporary filesystem is unsuitable as the sole copy of a school's register.

| Symptom | What to check |
|---|---|
| Landing page loads but login fails | Check the API health endpoint, proxy configuration, correct database file and existence of the account in that installation. Quick-fill populates a form and cannot create a server account |
| Deployed login says “Configure SCHOOL_API_ORIGIN” | Configure the Vercel environment for the target deployment with the persistent API's HTTPS origin and redeploy |
| Teacher sees no period for today | Check weekday, selected date, teaching group, section assignment and date-specific cover. A substitute needs an effective assignment |
| Principal still sees “Not marked” | Check active roster completeness and whether the teacher's device uploaded its pending session |
| Planner cannot generate/apply | Check the Python interpreter and OR-Tools installation, eligible teachers, overlaps, protected periods and whether the preview is stale |
| Photo count seems high or low | Inspect every box, including visible adults and occluded pupils. Use the box editor before citing the count |
| Offline mode fails on a new device | First load the production app, model assets and required school data while connected. Service workers require a secure browser context such as HTTPS or localhost |

For backups, preserve a complete private copy of the JSON file and verify restoration in a separate installation. The storage adapter locks writes and atomically replaces the snapshot after a successful transaction. Use a single durable API installation. A large multi-school deployment needs measured concurrent-write performance and an appropriate storage design. The old SQLite importer is a migration utility. Prisma migrations and a running SQL database are unnecessary for this version. See [database operations and lock recovery](DATABASE.md).

## Verification and evaluation

Run `npm test` for the automated suite and `npm run build` to compile the frontend. The [test directory](tests) includes validation, attendance review, dated sessions, substitute permission, offline operation IDs, concurrent JSON storage, notification visibility and lifecycle, scheduling with pinned and busy periods, and historical face-vector utility tests. A mathematical helper test does not evaluate classroom detector accuracy.

For a reproducible demonstration, use disposable demo records and record the commit, machine, browser, network condition and observed result for each experiment.

| Experiment | Procedure and expected evidence |
|---|---|
| Permission boundary | Open two teacher accounts with different assignments. Check that each sees its authorized periods and that the API rejects an unauthorized write |
| Period accounting | Mark the same student in two lessons on one date. Review the two period records, completion state, and report denominator |
| Offline recovery | Cache a roster, disconnect, save attendance, reconnect and retry the upload. Check server confirmation and absence of duplicate marks |
| Substitute coverage | Assign a same-group teacher for one date. Verify marking rights on that occurrence and the regular assignment the following week |
| School planning | Preview a grade group, check every teacher and section for overlaps including outside-scope bookings, then apply. Change a booking before applying a second preview and inspect stale-plan handling |
| Teacher messaging | Send one broadcast and one private message. Read and archive a message as its recipient. Edit it as principal and verify renewed unread status. Withdraw and permanently delete it |
| Photo estimation | Independently label visible people and visible students in consented or licensed images. Compare raw model counts, false detections, missed people and human-corrected counts separately |
| Device usability | On an actual target PC and phone, measure first-load cost, cached inference time and offline save/sync time. Check keyboard navigation, themes, horizontal tables and direct URL refresh |

For a numerical evaluation, report the number and source of test images, ground-truth protocol, lighting, crowding and hardware. Mean absolute count error is the average of the absolute difference between the raw estimate and the reference count. Include timing over repeated runs and distinguish first model load from subsequent inference. For scheduling, report feasibility, solve time, overlapping assignments and changes to protected lessons. For synchronization, report records submitted, confirmed, duplicated and unresolved. No measured values or field-study outcomes are implied by this protocol.

## Limitations and roadmap

- **Persistence and split-host deployment:** Runtime records are stored in a file-locked JSON database (`data/school.json`), suitable for single-instance persistent hosts (such as [render.yaml](render.yaml)) or local deployments, rather than stateless serverless filesystems without an external backend (`SCHOOL_API_ORIGIN` in [api/index.js](api/index.js)). See [DATABASE.md](DATABASE.md) for lock recovery and SQLite migration notes.
- **Sync status UI label:** In [client/src/pages/Sync.jsx](client/src/pages/Sync.jsx), the Central Server card still displays a legacy static `"PostgreSQL Schema"` label even though server persistence now uses atomic JSON storage in [server/lib/db.js](server/lib/db.js).
- **On-device headcount scope:** MediaPipe EfficientDet-Lite0 counts visible people as a teacher aid (`scoreThreshold: 0.30` across full-frame and 4 corner crops with NMS deduplication) and remains strictly advisory—explicit teacher status selection is required and AI suggestions never overwrite confirmed attendance.
- **Hardware & field validation:** Speed and detection recall under classroom occlusion, low lighting, and entry-level mobile devices require dedicated field testing beyond the current 25-test automated suite.

## Security and repository hygiene

- `.env` runtime secrets and `/data/` JSON store files are excluded by `.gitignore`, while [.env.example](.env.example) provides safe configuration defaults (`JSON_DATABASE_PATH`, `JWT_SECRET`, app metadata).
- Set a strong random `JWT_SECRET` outside local development, and never commit live student records, `.env` files, or private classroom photos to version control.
- Seed scripts ([scripts/seed.js](scripts/seed.js) and [scripts/seed-school-routine.js](scripts/seed-school-routine.js)) populate fictional school data solely for demonstration and testing.
