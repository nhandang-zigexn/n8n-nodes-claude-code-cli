# Standup Bot — Agent Notes

## Purpose
Daily standup generator: runs at 09:00 JST, collects GitHub commits + Redmine issues from the past 24h, generates a formatted standup summary via Claude Code CLI, and posts it to Slack.

## Trigger
- **Scheduled**: Cron `0 9 * * *` — fires automatically at 09:00 every day
- **Manual**: Chat Trigger via n8n chat UI (for on-demand runs)

## Data Sources
- GitHub: commits from `ZIGExN/usedcar_v2` and `ZIGExN/usedcar_api` (last 24h)
- Redmine: issues assigned to `me` updated today (`dev.zigexn.vn`)

## Expected Output
Slack message (via Incoming Webhook) with standup in format:
```
Yesterday / Today / Blockers
```

## Nodes / Tools Used
| Node | Type | Purpose |
|------|------|---------|
| Schedule Trigger | `n8n-nodes-base.scheduleTrigger` | Cron at 09:00 |
| Chat Trigger | `@n8n/n8n-nodes-langchain.chatTrigger` | Manual trigger |
| Fetch usedcar_v2 Commits | `n8n-nodes-base.httpRequest` | GitHub API |
| Fetch usedcar_api Commits | `n8n-nodes-base.httpRequest` | GitHub API |
| Fetch Redmine Issues | `n8n-nodes-base.httpRequest` | Redmine API |
| Merge and Build Activity | `n8n-nodes-base.code` | JS merge logic |
| Window Buffer Memory | `@n8n/n8n-nodes-langchain.memoryBufferWindow` | Conversation context (10 turns) |
| Claude Code CLI | `n8n-nodes-claude-code-cli.claudeCode` | LLM standup generation |
| Validate Input Data | `n8n-nodes-base.if` | Gate: commitCount > 0 OR issueCount > 0 |
| Validate LLM Output | `n8n-nodes-base.if` | Gate: output notEmpty AND matches Yesterday\|Today\|Blockers |
| Post to Slack | `n8n-nodes-base.httpRequest` | Slack Incoming Webhook POST |
| Handle No Data Error | `n8n-nodes-base.httpRequest` | Alert to #alerts when no activity data |
| Handle Output Error | `n8n-nodes-base.httpRequest` | Alert to #alerts when LLM output invalid |

## Known Constraints
- Must not post if 0 valid commits and 0 Redmine issues collected
- Must not post malformed/empty content
- On error: log to n8n execution history, send alert to #alerts channel
- GitHub token and Redmine API key must be set as n8n credentials (not hardcoded)
- Slack webhook URL must be configured before activation

## Session ID
`standup-nhandt` — used by Window Buffer Memory to maintain context across runs
