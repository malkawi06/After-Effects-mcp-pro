# Security policy

## Reporting a problem

Please report security issues privately through GitHub: **Security → Report a vulnerability** on this repository. Do not open a public issue.

You will get a reply within 7 days. Fixes are released as a new version with a note in `CHANGELOG.md`.

## Scope

- The bridge between the MCP server and the After Effects panel (localhost HTTP and its token)
- Raw ExtendScript execution and the panel switches that control it
- File writes, downloads (music, fonts) and background renders

The design and known limits are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#security-model).

## Supported versions

Only the latest release gets fixes.
