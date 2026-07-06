# Agent-Controlled Screen Capture (No Account)

Capture screenshots and short recordings from any machine without signing up. Frametap's temporary mode is designed for AI coding agents that need visual proof from sandboxed or remote runs: install the CLI, run a single command, and get a shareable viewer link back.

::: tip No signup required
Temporary mode activates automatically when the CLI is installed but not logged in. Logged-in users keep the normal account workflow.
:::

## How it works

```
Install CLI → Run a capture command → Get a temporary viewer link
```

1. **Install** the Frametap CLI on the machine that should capture.
2. **Run** `frametap screenshot` or `frametap record --duration 30`.
3. If no account is connected, Frametap automatically uses temporary mode and prints a short-lived viewer link.
4. Open the link to review the artifact, or share it with a human.

## Quick start

```bash
# Install the runner
curl -fsSL https://cli.static.frametap.io/install | bash

# Capture a screenshot (no login needed)
frametap screenshot --name "Checkout smoke test"

# Capture a 10-second recording (no login needed)
frametap record --duration 10 --name "Login flow repro"
```

Each command prints a temporary viewer link:

```
No Frametap account is connected, creating a temporary capture...
Capture ready: https://frametap.io/tmp/123?token=ft_tmp_xxxxxxxxxxxxxxxxxxxxxxxx
```

The link opens a public, unlisted viewer page that shows the artifact, a countdown to deletion, and a download button.

## Temporary mode behavior

| Behavior | Temporary mode | Account mode |
| --- | --- | --- |
| Signup required | No | Yes |
| Retention | 1 hour | 7 days (free) or per plan |
| Recording duration | Up to 30 seconds | Per plan limits |
| Screenshots / hour | 10 per temporary runner | Per plan limits |
| Recordings / hour | 5 per temporary runner | Per plan limits |
| Watch-folder uploads | Not supported | Supported |
| File uploads | Not supported | Supported |
| Billing | Free, no credits used | Uses credits |

- Temporary mode supports **screenshots and recordings only**. Watch-folder and file-upload jobs require an account.
- Temporary artifacts are **not billed** and do not consume credits.
- Temporary links **expire after 1 hour** and the underlying media is deleted automatically.
- Logging in later creates a fresh normal identity; temporary runners and documents are not migrated into the account.

## Limits

- **10 screenshots per hour** per temporary runner identity.
- **5 recordings per hour** per temporary runner identity.
- **30 artifacts per hour** per IP as a backup guardrail.
- **30 seconds** maximum recording duration in temporary mode.
- A global kill switch can disable temporary mode on the server side.

When a limit is reached, the CLI prints a message with a link to create a free account for more usage and longer retention.

## Viewer links

Temporary capture links look like:

```text
https://frametap.io/tmp/{id}?token={secret}
```

- The token is unguessable and required to view the artifact.
- The page shows a live countdown until the artifact expires.
- Expired or invalid links show a safe "expired" page and do not reveal any media.
- No manual delete, claim, or copy-link controls in v1.

## Upgrading to an account

Temporary captures are intentionally short-lived. To keep artifacts longer and capture more:

1. Sign up at [frametap.io/signup](https://frametap.io/signup).
2. Enroll your runner: `frametap up --token ft_enrollment_xxxxxxxxxxxxxxxxx`.
3. Continue using `frametap screenshot` and `frametap record` — they now use your account workflow with 7-day (or per-plan) retention.

## Troubleshooting

- **`Temporary capture hourly limit reached`** — wait for the hour window to reset, or create a free account for higher limits.
- **`temporary recordings are limited to 30 seconds`** — pass a `--duration` of 30 or less, or create an account for longer recordings.
- **No viewer link printed** — confirm the daemon started (`frametap status`) and that the runner has an available display (`frametap displays`).
- **`frametap up` after a temporary capture** — enrolling a normal runner switches your machine to the account workflow. If the daemon was already running as a temporary runner, restart it so it reconnects with the new identity.

## Next steps

- [CLI Commands](/cli/commands)
- [Recording Workflow](/cli/recordings)
- [Quick Start (account workflow)](/overview/quick-start)
- [Billing & retention](/platform/billing)
- [Agent Skill](/llms/skill)