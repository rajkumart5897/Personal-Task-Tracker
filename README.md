<table>
<tr>
<td align="center" width="100%">
  <img src="docs/readme/banner.svg" width="100%" alt="Personal Task Tracker"><br>
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img alt="HTML5" src="https://img.shields.io/badge/HTML5-1C2840?style=for-the-badge&amp;logo=html5&amp;logoColor=E34F26"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img alt="CSS3" src="https://img.shields.io/badge/CSS3-1C2840?style=for-the-badge&amp;logo=css&amp;logoColor=1572B6"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img alt="Vanilla JS" src="https://img.shields.io/badge/Vanilla_JS-1C2840?style=for-the-badge&amp;logo=javascript&amp;logoColor=F7DF1E"></a>
  <a href="https://docs.python.org/3/"><img alt="Python 3.10+" src="https://img.shields.io/badge/Python_3.10%2B-1C2840?style=for-the-badge&amp;logo=python&amp;logoColor=3776AB"></a>
  <a href="https://flask.palletsprojects.com/"><img alt="Flask" src="https://img.shields.io/badge/Flask-1C2840?style=for-the-badge&amp;logo=flask&amp;logoColor=FFFFFF"></a>
  <a href="https://sqlite.org/docs.html"><img alt="SQLite" src="https://img.shields.io/badge/SQLite-1C2840?style=for-the-badge&amp;logo=sqlite&amp;logoColor=68C5F0"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/MIT-1C2840?style=for-the-badge"></a>
  <br>
<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/intro-mobile.svg">
  <img width="100%" src="docs/readme/intro.svg" alt="A small, self-hosted, multi-user task tracker. Flask backend, SQLite storage, vanilla JavaScript frontend — no build step, no ORM, no frontend framework.">
</picture><br>
  <a href="#screenshots"><img src="docs/readme/nav-screenshots.svg" alt="Screenshots"></a>
  <a href="#quick-start"><img src="docs/readme/nav-quick-start.svg" alt="Quick start"></a>
  <a href="#features"><img src="docs/readme/nav-features.svg" alt="Features"></a>
  <a href="#api"><img src="docs/readme/nav-api.svg" alt="API"></a>
  <a href="#project-structure"><img src="docs/readme/nav-project-structure.svg" alt="Project structure"></a>
  <a href="#license"><img src="docs/readme/nav-license.svg" alt="License"></a>
</td>
</tr>
</table>

<a name="screenshots"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/screenshots-mobile.svg">
  <img width="100%" src="docs/readme/screenshots.svg" alt="Screenshots">
</picture>

<table>
  <tr>
    <td width="50%"><a href="docs/screenshots/login.png"><img src="docs/screenshots/login.png" alt="Login page" /></a></td>
    <td width="50%"><a href="docs/screenshots/home.png"><img src="docs/screenshots/home.png" alt="Dashboard" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Login</sub></td>
    <td align="center"><sub>Dashboard</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/screenshots/account_creation.png"><img src="docs/screenshots/account_creation.png" alt="Account Creation" /></a></td>
    <td width="50%"><a href="docs/screenshots/settings.png"><img src="docs/screenshots/settings.png" alt="Settings page" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>New task</sub></td>
    <td align="center"><sub>Settings</sub></td>
  </tr>
</table>

<a name="what-this-is-and-isnt"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/what-this-is-and-isnt-mobile.svg">
  <img width="100%" src="docs/readme/what-this-is-and-isnt.svg" alt="What this is (and isn&#x27;t)">
</picture>

<a name="highlights"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/highlights-mobile.svg">
  <img width="100%" src="docs/readme/highlights.svg" alt="Highlights">
</picture>

<a name="quick-start"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/quick-start-mobile.svg">
  <img width="100%" src="docs/readme/quick-start.svg" alt="Quick start">
</picture>

<a name="features"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/features-mobile.svg">
  <img width="100%" src="docs/readme/features.svg" alt="Features">
</picture>

<a name="api"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/api-mobile.svg">
  <img width="100%" src="docs/readme/api.svg" alt="API">
</picture>

<a name="project-structure"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/project-structure-mobile.svg">
  <img width="100%" src="docs/readme/project-structure.svg" alt="Project structure">
</picture>

<a name="known-limitations"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/known-limitations-mobile.svg">
  <img width="100%" src="docs/readme/known-limitations.svg" alt="Known limitations">
</picture>

<a name="manual-verification-checklist"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/manual-verification-checklist-mobile.svg">
  <img width="100%" src="docs/readme/manual-verification-checklist.svg" alt="Manual verification checklist">
</picture>

<a name="license"></a>

<picture>
  <source media="(max-width: 680px)" srcset="docs/readme/license-mobile.svg">
  <img width="100%" src="docs/readme/license.svg" alt="License">
</picture>

<details>
<summary>Read as text and copy commands</summary>

A small, self-hosted, multi-user task tracker. Flask backend, SQLite storage, vanilla JavaScript frontend — no build step, no ORM, no frontend framework.

## What this is (and isn't)

This is a **local, single-machine task manager**, built to practice full-stack fundamentals with real attention to backend security — not a hosted product. It's meant to run on your own machine or a trusted private server, for you and anyone else you register an account for.

It is **not** rate-limited against brute-force login attempts, **not** built for public internet exposure without additional hardening, and **not** using an ORM or migrations system — schema changes are handled by a simple one-time migration path in `init_db()`.

## Highlights

- Per-account task isolation — every query is scoped to the logged-in user's ID, verified at the database layer
- Passwords stored only as salted hashes (Werkzeug's `generate_password_hash`, PBKDF2 by default) — never logged, never persisted in plaintext
- CSRF tokens on every state-changing request, compared with `secrets.compare_digest` to avoid timing attacks
- Task content is escaped before it's injected into the DOM — no stored XSS via task titles/descriptions
- CSP, `X-Content-Type-Options`, and `Referrer-Policy` headers set on every response
- JSON import/export, validated through the same path as manual task creation — no "trusted" shortcut for imports

## Quick start

```bash
python3 -m pip install flask
python3 app.py
```

Open `http://127.0.0.1:5000`. A `database.db` file is created automatically on first run.

For sessions that survive a server restart, set a secret key first:

```bash
export TASK_MANAGER_SECRET_KEY="replace-with-a-long-random-value"
python3 app.py
```

## Features

- Create, edit, and delete tasks with a title and optional description
- Set status to `Todo`, `In Progress`, or `Done`
- Register, log in, log out — locally stored password hashes only
- Change password from Settings
- Export all tasks as `tasks.json`, import from a JSON file (capped at 1,000 tasks per import)

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/tasks` | List the logged-in user's tasks |
| `POST` | `/api/tasks` | Create a task |
| `PUT` | `/api/tasks/<id>` | Update one of the user's tasks |
| `DELETE` | `/api/tasks/<id>` | Delete one of the user's tasks |
| `GET` | `/api/tasks/export` | Download tasks as `tasks.json` |
| `POST` | `/api/tasks/import` | Import tasks from a JSON upload |

`title`, `description`, and (on update) a valid `status` are required in the request body. All state-changing requests need the CSRF token issued to the session — sent as `X-CSRF-Token` for API calls, or as a hidden form field for HTML forms.

## Project structure

```
.
├── app.py                 # Flask app, auth, CSRF, and the task API
├── database.db            # SQLite data, created at runtime
├── templates/              # Jinja templates (auth pages, dashboard, settings, legal)
└── static/
    ├── app.js              # Fetch calls + DOM rendering
    └── style.css
```

## Known limitations

- No login rate limiting — repeated password guesses against `/login` aren't throttled
- Minor timing difference between "no such account" and "wrong password" responses on login
- `SESSION_COOKIE_SECURE` isn't set — fine over local HTTP, would need adding before running behind HTTPS
- No automated test suite yet — verification is currently manual (see below)

## Manual verification checklist

Since there's no automated test suite: registration/login/logout, cross-account task isolation, full CRUD, invalid-status handling, password change, and import/export should all be re-checked by hand after backend changes.

## License

MIT

</details>
