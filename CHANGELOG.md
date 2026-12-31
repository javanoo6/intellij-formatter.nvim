# Changelog

## 0.2.5

- Pin engine `0.0.13` (binds daemon strictly to `127.0.0.1`, moves `--no-daemon` temp dirs into the OS cache dir, and auto-prunes stale extracted engine caches on upgrade).
- Automatically prune superseded managed engine version directories in `stdpath("data")/intellij-formatter/` after installing a newly verified engine version.

## 0.2.4

- Pin engine `0.0.12` (extracts engine and daemon state to the OS cache directory instead of `/tmp`, enables G1GC periodic heap uncommit after 30s idle, and adds 15-minute daemon idle auto-shutdown).

## 0.2.3

- Pin engine `0.0.11` (fixes Markdown blockquote+table PSI locking errors, cancels in-flight daemon work on client disconnect, raises default daemon socket timeout to 300s and heap to `-Xmx1024m`, and adds `--timeout-ms`).
- Report explicit timeout diagnostics (`IntelliJ formatter timed out after <ms>ms`) instead of bare `exit 143`.
- Support per-call `timeout_ms` in `formatter.format(...)`, buffer-local `vim.b[buf].intellij_formatter_timeout_ms`, and `timeout_ms = function(ctx) ... end` in `setup()`, forwarding `--timeout-ms` to the daemon client.

## 0.2.2

- Enable `--optimize-imports` for full-file Python formatting (sorts Python imports; unused-import removal remains unsupported without a Python SDK).
- Pin engine `0.0.10` and clarify Python import sorting and troubleshooting in the README.

## 0.2.1

- Pin engine 0.0.9, which auto-discovers each repository's `.editorconfig` across a shared daemon and uses an isolated temporary project when no `.editorconfig` is present.

## 0.2.0

- Automatically download and verify the engine on the first formatting request.
- Continue queued formatting after installation, including direct Conform calls and format-on-save.
- Share concurrent downloads and serialize engine requests to protect initial runtime setup.
- Preserve newer buffer edits and safely report failed downloads or checksum checks.
- Add a first-install timeout allowance and an `auto_install = false` opt-out.
- Simplify the recommended installation to plugin setup followed by ordinary formatting.

## 0.1.1

- Pin engine 0.0.8, which fixes intermittent Java import cleanup failures during cold startup.
- Allow 30 seconds for initial runtime extraction and JVM startup.
- Apply the configured timeout to direct Conform calls as well as plugin commands.
- Add direct Conform integration coverage.

## 0.1.0

- Initial IntelliJ formatter integration with managed engine installation, EditorConfig,
  Java cleanup, Conform routes, commands, health checks, and optional format-on-save.
