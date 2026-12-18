<!-- snipe-anything skill reference -->
# Connection and recovery

| Symptom | What to do |
|---|---|
| No `snipe-anything` tools in the app | `snipe-anything-cli doctor`; if the registration is missing or stale, `snipe-anything-cli setup --client <id> --dry-run`, show the plan, then apply with `--yes` after the user agrees |
| Registration looks right but no tools | Restart or reconnect the app; it reads its config at start-up |
| `snipe-anything-cli` not found from a shell | The program isn't on `PATH`; registrations use its absolute path, so the app may still work |
| The app asks to approve each tool | That's the app's own policy; don't change it without the user |
| A tool says an engine is missing | Follow its remediation (Settings → Engines in the desktop app) |

Setup only ever adds or updates the `snipe-anything` entry. It keeps comments and every other server,
writes a `.snipe-anything.backup` copy of the original file first (never overwriting an older backup),
and puts the original back if the result doesn't read back correctly. `snipe-anything-cli uninstall`
removes only entries and skill files that Snipe Anything itself created.

Command-line fallback when no app is connected: every tool is a subcommand, for example
`snipe-anything-cli triage /path/to/program` or
`snipe-anything-cli core-target-open --json '{"path": "/path/to/program"}'`.
