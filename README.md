# OpenClaw Backup

Sanitized backup of critical OpenClaw configuration and workspace state.

## Included
- workspace files, memory, soul, identity, user notes
- openclaw gateway config
- workflow/task/agent definitions and runtime metadata useful for restore

## Excluded
- live credentials and auth stores
- local logs
- device identity/auth files
- sqlite memory store containing live session internals

## Sanitization
Secrets are replaced with placeholders such as [TELEGRAM_BOT_TOKEN], [GATEWAY_TOKEN], and [API_KEY].

