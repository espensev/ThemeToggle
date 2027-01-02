# Review - Artifact Signing pilot lane + release policy hardening

**Date:** 2026-07-30
**Surface:** working tree on `fix/winget-publish-release-assets` over `b07b2cf` (PR #7), committed in `435d065`
**Context:** pre-commit review while `SevIQ.ThemeToggle 1.5.7` was live on WinGet; standards checked against `AGENTS.md`, `tools/validate-release-workflow.ps1`, and `tools/validate-winget.ps1`
**Verdict:** PASS WITH NOTES (1 medium, 4 low findings; all fixed in cleanup)

## Outcome and lasting effects

- **Cleanup fixes landed (`435d065`):** restored GUI-silent wording in `README.md`, removed the unshipped installer claim from `winget/SevIQ.ThemeToggle.locale.en-US.yaml` (the NSIS installer was dropped from releases in v1.5.6), preserved the trailing newline in `tools/release/refresh-portable-package.ps1`, grouped release-workflow assertions in `tools/validate-release-workflow.ps1`, and moved the internal WinGet announcement instruction out of public Notes in `.github/RELEASE_TEMPLATE.md`.
- **Artifact Signing pilot lane** (Artifact Signing, renamed from Trusted Signing in January 2026): verified `azure/login@v2` and `azure/artifact-signing-action@v1` inputs and `permissions: id-token: write`; lane stays disabled by default (`THEMETOGGLE_ARTIFACT_SIGNING_ENABLED` unset) while keeping the self-signed PFX lane and required `THEMETOGGLE_SIGN_CERT_THUMBPRINT` verification intact. Conservative `@v1` pin kept (revisit `@v2` only if the pilot lane is enabled; `@v2` is v2.0.0, May 2026, the module migration).
- **Release and WinGet invariants:** confirmed portable-ZIP-only hash refresh order (`refresh-portable-package.ps1` → SHA256 → `validate-winget.ps1 -VerifyLocalArtifacts` → manifest snapshot → GitHub Release), tagged-CI PFX/thumbprint guard in `build-and-publish.ps1`, and non-mutating repo template validation.
- **Verification:** `tools/validate-release-workflow.ps1` and `tools/validate-winget.ps1` (including `winget validate --manifest winget`) passed after cleanup; signing secrets confirmed present (set 2026-03-15) and repo variables unset.

## Open Questions

- None blocking (`tools/release/refresh-portable-package.ps1` was tracked in `435d065`).

Full text through 2026-07-30: git show 8d55433509e8d96d511aaaa224bed0f3b4067b01:docs/reviews/review-2026-07-30-artifact-signing-lane.md
