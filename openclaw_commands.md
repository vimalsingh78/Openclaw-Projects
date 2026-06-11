Here’s a quick cheat‑sheet of the most useful **OpenClaw CLI commands** you’ll reach for on a regular basis. All commands are run from a terminal (PowerShell / cmd / bash) inside your workspace (`C:\Users\vimal\.openclaw\workspace` by default).

---

## 1️⃣ Core “status” & diagnostics

| Command | What it does |
|--------|--------------|
| `openclaw status` | Shows Gateway health, connected channels, current model/provider, recent‑session summary. |
| `openclaw doctor --fix` | Runs an automatic health‑check and repairs common config, service, or plugin issues. |
| `openclaw logs` | Tail the Gateway logs (add `--follow` to stream). |
| `openclaw health` | Detailed health report (disk, network, firewall, etc.). |

---

## 2️⃣ Configuration (non‑interactive)

| Command | What it does |
|--------|--------------|
| `openclaw config get <dot.path>` | Retrieve a single config value (e.g. `openclaw config get webSearch.provider`). |
| `openclaw config set <dot.path> <value>` | Set a value (e.g. `openclaw config set plugins.entries.tavily.config.webSearch.apiKey "tvly‑dev‑…"`). |
| `openclaw config patch --stdin` | Pipe a JSON5 fragment to merge into the config. |
| `openclaw config validate` | Validate the whole config against the schema (no side‑effects). |
| `openclaw config file` | Prints the absolute path to the active config file (`openclaw.json`). |
| `openclaw config schema` | Dump the JSON schema for the config (useful when editing manually). |

---

## 3️⃣ Plugins & extensions

| Command | What it does |
|--------|--------------|
| `openclaw plugins list` | List all discovered plugins (enabled / disabled). |
| `openclaw plugins enable <id>` | Enable a bundled plugin (e.g. `openclaw plugins enable tavily`). |
| `openclaw plugins disable <id>` | Disable a plugin. |
| `openclaw plugins inspect <id>` | Show detailed info (status, version, capabilities). |
| `openclaw plugins install <source>` | Install a plugin from npm, a git URL, or a local path. |
| `openclaw plugins update` | Update all installed plugins. |

---

## 4️⃣ Web‑search / inference utilities

| Command | What it does |
|--------|--------------|
| `openclaw infer web providers` | List all search providers and whether they’re configured/selected. |
| `openclaw infer web search --provider <id> --query "<text>" --limit N --json` | Run a one‑off search with a specific provider (Tavily, DuckDuckGo, Perplexity, etc.). |
| `openclaw infer web fetch --url <URL>` | Fetch a page and extract readable markdown/text. |
| `openclaw infer web search --query "<text>"` | Uses the **default** provider (set via `webSearch.provider`). |
| `openclaw infer web search --help` | See all options (limit, json output, etc.). |

---

## 5️⃣ Agent runs (single turn)

| Command | What it does |
|--------|--------------|
| `openclaw agent --to <channel> --message "Hello" --deliver` | Run one agent turn and send the reply to a messaging channel (Telegram, Signal, etc.). |
| `openclaw agents list` | List isolated agents (workspaces, routing, auth). |
| `openclaw agents delete <id>` | Remove an isolated agent workspace. |
| `openclaw agent --help` | Full help for the `agent` command. |

---

## 6️⃣ Sessions & history

| Command | What it does |
|--------|--------------|
| `openclaw sessions list` | Show all stored conversation sessions (ids, timestamps). |
| `openclaw sessions history --session <id> --limit 20` | Dump recent messages (including tool calls). |
| `openclaw sessions send --session <id> --message "…" ` | Push a message into a specific session. |
| `openclaw sessions delete <id>` | Remove a session permanently. |

---

## 7️⃣ Cron jobs & reminders

| Command | What it does |
|--------|--------------|
| `openclaw cron list` | Show all scheduled jobs (system events, isolated agents, etc.). |
| `openclaw cron add --name "Tavily news" --schedule '{"kind":"every","everyMs":3600000}' --payload '{"kind":"agentTurn","message":"search latest AI news"}' --sessionTarget isolated` | Create a recurring background task. |
| `openclaw cron run <jobId>` | Trigger a job immediately. |
| `openclaw cron remove <jobId>` | Delete a scheduled job. |
| `openclaw cron status` | Show the scheduler’s health. |

---

## 8️⃣ Tasks & flows (durable background work)

| Command | What it does |
|--------|--------------|
| `openclaw tasks list` | List all durable TaskFlow jobs. |
| `openclaw tasks inspect <taskId>` | View details, state, child tasks. |
| `openclaw tasks cancel <taskId>` | Abort a running flow. |
| `openclaw taskflow run <yaml|json>` | Execute a complex multi‑step workflow. |

---

## 9️⃣ Gateway control

| Command | What it does |
|--------|--------------|
| `openclaw gateway start` | Launch the Gateway service (if not already running). |
| `openclaw gateway restart` | Restart to pick up config changes (e.g., after enabling a plugin). |
| `openclaw gateway stop` | Shut down the Gateway. |
| `openclaw gateway status` | Quick health check for the Gateway process. |

---

## 🔟 Miscellaneous useful commands

| Command | What it does |
|--------|--------------|
| `openclaw backup create` | Snapshot the entire OpenClaw state (config + sessions). |
| `openclaw backup restore <file>` | Restore from a backup. |
| `openclaw docs search <term>` | Search the local OpenClaw documentation. |
| `openclaw config schema > openclaw-schema.json` | Export the JSON schema for external editors/IDE validation. |
| `openclaw update` | Pull the latest OpenClaw binaries / plugins. |
| `openclaw version` | Print the current OpenClaw version. |

---

### Quick “starter” script (copy‑paste)

```powershell
# Enable Tavily (once)
openclaw plugins enable tavily
# Set your API key (replace with the real key)
openclaw config set plugins.entries.tavily.config.webSearch.apiKey "tvly‑dev‑YOURKEY"
# Make Tavily the default search provider
openclaw config set webSearch.provider tavily
# Reload the gateway so the change takes effect
openclaw gateway restart
# Verify
openclaw infer web providers
openclaw infer web search --query "latest AI news today" --limit 3 --json
```

---

Feel free to ask if you need deeper details on any command or want a custom one‑liner for a specific workflow!