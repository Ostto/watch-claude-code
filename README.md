# 👀 OpenClaw, Babysit my Claude Code

An [OpenClaw](https://openclaw.ai) skill that monitors Claude Code sessions running in the Claude Desktop app — auto-approves permission prompts, dismisses dialogs, kicks idle sessions, feeds tasks from a plan, and reports status via Telegram.

## What It Does

- 📸 Screenshots the Claude Desktop app every 3 minutes
- ✅ Auto-approves safe operations (file read/write, git, npm, tests)
- 🚨 Escalates dangerous operations (force push, rm -rf, deploy, sudo)
- 🔄 Kicks idle sessions — feeds the next task from your plan
- 📱 Reports 1-2 line status updates to Telegram
- 📝 Tracks state between checks (persisted to disk)
- ⏰ Auto-stops after configurable runtime limit (default: 4 hours)

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw) installed with Telegram configured
- [Peekaboo](https://peekaboo.boo) CLI for macOS screenshots (`brew install steipete/tap/peekaboo`)
- Claude Desktop app running

## Quick Start

1. Copy `SKILL.md` to your OpenClaw skills directory:
   ```bash
   mkdir -p ~/clawd/skills/watch-claude-code
   cp SKILL.md ~/clawd/skills/watch-claude-code/
   ```

2. Tell your OpenClaw agent: **"Watch Claude Code"**

3. Or set up auto-monitoring:
   ```bash
   openclaw cron add \
     --name "claude-code-monitor" \
     --every 3m \
     --announce \
     --channel telegram \
     --model sonnet \
     --message "Follow the watch-claude-code skill. Screenshot Claude Desktop, detect state, take action, report."
   ```

## How It Works

The skill creates a state directory at `~/.claude-code-monitor/` with:
- `window_id` — cached Claude Desktop window ID
- `state.json` — current monitoring state (task index, last states, runtime)
- `plan.md` — optional task checklist to feed Claude Code
- `monitor.log` — activity log for post-session review

## Safety

Auto-approved (safe):
- File operations within project directory
- `git add/commit/status/diff/log`
- `npm install/test/build/lint`
- `tsc`, `eslint`, `prettier`, `jest`, `pytest`

Escalated to user (dangerous):
- `rm -rf`, `git push --force`, `git reset --hard`
- SQL `DROP/DELETE/TRUNCATE`
- `sudo`, `deploy`, `publish`, `release`
- Anything touching secrets, SSH keys, or production

## License

MIT
