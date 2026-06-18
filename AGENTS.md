# amazing-app

Minimal internal Node.js stub application. See `README.md` for the development flow.

## Cursor Cloud specific instructions

- This is a placeholder app with no server, UI, or real tests. Development is just `npm install` then `npm run build` (see `README.md`); `npm test` is a no-op echo.
- Node 22 / npm 10 are available and work fine. The CI workflow pins Node 20, but the scripts are version-agnostic.
- `npm start` is currently broken: the `start` script runs `node index.js`, but `index.js` does not exist in the repo, so it exits with `MODULE_NOT_FOUND`. Use `npm run build` to exercise the documented dev flow instead.
