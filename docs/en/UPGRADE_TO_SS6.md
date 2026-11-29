# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: `silverstripe/framework` is now `^6.0`. Support for `^4.0 || ^5.0` is dropped. Stay on the previous module release for SS4/SS5 projects.

## `MoveFiles` task (`src/MoveFiles.php`)

### Base class

⚠️ BREAKING CHANGE: `MoveFiles` now extends `SilverStripe\Dev\BuildTask` instead of `SilverStripe\Dev\Tasks\MigrateFileTask`, which no longer exists in SS6.

If you subclass `MoveFiles` or reference `MigrateFileTask` behaviour, update your code accordingly.

### Task API changes

⚠️ BREAKING CHANGE: Update any subclass or config that touches these members:

| Before | After |
| --- | --- |
| `public function run($request)` | `protected function execute(InputInterface $input, PolyOutput $output): int` |
| `private static $segment = 'MoveFiles'` | `private static $commandName = 'MoveFiles'` |
| `protected $enabled = true` | `private static bool $is_enabled = true` |
| `protected $title` | `protected string $title` (typed) |
| `protected $description` | `protected static string $description` (static and typed) |

- `execute()` returns `Command::SUCCESS`. Return an appropriate `Command::*` code from overrides.
- Update any bookmarks, cron jobs or scripts that call the task by its old `dev/tasks/MoveFiles` URL. In SS6 run it via the CLI (e.g. `sake tasks:MoveFiles`) using the new command name.

### Removed behaviour

⚠️ BREAKING CHANGE: `parent::run()` and the `defaultSubtasks` list are removed. The task no longer runs the following SS3 file-migration subtasks after copying:

- `move-files`
- `migrate-folders`
- `generate-cms-thumbnails`
- `fix-folder-permissions`
- `fix-secureassets`
- `normalise-access`

The task now only copies the folder and registers files in the database.

**🚨 CRITICAL REVIEW REQUIRED: Folder permissions, secure assets and access normalisation are no longer fixed automatically after the copy. Check that copied files have correct permissions and visibility, and that CMS thumbnails are generated as needed.**

### Error handling

⚠️ BREAKING CHANGE: `reset()` now throws a `RuntimeException('ERROR: Could not reset files')` instead of calling `user_error(..., E_USER_ERROR)` when the target path still exists after deletion. Catch the exception if you call `reset()` from your own code.

### Shell copy hardening

When `use_exec_for_copy` is enabled, the `cp` command now wraps the source and `ASSETS_PATH` in `escapeshellarg()`. This is a security fix. Paths containing spaces or special characters now work.

## Items requiring manual follow-up

**🚨 CRITICAL REVIEW REQUIRED: The upgrade is incomplete. Verify on a live SS6 site that the `ASSETS_PATH` constant is still defined and correct, and that `Folder::find_or_make()` and `setFromLocalFile()` behave as before.** The upgrade notes in `docs/en/FINAL_REVIEW.md` flag these as unverified.

**🚨 CRITICAL REVIEW REQUIRED: The task still outputs progress via `DB::alteration_message()`. The new `$input` and `$output` (`PolyOutput`) parameters are not used, so output may not appear correctly in the SS6 CLI. Migrate to `$output->writeln()`.**

**🚨 RISKY: With `use_exec_for_copy` enabled, the `cp` call copies into `ASSETS_PATH` and ignores the `$dest` argument. Confirm this gives the expected target folder.**

**🚨 RISKY: `$commandName` is declared without a type (`private static $commandName`). Add `string` if static analysis or the framework complains.**

## Housekeeping

- `.agents/` is added to `.gitignore`.
- `docs/en/FINAL_REVIEW.md` is added with the upgrade review notes.
