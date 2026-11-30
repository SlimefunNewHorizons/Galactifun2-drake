# CI status (deprecated repository)

Reviewed 2026-11-30.

- The README marks this repository as deprecated and unused in production; it was superseded by `Galaxyfun`.
- `publish.yml` was disabled on 2026-11-30, which stops publishing from every branch. It failed because the blob.build project `Galactifun2-Drake` does not exist, and the build mirror rejects the `main` (1.21) jar through the ABI gate.
- Other workflows were left enabled.
- To re-enable: `gh workflow enable publish.yml -R SlimefunNewHorizons/Galactifun2-drake`.

Org-wide overview: `docs/auditorias/CI_STATUS_ORG_20261130.md` in the private `ai-hub` repository.
