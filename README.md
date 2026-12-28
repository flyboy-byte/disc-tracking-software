## ESOF 423 | Project Documentation
__________________________________________________
PROJECT OVERVIEW: 

The purpose of this project is to deliver an improved, all-encompassing disc golf tracker to help users find their frisbees more quickly and view their performance. To start the software, go to the website, create an account, and you will be redirected to the web application. From there, connect your tracked disc to your account on the web app and start playing!

This software includes: Add or remove tracked discs, view flight stats, record throws for better insights, and use tracking functionality to find discs more quickly. 

WANT TO REPORT A BUG OR SUGGEST A FEATURE?
Contact Us: moshernat@hotmail.com, wearewebtastic@gmail.com

USER TESTING SYNTHESIS:
https://docs.google.com/document/d/1xU23ADB9mdpHPeGq8i432nKedHnsL4S46RE8OTLQGqE/edit?usp=sharing
## Layout

| Folder | What's in it |
| --- | --- |
| [`web/`](web) | Next.js web app, database schema and migrations, Bluetooth client, Capacitor Android shell, tests, utility scripts |
| [`server/`](server) | Go API: handlers, generated protobuf code, local runner |
| [`proto/`](proto) | Protobuf schemas, the firmware message definition, code generation scripts |
| [`deploy/`](deploy) | VPS setup script, PM2, Caddy and nginx configs |
| [`docs/`](docs) | [User guide](docs/user-guide.md), [developer guide](docs/developer-guide.md), [error handling](docs/error-handling.md), [links](docs/links.md) |

## Running it

```bash
cd web && npm ci && npm run dev     # web app on http://localhost:3000
cd server && go run ./cmd/api-local # API on http://localhost:8080
```

The web app reads `web/.env.local`. The API reads `server/.env.local`.

## Tech Stack
__________________________________________________

* Frontend | Next.js, TailwindCSS
* Backend & DB | Go, PostgreSQL, Drizzle ORM, NeonDB
* Auth/Proxy | NextAuth.js
* Hardware | Flashed in C with GO server connection, Antenna integrated GPS module SKM52, XIAO RP2040, Disc Golf Driver


