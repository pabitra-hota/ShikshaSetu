<p align="center"><img src="docs/banner.svg" alt="Green punched card for ShikshaSetu: school attendance that works offline" width="640"></p>

<p align="center">
  <a href="https://shikshasetu-swart.vercel.app">Live demo</a> |
  <a href="#run-it-locally">Run it locally</a> |
  <a href="#limits">Limits</a> |
  <a href="LICENSE">MIT license</a>
</p>

ShikshaSetu is an attendance app for schools where the internet drops often. A teacher can mark a class with no connection. The marks are saved on the device and upload by themselves when the connection returns.

![ShikshaSetu home page](docs/preview.png)

## Try the demo

Open the [login page](https://shikshasetu-swart.vercel.app/login), pick a name under "Demo Quick-Fill Accounts" and press "Access Classroom". The school, staff and students are fictional.

## What it does

- Teachers mark each student present, absent, late or excused for a scheduled period.
- A classroom photo can suggest who is present. Face matching runs in the browser, and the teacher confirms every mark.
- The principal manages classes, students, staff and the weekly timetable, and can assign a substitute for one date.
- A correction to a saved mark needs a reason, and the old value stays in a log.
- Reports can be filtered by date, class and section.
- The app installs on a phone or computer like a normal app (it is a PWA).

## Offline work

1. Sign in once while online so the device can save the class list and timetable.
2. Mark attendance as usual. With no connection, marks go into a queue in the browser (IndexedDB, through Dexie).
3. When the connection returns, the queue is sent to `/api/sync`. Every item has its own operation ID, so a retry does not create a second record.

The Sync page shows what is still waiting on the device.

## Run it locally

You need Node.js 20 or newer.

```bash
git clone https://github.com/pabitra-hota/ShikshaSetu.git
cd ShikshaSetu
npm install
cp .env.example .env
npx prisma db push
npm run db:seed
npm run dev
```

Open http://localhost:5173. The API runs on port 4000. Set your own `JWT_SECRET` in `.env` before you put it online.

| Command | What it does |
|---|---|
| `npm test` | Runs the 22 tests |
| `npm run build` | Builds the frontend into `dist/` |
| `npm start` | Serves the built frontend and the API together |
| `npm run db:seed-school-routine` | Adds a full demo timetable |

## Project layout

```text
client/    React 19 app (Vite, Tailwind CSS, TanStack Query)
server/    Express API, one file per resource in server/routes
prisma/    SQLite schema and seed scripts
api/       Entry point for Vercel
tests/     Node test suites
```

## Limits

- The live demo keeps its database in temporary storage, so changes there can vanish at any time. A real school needs a server with a permanent disk.
- Face matching has not been measured in real classrooms. Treat it as a suggestion.
- Face data of children is sensitive. Get consent from parents before you use the photo feature with real students.
- The demo password is public. Remove the seeded accounts before real use.

## Contributors

- [Pabitra Ranjan Hota](https://github.com/pabitra-hota)
- [Argho Ghosh](https://github.com/ankur-argho)
- [Soumi Maiti](https://github.com/Soumimaiti2006)

## License

[MIT](LICENSE). The face models in `client/public/models` come from [face-api](https://github.com/vladmandic/face-api) and keep their own license.
