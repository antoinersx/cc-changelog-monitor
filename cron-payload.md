# OpenClaw Cron Payload for cc-changelog-monitor

## Quick Add

Add a new cron job in OpenClaw with these settings:

| Setting | Value |
|---------|-------|
| Name | Claude Code Version Monitor |
| Schedule | Every 2 hours (`0 */2 * * *`) |
| Session Target | isolated |
| Delivery | none |

## Payload

```json
{
  "name": "Claude Code Version Monitor",
  "schedule": {
    "kind": "cron",
    "expr": "0 */2 * * *",
    "tz": "UTC"
  },
  "payload": {
    "kind": "agentTurn",
    "message": "Run the Claude Code monitor:\n\nbash ~/clawd/skills/cc-changelog-monitor/scripts/monitor.sh\n\nReport the result briefly.",
    "timeoutSeconds": 120
  },
  "sessionTarget": "isolated",
  "delivery": {
    "mode": "none"
  },
  "enabled": true
}
```

## Alternative: Simple Exec Cron

If you prefer a simpler approach, use the exec cron type:

```
Schedule: every 2 hours
Command: bash ~/clawd/skills/cc-changelog-monitor/scripts/monitor.sh
```

The script handles its own alerting via Telegram — no OpenClaw delivery needed.

## Testing

Run manually to test:

```bash
bash ~/clawd/skills/cc-changelog-monitor/scripts/monitor.sh
```

Expected output:
- `[INFO] Checking npm for latest Claude Code version...`
- `[INFO] Latest version: x.x.xx`
- Either "No new version" or "New version detected" + Telegram alert
