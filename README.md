# Verge

Verge is a collaborative music app where users create, share, and curate playlists together, with passcode-protected playlist security and Spotify-powered search.

> This is a personal copy of my college final year project, originally built at [Tactakon/Deliverable](https://github.com/Tactakon/Deliverable).

## Features

- **User accounts** — sign up and log in with username, email, and password (Flask-Login)
- **Playlist creation** — create playlists with a name, passcode, and cover image
- **Collaborative playlists** — share a playlist with other users, who can add or remove songs via passcode entry
- **Spotify search** — search Spotify's catalog and add tracks to a playlist's queue
- **Playlist dashboard** — view your most-listened-to, created, and liked mixes


## Tech stack

- **Backend:** Flask, Flask-Login, Flask-SQLAlchemy
- **Music data:** Spotify Web API via [spotipy](https://developer.spotify.com/documentation/web-api)
- **Database:** SQLite (via SQLAlchemy)
- **Deployment:** Fly.io, gunicorn

## Setup

1. Clone the repo and install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create a Spotify app at the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/) to get API credentials.

3. Create a `.env` file in this directory with:

   ```
   SPOTIPY_CLIENT_ID=your_client_id
   SPOTIPY_CLIENT_SECRET=your_client_secret
   SECRET_KEY=your_flask_secret_key
   ```

4. Run the app:

   ```bash
   python3 main.py
   ```

   The app will be available at `http://localhost:5000`.

More detail on the Spotify integration is in [spotify-integration.md](spotify-integration.md).

## Testing

Test suites are included for core functionality:

```bash
python3 -m pytest test_search_functions.py testingplaylistfunctions.py UserCreationTesting.py UserPlaylistQueryTesting.py
```

## Deployment

Deployed via Fly.io (`fly.toml`, `Procfile`). See [deployment.md](deployment.md) for current deployment status and known issues.

## Project docs

- [WalkThrough.md](WalkThrough.md) — how to use the app
- [Milestone.md](Milestone.md) — MVP scope and stretch goals
- [roadmap.md](roadmap.md) — project roadmap
- [srs_doc.md](srs_doc.md) — software requirements specification
- [deployment.md](deployment.md) — deployment notes
- [spotify-integration.md](spotify-integration.md) — Spotify API integration notes
