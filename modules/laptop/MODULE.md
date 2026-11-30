# Module: laptop

**Applies when** the repo is worked on from Finn's Windows laptop (the G14) in the Claude desktop app: code edited, built or run there. Distilled from desk-bridge's firmware sessions.

## What setup asks
Nothing beyond confirming it applies; the traps below are the machine's, not the repo's.

## What it adds
- **CLAUDE.md**, a section at the `flow:modules` marker:
  "## Laptop (Windows)
  - **The Claude desktop app is MSIX-packaged**: writes to AppData or HKCU from your shell tools are silently redirected and nothing else sees them. Never install a toolchain or library under AppData. Persistent settings (`setx`, registry) go to me as commands for the app's Terminal panel or a normal terminal, which aren't redirected.
  - **Write edit scripts to a file with the file tool and run that**: through the shell tool's heredocs, a `\0` came out as a real NUL and made git treat a source file as binary, a `\n` became a real newline inside a string literal, and apostrophes broke the quoting twice.
  - **Python's text mode rewrites every line ending of a CRLF file** (`open().read()` folds `\r\n`, and a stray `\r\r\n` into two lines; `write()` puts back `\n`). Read and write bytes, or check `git diff --stat` for a whole-file change before committing."
