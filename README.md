ShikshaSetu
An Offline-First Rural School Attendance and Timetable Management
System

ShikshaSetu ("Bridge of Education") is a full-stack web application
designed to simplify attendance tracking and timetable administration in
rural schools. It provides teachers with a mobile-friendly attendance
interface that can continue working during internet interruptions, while
giving principals tools to manage classes, teachers, schedules, reports,
and school announcements.
Table of Contents
- Problem Statement
- Key Features
- Technology Stack
- System Architecture
- Offline Attendance and
  Synchronization
- User Roles
- Project Structure
- Getting Started
- Testing
- Limitations and Future Scope
- Project Team
Problem Statement
Traditional school administration can involve time-consuming paper-based
roll calls, difficult-to-maintain registers, limited visibility into
missing attendance submissions, and complex manual timetable
preparation. Online-only systems can also become unavailable when a
school has an unstable internet connection.

ShikshaSetu addresses these challenges through digital period-based
attendance, local browser storage, synchronization when connectivity
returns, and centralized school administration.
Key Features
- Period-based attendance: Record each student's status for an
  individual scheduled lesson: Present, Absent, Late, or Excused.
- Offline-first attendance: Save attendance locally in the browser
  when the network is unavailable and synchronize pending records when
  connectivity returns.
- AI-assisted classroom counting: Use a classroom photo to
  estimate the number of visible people with an in-browser
  object-detection model. Teachers can review and adjust the displayed
  boxes.
- Automatic timetable generation: Generate weekly schedules using
  Google OR-Tools CP-SAT constraint solving, considering teacher
  availability, subject assignments, protected breaks, and
  teacher/class conflicts.
- Role-based dashboards: Provide separate interfaces and
  permissions for Principals and Teachers.
- Attendance reports: Filter records by date range, class, and
  section; review student attendance percentages; print or export CSV
  reports.
- Attendance correction and audit history: Allow authorized
  principal corrections with a recorded reason.
- School announcements: Send announcements to all teachers or
  selected teachers, with unread indicators and message history.
Technology Stack
  Area                                Technologies
  Frontend                            React 19, Vite 6, JSX, Tailwind CSS
4, React Router

  Backend                             Node.js, Express.js, REST APIs

  Validation and authentication       Zod, bcryptjs, jose (JWT)

  Server-side persistence             JSON file storage with a write-lock
mechanism

  Browser-side storage                IndexedDB, Dexie.js

  API data management                 TanStack Query

  Classroom people counting           MediaPipe Tasks Vision,
EfficientDet-Lite0 INT8
Timetable scheduling                Python, Google OR-Tools CP-SAT
System Architecture
The application separates the user interface, API layer, and
timetable-generation logic:
1. React frontend: Provides the Principal and Teacher dashboards
   and communicates with the backend through REST APIs.
2. Node.js and Express backend: Handles authentication,
   authorization, validation, school data, attendance, reports,
   announcements, and synchronization requests.
3. Python timetable service: Performs timetable constraint solving.
   The backend invokes the Python scheduler as a subprocess, passes
   input data in JSON, and receives the generated result.
4. Server persistence: Stores application data in JSON files. A
   write-lock mechanism is used to reduce the risk of concurrent
   writes.
5. Browser storage: Uses IndexedDB through Dexie.js to keep cached
   school data and attendance records waiting to be synchronized.
```mermaid
flowchart TD
    A[React Frontend] -->|REST API requests| B[Node.js / Express Backend]
    A --> C[IndexedDB with Dexie.js]
    B --> D[JSON File Storage]
    B -->|JSON input / output| E[Python Timetable Service]
    E --> F[Google OR-Tools CP-SAT]
    A --> G[MediaPipe / EfficientDet-Lite0]
```
Offline Attendance and Synchronization
ShikshaSetu is designed to handle attendance entry during temporary
network interruptions.
1. Initial online load: The application loads the school
   information required by the teacher, such as student lists, class
   information, and timetable data.
2. Local storage: Dexie.js stores cached information and attendance
   records that are waiting to be synchronized in browser IndexedDB.
3. Offline entry: If the connection is lost, the teacher can
   continue recording attendance using the locally available data.
4. Automatic synchronization: When connectivity returns, the
   application sends pending attendance records to the backend API.
5. Duplicate protection: Each operation carries a unique operation
   ID. The backend checks whether that ID has already been processed
   before handling the request.
6. Queue cleanup and retry: Successfully synchronized records are
   removed from the pending queue; failed records can be retried.
Note: Offline use depends on the required application assets and
school data having been loaded or cached previously on that device.
Unique operation IDs support duplicate detection; they should not be
interpreted as a guarantee of exactly-once network delivery.

User Roles
Principal (Admin)
- Manage student records, teacher accounts, classes, and sections.
- Assign class leads and substitute teachers.
- Create and generate weekly timetables.
- Review and correct attendance records.
- View, filter, print, and export attendance reports.
- Publish announcements to all teachers or selected teachers.
Teacher
- View assigned classes and scheduled periods.
- Access substitute classes when assigned.
- Record Present, Absent, Late, or Excused attendance.
- Submit attendance online or save it locally while offline.
- View synchronization status and school announcements.
- Use classroom photo counting as an aid to headcounts.
Project Structure
The codebase is organized into separate frontend, backend, and
timetable-service responsibilities. Exact directory names may vary by
repository version.
ShikshaSetu/
├── frontend/             # React + Vite application
├── backend/              # Node.js + Express REST API
├── timetable-service/    # Python timetable scheduler
├── README.md
└── ...
Getting Started
Prerequisites
Install the following before running the project:
- Node.js and npm
- Python 3
- pip
- A modern browser that supports IndexedDB
1. Clone the repository
git clone <YOUR_REPOSITORY_URL>
cd ShikshaSetu
2. Install frontend dependencies
cd frontend
npm install
Create or configure the frontend environment file using the variable
names expected by the frontend source code. Set the backend API base URL
to the address where your Express server is running.

Start the frontend development server:
npm run dev
3. Install backend dependencies
Open a second terminal:
cd backend
npm install
Configure the backend environment variables required by the project,
including authentication secrets, allowed frontend origin (if
applicable), and storage or scheduler paths. Use the repository's
environment example or configuration files as the source of truth; do
not commit real secrets.

Start the backend using the development script defined in its
package.json:
npm run dev
If the repository uses a different script name, use the matching script
listed in package.json.
4. Install Python scheduler dependencies
Install the Python packages specified by the timetable service. If the
service includes a requirements.txt file, run:
pip install -r requirements.txt
The Express backend invokes the Python timetable service when timetable
generation is requested. Make sure the configured Python executable and
scheduler script paths are valid.
5. Open the application
Open the local frontend URL printed by Vite in your browser. Ensure the
frontend API base URL points to the running Express backend.
Setup note: The exact environment variable names, directory names,
and npm scripts must match the current repository. Check the project's
.env.example files and package.json scripts before running the
application.

Testing
The project presentation reports 25 passing automated tests across 8
test suites. The reported coverage includes:
- Attendance validation and period isolation
- Offline synchronization and duplicate operation handling
- Teacher permission boundaries and substitute assignments
- JSON concurrent-write handling
- OR-Tools timetable conflict handling
- Form and schema validation
- Attendance sessions and related application logic
Run the test command defined in the relevant package.json or test
configuration. The exact command may differ between repository versions.

Real-world classroom photo-counting accuracy and performance on low-end
devices require further field evaluation.
Limitations and Future Scope
- Conduct field testing on real school devices and network conditions.
- Evaluate photo-counting accuracy in crowded, occluded, and low-light
  classrooms.
- Improve performance on low-end hardware.
- Explore privacy-safe individual recognition only with appropriate
  safeguards and consent.
- Consider migrating from JSON file storage to PostgreSQL for larger,
  multi-school deployments.
Project Team
  Team Member           Role                                 Roll
  Soumi Maiti           Frontend and UI/UX Developer           17
Pabitra Ranjan Hota   Backend and AI/Logic Engineer          19
Argho Ghosh           DevOps and Full-Stack Integrator       02
License
No license information was specified in the project materials. Add a
license file and update this section if the project is intended for
public reuse.
