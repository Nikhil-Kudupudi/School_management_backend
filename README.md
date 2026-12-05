# School Management Backend

Two small, independent Node.js / Express / MongoDB (Mongoose) REST APIs for a school management app: a **student & marks API** and a **teacher login API**. Early learning project; see [Known limitations](#known-limitations).

## Features
- **School_api** (port `9012`): add students, list all students, list a class, store/update per-student marks (Telugu, English, Maths) and list marks for a class.
- **Teacher_api** (port `9011`): register a teacher (username/password) and a login endpoint.

## Tech stack
| Area | Tech |
|---|---|
| Runtime | Node.js |
| Web framework | Express 4, CORS |
| Database | MongoDB (Atlas) via Mongoose 6 |

## Project structure
```
School_api/            # student + marks API
  app/app.js           # server + DB connection (port 9012)
  app/routes.js
  app/models/          # student.js, studentmarks.js
Teacher_api/           # teacher login API
  app/app.js           # server + DB connection (port 9011)
  app/routes.js
  app/models/Login.js
```

## API
**School_api**

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | List all students |
| POST | `/addStudent` | Add a student (`id`, `classname`, `age`, `studentname`, `phone`, `medium`, `parentname`) |
| GET | `/classinfo/:classname` | Students in a class |
| GET | `/checkstudent/:_id` | Marks record for a student |
| POST | `/addmarks` | Create or update marks (`_id`, `Studentname`, `classname`, `telugu`, `english`, `maths`) |
| GET | `/classmarks/:classname` | Marks for all students in a class |

**Teacher_api**

| Method | Path | Purpose |
|---|---|---|
| POST | `/addteacher` | Create a teacher (`username`, `password`) |
| GET | `/login` | Login check (credentials read from the JSON body) |

## Setup & run
Requires Node.js and a MongoDB instance.
```bash
cd School_api      # or Teacher_api
npm install
node app/app.js    # Teacher_api also supports: npm start
```
Ports (`9012` / `9011`) and the MongoDB connection string are currently hard-coded in each `app/app.js`; edit the connection string there to point at your own database.

## Configuration
No environment variables are read yet. Hard-coded in `app/app.js`: server port and MongoDB URI.

## Known limitations
- The MongoDB connection string (including credentials) is committed in both `app/app.js` files. Those credentials should be rotated and the URI moved to an environment variable.
- Teacher passwords are stored in plain text, and `/login` does not actually verify credentials (it always responds `"true"`). Not suitable for real use.
- No input validation, error handling, tests, or Docker setup. `School_api` has no `start` script and lists unused dependencies (swagger packages).
- `Teacher_api` imports `mongodb` without declaring it as a dependency.

Next steps: environment-based config, hashed passwords + real auth (e.g. JWT), validation, tests.

## License
CC0 1.0 Universal, see [LICENSE](LICENSE).
