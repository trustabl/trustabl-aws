# Changelog

All notable changes to the Trustabl AWS plugin are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`VERSION` now defaults to `latest`** in the scanner, the CodePipeline
  buildspec and the CodeCatalyst workflow, so pipelines pick up new trustabl
  releases automatically. Set `VERSION` to an exact tag (for example `v0.1.18`)
  to pin. Explicit versions work as before, and the download is still
  sha256-verified against the release `checksums.txt`.
- `latest` is resolved through the github.com `releases/latest` redirect instead
  of the GitHub REST API, so busy CI fleets no longer hit the 60-requests-an-hour
  unauthenticated limit. It still skips prereleases. If the redirect fails the
  scanner falls back to the API, and exits 2 with a clear message if both fail.
  The resolved version is logged.

### Removed

- The `engine-bump` workflow: there is no default pin to move any more.

### Added

- Tests for the redirect lookup, the API fallback, the both-fail exit, and that
  the scanner, buildspec and workflow all default to `latest`.

- `REPORT_ONLY=true` for evaluation-guide trials: publishes artifacts without
  gating, but still fails on scanner errors (exit 2). Replaces the documented
  `|| true` workaround, which swallowed dead-scanner failures.
- ASFF export (`scan/to-asff.sh`, `trustabl.asff.json`) and optional
  `SECURITY_HUB=true` import into AWS Security Hub via
  `securityhub:BatchImportFindings`.
- Offline tests for the ASFF converter (`test/test-asff.sh`).


## [0.1.0] — 2026-06-17

### Added

- Initial release: a shared `trustabl` scanner for AWS CI/CD.
- **AWS CodePipeline** support via a CodeBuild `buildspec.yml`.
- **Amazon CodeCatalyst** support via a native workflow action.
- Downloads the upstream `trustabl` release binary (sha256-verified against the
  release `checksums.txt`), scans the source, prints a colored readiness report,
  emits `trustabl.json` + `trustabl.sarif`, and gates the build on
  `RISK_SCORE_THRESHOLD` / `SEVERITY_THRESHOLD`.
