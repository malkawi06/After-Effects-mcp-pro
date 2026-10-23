# Contributing

Thanks for helping. Small, focused pull requests are easiest to review.

## Setup

```sh
git clone https://github.com/malkawi06/After-Effects-mcp-pro
cd After-Effects-mcp-pro/server
npm ci
npm run build
npm test
```

The panel (`panel/`) and the host script (`panel/host/host.jsx`) run inside After Effects. Install them with the scripts in `install/`, then restart After Effects.

## Rules

- ExtendScript in `panel/host/host.jsx` is ES3: `var` only, no arrow functions, no `JSON`, no array helpers like `map`.
- Every new check or tool gets a test in `server/test/`.
- Keep tool output short: every token is paid for on every call.
- Never log arguments or project content.
- Outputs are written only inside `Documents/AE-Claude`.
- Note your change in `CHANGELOG.md`.

## Testing in After Effects

The automated tests use stubs. If you change anything that runs inside After Effects, try it there and say which version you used in the pull request.
