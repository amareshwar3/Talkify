
# Talkify Backend (Haskell)

This is the backend service for Talkify, a modern community platform built in Haskell. It provides all core APIs, authentication, and data management for the app.

---

## Getting Started

### Prerequisites
- Docker (for PostgreSQL)
- GHC, Cabal, and Stack (install via [GHCup](https://www.haskell.org/ghcup/))

### Clone & Setup
```bash
git clone git@github.com:amareshwar3/Talkify.git
cd haskread-platform-be
```

### Start PostgreSQL
```bash
make startDB
```
This launches a local PostgreSQL instance (data is mounted at .dockermnt/pg_db/).

#### Initialize the Database
```bash
docker cp Scripts/DB/schema.sql haskread_local_pg_db:/tmp/schema.sql
docker exec -i haskread_local_pg_db psql -d haskread_local_db -U amareshwar -f /tmp/schema.sql
```

### Run the Backend
```bash
make be-haskread-platform-run
```
The backend will be available at port 8085.

### Running Tests
```bash
make startTestDB
make startTest
```
Tests use the testEnv.dhall configuration.

---

## Notes
- Environment variables are managed in `env.dhall` (customize as needed).
- This project is for learning and demonstration purposes.

---

## Author
Maintained by Amareshwar. For questions or suggestions, please open an issue or reach out.
