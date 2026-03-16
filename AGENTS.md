# AGENTS.md

## Cursor Cloud specific instructions

### Overview

QQMusicApi is a Node.js (Express) proxy server for QQ Music's APIs. It is a single-service application with no database — all persistence uses local JSON files in `data/`.

### Dependency installation gotcha

The `yarn.lock` contains `resolved` URLs pointing to `registry.npm.taobao.org` which has an **expired SSL certificate**. npm 7+ reads `yarn.lock` and will fail with `CERT_HAS_EXPIRED`. The update script works around this by temporarily renaming `yarn.lock` before running `npm install`. Do **not** delete `yarn.lock` from the repo — just move it aside during install.

### Running the dev server

```
npm start
```

The server listens on port **3300** by default (configurable via `PORT` env var or `bin/config.js`). The default QQ number is `1234567` (configurable via `QQ` env var).

### No lint or test framework

This project does **not** include ESLint, Prettier, or any test framework. There are no `lint` or `test` npm scripts. Validation is done by starting the server and hitting API endpoints.

### Quick smoke test

After starting the server, verify it works with:

```
curl http://localhost:3300/search/hot
```

### Key endpoints for testing

- `/search?key=<query>` — search songs
- `/search/hot` — hot search terms
- `/lyric?songmid=<mid>` — get lyrics
- `/radio/category` — radio categories
- `/top/category` — chart rankings

### Notes

- Some endpoints (song URLs, user operations) require a valid QQ Music VIP cookie set via `POST /user/setCookie`. Basic search/metadata works without authentication.
- The `data/` directory stores blacklists, whitelists, cookies, and usage records as JSON files. These are auto-created as needed.
- The app proxies requests to external QQ Music APIs (`y.qq.com`, `u.y.qq.com`), so internet access is required.
