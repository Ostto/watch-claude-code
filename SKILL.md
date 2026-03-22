---
name: watch-claude-code
description: Monitor Claude Code sessions in the Claude Desktop app. Screenshot, detect permission prompts/dialogs/idle states, take action (approve, dismiss, kick), and report status via Telegram. Use when user says "Watch Claude Code" or "monitor Claude Code".
---

# Watch Claude Code

## Trigger
User says: "Watch Claude Code", "monitor Claude Code", "check Claude Code", "babysit Claude Code"

## Prerequisites
Before first run, verify:
1. **peekaboo** is installed and working: `peekaboo list windows --app Claude`
2. **openclaw** is installed with Telegram channel configured (bot token + chat ID already set)
3. **Claude Desktop app** is open and visible (not minimized)
4. **State directory** exists: `mkdir -p ~/.claude-code-monitor`

## Initial Setup (First Run Only)

### 1. Discover Window ID
```bash
peekaboo list windows --app Claude
```
Pick the largest window (typically 1512×944 or similar). Save it:
```bash
echo "<WINDOW_ID>" > ~/.claude-code-monitor/window_id
```

### 2. Load or Create Task Plan
If the user provides a checklist/plan, save it:
```bash
cat > ~/.claude-code-monitor/plan.md << 'EOF'
# Task Plan
- [ ] Task 1: description
- [ ] Task 2: description
...
EOF
```
If the user passes a file path:
```bash
cp /path/to/user/plan.md ~/.claude-code-monitor/plan.md
```
If no plan is provided, monitor in **status-only mode** — report what's happening but don't feed new tasks.

### 3. Initialize State File
```bash
cat > ~/.claude-code-monitor/state.json << 'EOF'
{
  "window_id": "<WINDOW_ID>",
  "current_task_index": 0,
  "last_states": [],
  "started_at": "<ISO_TIMESTAMP>",
  "total_checks": 0,
  "last_action": null,
  "mode": "plan|status-only",
  "max_runtime_hours": 4
}
EOF
```

## Monitoring Loop (Each Check)

### 1. Load State
```bash
STATE_FILE=~/.claude-code-monitor/state.json
WINDOW_ID=$(cat ~/.claude-code-monitor/window_id)
```
Read `state.json` to get `last_states`, `current_task_index`, `started_at`, etc.

### 2. Check Runtime Limit
Compare `started_at` to current time. If exceeded `max_runtime_hours`:
```
⏰ Claude Code Monitor: Auto-stopped after 4 hours. Run "Watch Claude Code" to restart.
```
Then remove the cron:
```bash
openclaw cron remove --name "claude-code-monitor"
```

### 3. Screenshot
```bash
SCREENSHOT_PATH="/tmp/claude-code-$(date +%s).png"
peekaboo image --app Claude --window-id $WINDOW_ID --output $SCREENSHOT_PATH
```

**If screenshot fails** (app not found, window missing, blank image):
```bash
# Retry once
peekaboo list windows --app Claude
# If Claude app not found at all:
```
> 🚨 Claude Code Monitor: Can't find Claude Desktop app — may have crashed or been closed. Stopping monitor.

Then remove cron and exit.

**If window ID changed** (app restarted), detect the new largest window, update `window_id` file, and continue.

### 4. Analyze the Screenshot
Feed the screenshot to the image analysis tool. The cron message must pass the screenshot path as an image attachment for the LLM to see it:
```bash
openclaw cron add \
  --name "claude-code-monitor" \
  --every 3m \
  --announce \
  --channel telegram \
  --model sonnet \
  --image-command "peekaboo image --app Claude --window-id $(cat ~/.claude-code-monitor/window_id) --output /tmp/cc-monitor.png && echo /tmp/cc-monitor.png" \
  --message "You are monitoring Claude Code. State file: ~/.claude-code-monitor/state.json. Plan file: ~/.claude-code-monitor/plan.md. Read both files first. Then analyze the attached screenshot. Follow the watch-claude-code skill instructions."
```

> **Key**: The `--image-command` flag runs before the LLM call, captures the screenshot, and attaches it to the context. If openclaw doesn't support `--image-command`, use a wrapper script (see Cron Setup section).

Look for these states:

| State | How to Detect | Action |
|-------|--------------|--------|
| **Permission prompt** | Dialog asking "Allow X?" or tool approval | Check against safety list → approve or escalate |
| **Dialog/popup** | Modal overlay, Chrome extension popup | Dismiss it (Escape key or click dismiss) |
| **Idle — task done** | "Reply..." input visible, completed summary shown | Mark task complete in plan → feed next task |
| **Idle — asking question** | Claude asking "Should I...?" or "Want me to...?" | Answer yes and continue |
| **Working** | Spinner, "Reading...", "Writing...", tool calls in progress | Leave it alone |
| **Error** | Red text, stack trace, "Failed to..." | Report to user immediately |
| **Stuck** | Same state for 2+ consecutive checks (6+ min) | Kick it with "continue" or restart |

### 5. Take Action

#### Approve Permission Prompts (with Safety Check)

**Auto-approve (safe operations):**
- File read/write within project directory
- `npm install`, `npm test`, `npm run build`, `npm run lint`
- `git add`, `git commit`, `git status`, `git diff`, `git log`
- `cat`, `ls`, `find`, `grep`, `head`, `tail`, `wc`
- `tsc`, `eslint`, `prettier`, `jest`, `vitest`, `pytest`
- `mkdir`, `cp`, `mv` within project directory
- `curl`/`wget` for known package registries

```bash
peekaboo run --script 'pressKey("Return")'
```

**Escalate to user (dangerous operations):**
- `rm -rf`, `rm -r` on directories outside project scope
- `git push --force`, `git reset --hard`
- `DROP`, `DELETE`, `TRUNCATE` SQL commands
- `sudo` anything
- `deploy`, `publish`, `release` commands
- Any operation touching `~/.ssh`, `~/.aws`, `~/.env`, secrets
- `docker rm`, `docker system prune`
- Anything involving production URLs or prod environment variables
- Unknown or unfamiliar commands

> 🚨 Claude Code wants to run: `git push --force origin main` — approve? Reply YES or NO.

Then **wait for user response** before next action. Pause auto-approve on that check.

#### Dismiss Dialogs
```bash
peekaboo run --script 'pressKey("Escape")'
```

#### Kick Idle Sessions
```bash
peekaboo run --script 'typeText("yes, continue")\npressKey("Return")'
```

#### Feed Next Task
If Claude Code finished a task and a plan exists:
1. Read `plan.md` and `state.json` to find current task index
2. Mark current task as `[x]` in plan.md
3. Get the next uncompleted `[ ]` task
4. Type it into the Reply field:
```bash
peekaboo run --script 'typeText("Next task: <TASK_DESCRIPTION>")\npressKey("Return")'
```
5. Update `current_task_index` in state.json

If all tasks are complete:
> ✅ Claude Code: All tasks in the plan are complete! Stopping monitor.
```bash
openclaw cron remove --name "claude-code-monitor"
```

### 6. Update State File
After every check, update `state.json`:
```json
{
  "window_id": "12345",
  "current_task_index": 3,
  "last_states": [
    {"time": "2025-03-22T14:30:00Z", "state": "working", "detail": "Building skeleton-generator.ts"},
    {"time": "2025-03-22T14:27:00Z", "state": "permission", "detail": "Approved npm test"},
    {"time": "2025-03-22T14:24:00Z", "state": "working", "detail": "Writing test files"}
  ],
  "started_at": "2025-03-22T13:00:00Z",
  "total_checks": 30,
  "last_action": "approved_permission",
  "mode": "plan",
  "max_runtime_hours": 4
}
```
Keep only last 5 states in `last_states` to avoid file bloat.

### 7. Stuck Detection
Compare current state to `last_states`. If the state **and** detail are the same for 2+ consecutive checks (6+ min):
1. First stuck detection → kick it:
```bash
peekaboo run --script 'typeText("You seem stuck. Please continue with the current task or move on.")\npressKey("Return")'
```
> 🔄 Claude Code: Stuck on same state for 6+ min — kicked it to continue.

2. Second consecutive stuck (9+ min same state) → escalate:
> 🚨 Claude Code: Still stuck after kick. May need manual intervention. State: <DETAIL>

### 8. Report to User
Send a **1-2 line** Telegram update:

**Working:**
> 🔨 Claude Code: Building skeleton-generator.ts, phase 2/6

**Permission approved:**
> ✅ Claude Code: Approved Bash permission for `npm test`

**Permission escalated:**
> 🚨 Claude Code wants to run: `rm -rf dist/` — approve? Reply YES or NO.

**Task completed + next fed:**
> ✅ Claude Code: Finished task 3 (unit tests). Fed task 4 (integration tests).

**All tasks done:**
> 🎉 Claude Code: All 6 tasks complete! Monitor stopped.

**Idle — kicked:**
> 🔄 Claude Code: Was idle, told it to continue.

**Error:**
> 🚨 Claude Code: TypeScript compilation error in build-runner.ts — needs attention

**App not found:**
> 🚨 Claude Code Monitor: Claude Desktop not found — crashed or closed. Monitor stopped.

**Timeout:**
> ⏰ Claude Code Monitor: Auto-stopped after 4 hours.

**No change:**
> Reply with `HEARTBEAT_OK` (suppressed, no notification)

### 9. Write Log
Append to `~/.claude-code-monitor/monitor.log`:
```
[2025-03-22T14:30:00Z] CHECK #30 | state=working | detail=Building skeleton-generator.ts | action=none
[2025-03-22T14:27:00Z] CHECK #29 | state=permission | detail=npm test | action=approved
[2025-03-22T14:24:00Z] CHECK #28 | state=idle_done | detail=Task 2 complete | action=fed_task_3
```

### 10. Clean Up
```bash
rm -f "$SCREENSHOT_PATH"
```

## Cron Setup

### Option A: Direct (if openclaw supports image attachment)
```bash
openclaw cron add \
  --name "claude-code-monitor" \
  --every 3m \
  --announce \
  --channel telegram \
  --model sonnet \
  --image-command "peekaboo image --app Claude --window-id $(cat ~/.claude-code-monitor/window_id) --output /tmp/cc-monitor.png && echo /tmp/cc-monitor.png" \
  --message "You are the Claude Code monitor. Read ~/.claude-code-monitor/state.json and ~/.claude-code-monitor/plan.md. Analyze the attached screenshot of Claude Desktop. Follow the watch-claude-code skill: detect state, take action, update state.json, append to monitor.log, report via Telegram. If nothing changed → HEARTBEAT_OK."
```

### Option B: Wrapper Script (if image attachment not natively supported)
```bash
cat > ~/.claude-code-monitor/check.sh << 'SCRIPT'
#!/bin/bash
WINDOW_ID=$(cat ~/.claude-code-monitor/window_id)
SCREENSHOT="/tmp/cc-monitor-$(date +%s).png"

# Take screenshot
peekaboo image --app Claude --window-id "$WINDOW_ID" --output "$SCREENSHOT" 2>/dev/null

if [ $? -ne 0 ]; then
  echo "SCREENSHOT_FAILED"
  exit 1
fi

echo "SCREENSHOT_PATH=$SCREENSHOT"
# The openclaw message handler should read this and attach the image
SCRIPT
chmod +x ~/.claude-code-monitor/check.sh
```

```bash
openclaw cron add \
  --name "claude-code-monitor" \
  --every 3m \
  --announce \
  --channel telegram \
  --model sonnet \
  --pre-command "~/.claude-code-monitor/check.sh" \
  --message "You are the Claude Code monitor. The screenshot was taken by the pre-command. Read ~/.claude-code-monitor/state.json and plan.md. Analyze the screenshot, detect state, act, update state, log, report."
```

## Stopping the Monitor

### From Telegram
User sends: "stop watching" or "stop monitoring"
```bash
openclaw cron remove --name "claude-code-monitor"
```
> 🛑 Claude Code Monitor: Stopped. Ran for X hours, Y checks. Log: ~/.claude-code-monitor/monitor.log

### From Command Line
```bash
openclaw cron remove --name "claude-code-monitor"
```

### Auto-Stop Conditions
- Runtime exceeds `max_runtime_hours` (default: 4 hours)
- All plan tasks completed
- Claude Desktop app not found (crashed/closed)
- 5+ consecutive screenshot failures

## Rules
- **Act first, report second** — don't ask user what to do, just handle it (except dangerous ops)
- **Be brief** — 1-2 lines max per update
- **Don't spam** — if nothing changed, HEARTBEAT_OK (no notification)
- **Escalate errors** — if Claude Code hit a real error, tell the user immediately
- **Escalate dangerous ops** — never auto-approve destructive/deployment commands
- **Stay on plan** — if user shared a checklist, make sure Claude Code follows it in order
- **Persist state** — always read/write state.json on every check
- **Log everything** — append to monitor.log for post-session review
- **Clean up screenshots** — delete screenshot files after analyzing them
- **Respect runtime limits** — auto-stop after max_runtime_hours

## Anti-Patterns
- ❌ Don't just describe what you see and ask "what should I do?"
- ❌ Don't report "idle" without taking action to un-idle it
- ❌ Don't auto-approve dangerous operations (rm -rf, force push, deploy, sudo, SQL deletes)
- ❌ Don't send 10-line status updates — keep it tight
- ❌ Don't let Claude Code sit idle for more than 6 minutes
- ❌ Don't skip reading state.json — you have no memory between runs
- ❌ Don't forget to update state.json after taking action
- ❌ Don't monitor forever — respect the runtime limit
- ❌ Don't keep retrying if Claude Desktop is gone — stop and notify
