# Maintenance overview

## Checks and publication

Source publication and website deployment are separate. Pushes and pull requests run automated checks without production credentials. Production publication is started manually and defaults to a preview.

The maintainer can run `node scripts/check-project.cjs` to check syntax, local documentation and HTML link targets, chart interactions, Drive sync/browser safety, and scheduling/application regressions in two time zones. With PHP 8.2+ and the required extensions available, the checker also runs server lint and service tests; CI requires these checks even when PHP is unavailable locally. Browser interactions and actual Google Drive authorization and transfers need separate manual verification when affected by a change.

Workflows use specified operating-system and Node.js versions, with actions pinned to commit SHAs. Dependabot proposes updates for maintainer review; updates are not automatically merged.

## Operational information

Account identifiers, server addresses, personal filesystem locations, credential locations, and backup inventories do not belong in public-facing project documentation. Detailed operational notes are maintained privately by the owner.

Keep deployment credentials outside version control. If a credential is compromised, revoke or rotate it at its issuing service; deleting a file alone does not remove historical copies. Investigate unexpected server host-key changes rather than bypassing verification.

The deployment workflow reads account configuration from Actions secrets: `DREAMHOST_HOST`, `DREAMHOST_USER`, `DREAMHOST_WEB_ROOT`, `DREAMHOST_BACKUP_ROOT`, `DREAMHOST_KNOWN_HOSTS`, and `DREAMHOST_SSH_KEY`. Their values must not be committed. The verified host-key record is supplied privately; strict host checking remains enabled. Automatic project checks never receive these secrets.

## Recovery

The unified Drive interface uses /api/drive-sync.php on ordinary visits. Private configuration defaults to disabled and is enabled only after server provisioning. Old preview links remain compatible; they no longer expose a different Drive system. Its service credentials and encrypted database belong outside the served website and are not included in public deployment backups. Follow the [sync activation gates](DRIVE_SYNC.md) before configuration or release; browser-only and simulated-service checks do not establish real OAuth acceptance. Keep private encryption-key recovery separate from source control.

Deployment retains copies of replaced website files and preserves server-only files. This is not a complete site snapshot or a backup of users' financial plans. Obsolete files require a separate review before removal. Backup retention should be reviewed periodically.

For a code rollback, restore the intended source version, run the checks, and publish it manually. Confirm the live site afterward. Record source publication and actual deployment separately in the changelog.

The original development history has a verified private recovery copy. Its location and recovery details are documented privately. That copy is a point-in-time snapshot, not continuous backup.

## Product backlog

The staged [search discoverability work](SEARCH_DISCOVERABILITY.md) records implementation and verification separately from deployment and search-engine indexing.

Completed changes are recorded in the [changelog](../CHANGELOG.md). Current proposals and acceptance results live in [GitHub issues](https://github.com/vibe-coding-milan/am-i-going-broke/issues); older planning documents are historical records, not a parallel backlog. [Issue #54](https://github.com/vibe-coding-milan/am-i-going-broke/issues/54) tracks proposed mobile/desktop preparation, [#55](https://github.com/vibe-coding-milan/am-i-going-broke/issues/55) tracks document cleanup, and [#25](https://github.com/vibe-coding-milan/am-i-going-broke/issues/25) coordinates device/accessibility acceptance. The [cleanup inventory](./CLEANUP.md) records retired project files.
