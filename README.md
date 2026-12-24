# Multi-Cloud-APP

Multi-Cloud-APP is meant to let you use the free space of several online storage accounts as one: you hand it a file, and it picks which account keeps it, based on the kind of file and the room left. It is for people whose files are spread over several storage services, and it is not finished: the phone app cannot yet sign you in, connect an account or upload a file.

**Status:** unfinished. The server side of sorting and uploading is written; the Android app has its screens but does not yet work with the server.

## What it does

The server (the part that runs on a computer and does the work):

- Lets a person register and log in with an email and password.
- Sorts an uploaded file into images, documents, videos, audio, archives or other, then sends it to the preferred storage service for that type.
- Moves on to another connected service when the preferred one is more than 85% full or cannot take the file.
- Keeps a record of each file, lists them, hides deleted ones and returns a share link.
- Shows used and free space for each connected service.

The Android app has screens for onboarding, home, storage, files, upload, providers and settings. See [Limits](#limits) for why they do not work end to end yet.

## Which storage services can be connected

| Service | Preferred for | Upload code on the server | Connect through the server | Connect from the app |
|---|---|---|---|---|
| Google Drive | images | yes | no: returns a sign-in link, saves no access | no |
| OneDrive | documents | yes | no: returns a sign-in link, saves no access | no |
| Box | archives | yes | no: returns a sign-in link, saves no access | no |
| Dropbox | other | yes | no: returns a sign-in link, saves no access | no |
| MEGA | videos | yes | tries to sign up a new account (untested) | no |
| pCloud | audio | yes | tries to sign up a new account (untested) | no |

No service has been confirmed to work from start to finish.

## How it works

```mermaid
flowchart LR
    A["File sent to the server"] --> B["Read the file type"]
    B --> C["Pick the preferred service"]
    C --> D{"Room left?"}
    D -->|yes| E["Upload there"]
    D -->|no| F["Try the next connected service"]
    F --> D
    E --> G["Save a record in the database"]
```

The server is written in Python with FastAPI. It keeps users, files and storage figures in PostgreSQL and encrypts stored provider credentials. The routing rules are in `app/services/routing_engine.py`; each service has its own module in `app/services/providers/`.

Storage figures are cached. The router only considers services that have a cached figure, so call `POST /api/storage/refresh-quotas` after connecting one.

## Getting started: the server

You need Python 3.11 (`runtime.txt` pins 3.11.9) and a running PostgreSQL. Redis is only needed to save custom routing rules.

1. Create the database. The names and password match `.env.example`; change the password for anything beyond your own machine.

```bash
psql -U postgres -c "CREATE USER bbg WITH PASSWORD 'bbg';"
psql -U postgres -c "CREATE DATABASE bbgcloud OWNER bbg;"
```

2. Install, from the repository folder.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

3. Copy `.env.example` to `.env`, then set `SECRET_KEY` and `ENCRYPTION_KEY` to two values made like this.

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

4. Start the server. It creates its tables on startup.

```bash
uvicorn app.main:app --reload
```

`http://localhost:8000/api/health` should answer with `"status": "ok"`. The list of routes is at `http://localhost:8000/api/docs`. The "Authorize" button on that page does not work, so send the token yourself:

```bash
curl -X POST http://localhost:8000/api/auth/register -H "Content-Type: application/json" -d '{"email":"you@example.com","password":"a-test-password"}'
curl http://localhost:8000/api/storage/dashboard -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

To try an upload you need a connected service, which today means MEGA or pCloud: `POST /api/onboarding/create-accounts` (provider names in lower case), then `POST /api/storage/refresh-quotas`, then `POST /api/files/upload`. The first call registers a real account with that service using the email and password you send, and for pCloud accepts its terms for you. This path has not been tested.

## Getting started: the Android app

You need Android Studio with JDK 17, and a phone or emulator on Android 8.0 (API 26) or newer.

1. In `android/app/build.gradle.kts`, change `BASE_URL` to the address of your own server, ending in `/api/`. The app refuses plain `http`, so it must be an `https` address.
2. Open the `android/` folder in Android Studio. The Gradle wrapper scripts are not in the repository, so let Android Studio set Gradle up (the project asks for Gradle 8.7).
3. Run the `app` configuration.

The Android build has not been checked. I run my own backend; the address in the code is not offered as a public service.

## Configuration

Set in `.env` in the folder you start the server from.

| Variable | Purpose | Required |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection | yes (default fits the steps above) |
| `SECRET_KEY` | Signs login tokens | yes, change the default |
| `ENCRYPTION_KEY` | Encrypts stored provider credentials | yes, change the default |
| `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS` | Login lifetime | no |
| `REDIS_URL` | Stores custom routing rules | no |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` | Google sign-in and consent link | only for Google |
| `ONEDRIVE_CLIENT_ID`, `ONEDRIVE_REDIRECT_URI` | OneDrive consent link | only for OneDrive |
| `BOX_CLIENT_ID` | Box consent link | only for Box |
| `DROPBOX_APP_KEY` | Dropbox consent link | only for Dropbox |
| `CORS_ORIGINS` | Web origins allowed to call the server | no |

## Project structure

```
app/
  routes/       web API: auth, onboarding, files, storage, providers, routing
  services/     routing engine, storage figures, one module per provider
  models/       database tables
  core/         settings, database, security
android/        Kotlin and Jetpack Compose app
tests/          server tests
alembic/        migration setup (no migrations yet)
```

## Tests

```bash
pytest
```

The server tests cover registration and login, password and token handling, file type detection, and the provider and storage routes, using a local SQLite file. On 25 December 2026, 25 of the 26 tests passed. The one that fails, in `tests/test_storage.py`, still expects older field names. Android unit tests are in `android/app/src/test/`; they have not been run.

## Limits

Why the app does not work with the server yet:

- There is no sign-in screen, and the app never registers or logs in, so requests that need an account are rejected.
- The sign-up screens do not pass your email, password or chosen services on to the account creation step.
- The app sends service names in capitals, while the server expects lower case.
- The "Connect" button sends its request in a form the server does not accept.
- The app and server disagree on the shape of upload results, the file list and routing rules.
- "Export File List as CSV" does nothing, and "Delete Account" only signs you out.

On the server:

- Google Drive, OneDrive, Box and Dropbox have no step that saves a person's access, so they cannot be used.
- Saved routing rules are not used when choosing a service.
- "Move" only records a pending job; no file is moved.
- Deleting a file hides it in the app's records; the copy at the storage service stays.
- For Google Drive and OneDrive the share link is the file's ordinary web address, which may open only for its owner.
- A disconnected service can still be picked from its cached figure, and the upload then fails.
- Box files over 250 MB are never routed to Box. MEGA capacity is assumed to be 20 GB.
