# merchant-portal — maintenance and verification

## Audit scope

Snapshot reviewed on 2026-12-16 (master branch). This is a source and repository-structure review, not a production certification.

## Project entry points

- `.vscode`
- `README.md`
- `mock-api`
- `package.json`
- `public`
- `src`

## Open findings and next actions

Angular/mock API app; ensure mock routes disabled outside dev, test tenant access and exact permission rules; run build/tests.

## Verification checklist

- [ ] Inspect the listed project entry points; reproduce the relevant build or static checks in a clean checkout. Do not use production data or credentials.
- [ ] Confirm relevant negative cases, permissions and failure recovery using a disposable environment; record commit SHA and logs.
- [ ] Review tracked sensitive data, credentials, and generated artifacts before distribution; retain original submission/backup evidence until the owner approves removal.
- [ ] Record release acceptance only after verification. No deployment, live changes, or release approval is implied by this document.
