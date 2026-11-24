# Windows Chrome Bridge
An MCP server that lets WSL agents drive native Windows Chrome.

## Never
- Never run live tests, or manage.py install, stop, rollback or uninstall, on the normal install. It may be in daily use.
- Never start or stop the normal install's QA Chrome.

## Commands
- `python3 tests/run.py`: unit tests.
- `python3 tests/run.py --live`: live tests on the test instance (installs it first).
- `WINDOWS_CHROME_BRIDGE_INSTANCE=test python3 manage.py uninstall`: remove the test instance.

## Before you change code
- Read `CONTRIBUTING.md` first.

## Testing
- Test install or startup changes from a new profile and with an upgrade on an existing profile.
- An upgrade test must change `extension/background.js`, not only the version.
- Test lifecycle changes with a real agent exit or SIGTERM, not only a stdin close. Claude Code kills `qa-bridge --mcp` at exit.
- If `--live --display` tests fail with JSONDecodeError or WSL interop errors, check `uptime` and rerun that file alone. It is load, not a product bug.
- The bridge cannot touch `chrome://` pages or native Chrome dialogs. Use Windows UI Automation from PowerShell (InvokePattern on a named Button). It needs no focus.
- Claude Code sends `server/discover` first and never `initialize`. Codex CLI sends only legacy `initialize`. A server that answers -32601 to discover still works.
- Other sessions may hold fixture port 18475. Never kill them. Run live tests from a scratch git worktree with the port changed by `sed`.

## Git and publishing
- Ask the owner before each push, tag or release.
