# Final review

## Fixed
- src/MoveFiles.php: `MigrateFileTask` no longer exists in SS6; now extends `BuildTask` with `execute(InputInterface, PolyOutput): int`, `$is_enabled`, static `$description`, `$commandName` (replaces `$segment`/`$enabled`/`run($request)`).
- src/MoveFiles.php: removed `parent::run()` call and legacy `defaultSubtasks` (SS3 file migration subtasks, no longer exist).
- src/MoveFiles.php: `exec('cp ...')` arguments now wrapped in `escapeshellarg`.

## ⚠️ Upgrade work still to do
- src/MoveFiles.php: `ASSETS_PATH` constant and `Folder::find_or_make` / `setFromLocalFile` usage should be verified on a live SS6 site.
