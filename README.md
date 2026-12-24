# Ace

Ace is a local project dashboard built with React, an Express API, SQLite, and a Go process helper called Marshal. It stores project metadata, provides controls for opening, launching, and stopping projects, and displays process logs and uploaded images. The UI also includes archive views; current limitations are listed below.

## Related tools

- [Harbinger](https://github.com/Abiral-Karmacharya/Harbinger) scans local TCP listeners and applies process actions after policy evaluation.
- [Jester](https://github.com/Abiral-Karmacharya/Jester) evaluates Lua port policies for Harbinger and exchanges results with Ace's `/api/lua` endpoint.
  Harbinger and Jester share a TOML configuration maintained in Harbinger. Ace does not read that file. Its current stop handler attempts to launch Harbinger using an installation-specific absolute path, so this integration is not portable without further changes.

## Requirements

- Linux for the complete workflow, including Marshal's process-group signaling and Harbinger/Jester's `/proc` inspection.
- Node.js 22.12 or newer and npm, based on the checked dependency engine requirements. `better-sqlite3` is a native dependency and may need a compiler toolchain if a suitable prebuilt binary is unavailable.
- Go 1.27.0 or newer for Marshal, as declared in [node/marshal/go.mod](node/marshal/go.mod).
- The runtime for each project you launch. Marshal implements Python (`python3`), Node (`nodemon`), Go (`go run`), Bash, and React/Vite launches. Node launches require `nodemon` on `PATH`; it is not declared in Ace's dependencies.
- `code` or `zeditor` and a desktop session for the corresponding editor-opening actions.
  There is no all-in-one installer or service definition. The API, Marshal, and frontend run as separate processes.

## Installation and build

````sh
git clone https://github.com/Abiral-Karmacharya/Ace.git ace
cd ace
npm --prefix node ci
npm --prefix react ci
Build Marshal from its module directory:
```sh
cd node/marshal
go build -o marshal .
mkdir -p logs
Marshal writes its own logs to `/var/log/ace/marshal/` and project output to `logs/` relative to its working directory. Before starting it, create the system log directory and give the intended runtime account permission to write there. For a single-user development setup:
```sh
sudo install -d -m 0750 -o "$(id -un)" -g "$(id -gn)" /var/log/ace/marshal
./marshal
Run Marshal from `node/marshal` so Ace can locate its project logs. It listens on `127.0.0.1:9000`; that address and its log paths are currently fixed in source.
In another terminal, start the API from `ace/node`:
```sh
mkdir -p uploads
PORT=3178 node app.js
The API defaults to `3179`. Port `3178` is used here because the frontend's image and log-stream URLs and Harbinger's example configuration use it. `node/.env` can also set `PORT`. There is no `npm start` script; `npm test` launches `nodemon app.js` rather than a test suite.
The database module creates tables from [node/db/ace.sql](node/db/ace.sql) in `node/db/ace.db`. A fresh database has no theme rows, and project creation rejects unknown themes. To seed the choices currently offered by the UI, run from `ace/node`:
````
