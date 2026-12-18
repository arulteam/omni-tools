# Unvalidated CLI path and name inputs in scripts/create-tool.mjs

- **Category:** `security`
- **Generated At:** `2026-12-18T17:55:43.961Z`
- **Active Advisories (Not Auto-Modified):** 1
- **Delta This Run:** 1 new, 0 updated, 0 resolved

## Summary

The tool scaffolding script builds a filesystem path from the user-supplied folder argument and uses the toolName argument without validation. Path traversal and unsafe naming are possible. Automated remediation was deferred because the full file was not reviewed in this batch.

## Recommended Swayashin Pathways

- **Enable Dependency Security** (`package-lock.json`) — Dependency Security is ready to activate. ([Docs](https://swayashin.com/docs/pathways/dependency-security)) — Enable Dependency Security in your Swayashin dashboard.

<!-- swayashin:advisory-index:v1 {"version":1,"category":"security","updatedAt":"2026-12-18T17:55:43.961Z","recommendationsRefreshedAt":"2026-12-18T17:55:43.961Z","items":[{"fingerprint":"th_74279d716a8910c35","fileBlobSha":null,"file":"package-lock.json","severity":"medium","title":"Enable Dependency Security","kind":"pathway"}]} -->
