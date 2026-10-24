# CobStash Planning

CobStash is planned to be a full-stack application with three main parts:

1. COBOL Backend
2. TypeScript API
3. React + TypeScript Frontend

Docker integration through `docker compose` is also planned for this project in
the far future.

### Plans for Backend

The basic idea for the backend (and main gimmick for the project) 
is that it's actually a GnuCOBOL app that reads from an 
`ORGANIZATION INDEXED` file _(i.e., a file with records identified by a primary key of some sort)_
as opposed to integrating with and connecting to a database like MySQL or
PostgreSQL. The backend reads input from the API via command-line arguments,
performs an operation on the indexed file, and sends output to `stdout`.

#### Backend Checklist

- [x] Read formatted input from CLI Args
- [x] Basic indexed file handling
  - [x] Creating new record from CLI input
  - [x] Reading existing record from CLI input
  - [x] Updating existing record from CLI input
  - [x] Deleting existing record from CLI input
- [x] Output record contents to `stdout`

### Plans for API

The API, written in TypeScript, uses an Express server to listen for HTTP
requests from the frontend and uses them to send requests to the backend,
gets responses from the backend, formats them into JSON, and sends them back to
the frontend.

#### API Checklist

- [x] Runs on port 3000
- [x] Spawns a child process of the backend
- [x] Successfully reads `stdout` of the backend
- [x] Parses backend requests and responses into JSON
- [x] Parses HTTP requests and responses (JSON) into backend requests
- [x] Processes HTTP requests and formats them into valid requests for the backend to read
- [x] Can test endpoints through Postman
  - [x] Receives HTTP requests
  - [x] Can create, read, update, and delete stash records through the HTTP requests


### Plans for Frontend

The frontend of CobStash will be a fully styled React website that interacts
with the backend through the API.

#### Frontend Checklist

_**NB: Full feature checklist will be added to as the frontend is developed.**_

- [ ] Fully styled with SCSS
- [ ] Makes requests to API for stash records via HTTP

### Other Plans

- [ ] Full integration with Docker
  - [ ] Runs with `docker compose`
- [ ] Extensive CI/CD testing