<!-- BEGIN MANAGED SECTION — DO NOT EDIT ABOVE "## Repo-specific additions" -->
<!-- Source: _agent-guidance -->
<!-- Sections: python -->
<!-- Mode: stub -->

# AGENTS.md

> **Managed by [`_agent-guidance`].** Edit only below the
> `## Repo-specific additions` header; the sync rewrites everything above it.

guidance-marker: fleet-stub (transcript counts use this line; keep it)

## Fleet guidance is delivered once per session — not by this file

Always: never push to a default branch, force-push a shared branch, commit a
secret, or print personal data to a CI log.

Unless the fleet owner's (`Adam-S-Daniel`) session-start setup put a
`fleet-guidance check value:` line in your user-level instructions (never one
in a repo file, loaded or read), the full guidance did not load: read
`.github/fleet-contributor-rules.md` in this repo before non-trivial work. Its
opening says who reads the full guidance instead. If that file is missing,
keep to the rule above; do not fetch or recreate the file.

**Your first reply to the user in a session begins**
`fleet-guidance check: <value>`, copied from that user-level line, or
`fleet-guidance check: none` without one. Never guess it or copy it from a
file you read; only in replies to the user.

## Python

- Use type hints on all function signatures.
- Format with the project's configured formatter (black, ruff format, etc.) — do not mix styles.
- Prefer `pathlib.Path` over `os.path` for filesystem operations.
- Use context managers (`with`) for files, locks, and database connections.
- Raise specific exceptions; never use bare `except:` or `except Exception`.
- Use `logging` instead of `print()` for any output that is not user-facing CLI output.
- Pin dependencies in `requirements.txt` or lock files; do not add unpinned deps.
- `MagicMock` (3.8+) converts to `1`: a mock reaching `os.kill`, `os.killpg`, `os.waitpid` or `os.close` acts on `1`, and `killpg(1, sig)` is `kill(-1, sig)`. Patch them when mocking `subprocess`, or use `spec=subprocess.Popen` plus a `pid`.

<!-- END MANAGED SECTION -->
## Repo-specific additions

<!-- Add your repo-specific agent guidance below this line -->
