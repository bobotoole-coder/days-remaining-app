# Rev2.10 — December 4, 2026

## Scoped repairs
- Merge request attempts by stable ID. An incoming history item can update the matching attempt only when its historyUpdatedAt/outcomeRecordedAt/recordedAt is strictly newer. Preserve old-only fields and an omitted snapshot. Equal or older edits cannot downgrade a newer outcome. Undated differing history is not silently authoritative.
- Display a denial without a valid personal revisit date as timer not set, with an em dash instead of NaN. Such records stay Denied, nonselectable and not due. No default timer or availability is invented.
- Preserve all previous release files and storage keys. No selection gates, scores, ownership countdown semantics, database integration or outreach behavior changed.

## Verification
Tested the actual application in isolated Chromium against a private user-provided full backup and reconciled output: baseline then update, same-ID outcomes, repeat import, reload, same-file/profile close/reopen, JSON re-export and clean-profile restoration; entries/settings/ledgers compare exactly. Synthetic tests cover outcome replacement without duplicate attempts, retained snapshots, stale update resistance and untimed-denial selection/display. Private data and browser profiles are excluded from the repository.

## Migration
Use the latest full JSON, not a CSV. Keep the current app/backup intact as rollback. Download/open this release, import the reconciled full JSON, check import totals, then make a new Backup JSON. File path and Chrome profile affect local storage; browser tests do not claim migration in the operator’s browser.

## Data invariant
A request ID identifies one submitted attempt; its outcome is mutable with evidence. A new outcome must not become a second submission. The app must retain request snapshots and historical attempts. Company records, cleanup receipts and evaluation ledgers are separate structures.
