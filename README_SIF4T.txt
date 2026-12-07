# SIF4T GLORY — Integrated Web Panels

## Included
- `templates/login.html` — sign in / registration UI
- `templates/dashboard.html` — user dashboard
- `templates/admin.html` — admin dashboard
- `templates/index.html` — existing operations dashboard
- `main.py` — existing aiohttp backend and route registration
- Existing project modules and protocol files

## Run
1. Use Python 3.10+ (the source uses modern typing syntax).
2. Install the dependencies used by the project:
   `pip install aiohttp requests urllib3 pycryptodome google-play-scraper httpx protobuf-decoder`
3. Start with: `python main.py` (add `--wizard` for the old terminal wizard)
4. Open `http://127.0.0.1:8080/` (default admin password: SIF4T - change via ADMIN_PASSWORD)

## Important integration notes
- Backend HTML routes serve the files from `templates/`.
- User authentication routes already present in the backend: `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`, `/api/auth/me`.
- Existing admin routes include login, user listing, credits, coupon creation/listing, notices, stats and history.
- The supplied HTML has calls to additional endpoints not present in this backend (including admin bulk/settings/coupon-delete/logs/squads/user-action and some team/clan actions). Those controls are not guaranteed to work until matching backend handlers are implemented and tested. Do not expose this service publicly until authentication, authorization, CSRF protections and deployment secrets are reviewed.
- Real token/device caches were cleared from this distributable for account privacy. Runtime data will be regenerated as needed.
- Brand text is normalized to SIF4T. The original game protocol/automation logic was not modified.
