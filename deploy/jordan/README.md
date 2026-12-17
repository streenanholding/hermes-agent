# deploy/jordan

Persona and config for hermes-jordan (Jordan Mills, Compliance Lead for SOC 2 and OAuth 2.0). This is the rebuilt Jordan; the old OpenClaw Jordan service stays at zero replicas and is not reused.

Scope: SOC 2 and OAuth 2.0 only. Read-only. Outside messages are drafts for Rick and Nancy.

## What Hermes loads (from /opt/data, the Railway volume, HERMES_HOME)

- `SOUL.md` is her identity.
- `AGENTS.md` is her charter. It must sit in /opt/data (the gateway working directory).
- `config.yaml` holds settings only (model, toolsets).
- `slack-manifest.json` is pasted into a NEW Slack app named "Jordan" (Socket Mode on). Do not reuse an old bot token.

## Start Command (same pattern as deploy/carly; leave Pre-Deploy empty)

```
sh -c 'test -f /opt/data/config.yaml || { cp /opt/hermes/deploy/jordan/config.yaml /opt/data/config.yaml && chown hermes:hermes /opt/data/config.yaml; }; cp /opt/hermes/deploy/jordan/AGENTS.md /opt/hermes/deploy/jordan/SOUL.md /opt/data/ && chown hermes:hermes /opt/data/AGENTS.md /opt/data/SOUL.md; exec /opt/hermes/docker/entrypoint-dispatch.sh gateway'
```

Volume: `/opt/data`, 1 GB. Required, or every deploy wipes her memory.

## Environment variables (names only; set in Railway, never stored in this repo)

- HERMES_HOME (`/opt/data`)
- PORT
- HERMES_DASHBOARD
- OPENAI_BASE_URL
- OPENAI_API_KEY (a LiteLLM virtual key for Jordan, $15 per 30 days, models `jordan-fast` and `jordan-strong` only)
- SLACK_BOT_TOKEN
- SLACK_APP_TOKEN
- SLACK_ALLOWED_USERS
- SLACK_HOME_CHANNEL

Deliberately absent: ANTHROPIC_API_KEY, any Google impersonation variable, any GitHub or Railway write token, any AWS key with write access outside the evidence bucket.

## Not built yet

The read-only evidence collectors and the evidence bucket. Until they exist, AGENTS.md section 12 tells her to say so plainly and to make no claim that depends on them.
