# deploy/jordan

Jordan Mills, Compliance Lead for SOC 2 and OAuth 2.0. Read-only. Outside messages are drafts for Rick and Nancy.

Applied on every boot by `docker/stage2-hook.sh` when `HERMES_AGENT_DEPLOY=jordan` (config.yaml, SOUL.md, AGENTS.md).

Railway service `hermes-jordan` (project agent-platform), start command `/opt/hermes/docker/entrypoint-dispatch.sh gateway run`, volume `/opt/data`.

Variables (names only): HERMES_HOME, HERMES_AGENT_DEPLOY, PORT, OPENAI_BASE_URL, OPENAI_API_KEY (LiteLLM virtual key `jordan-compliance`, $15 per 30 days, models `jordan-fast` and `jordan-strong` only), SLACK_BOT_TOKEN, SLACK_APP_TOKEN, SLACK_ALLOWED_USERS, SLACK_HOME_CHANNEL.

Deliberately absent: any Anthropic key, Google impersonation, GitHub or Railway write token.

`slack-manifest.json` is pasted into a new Slack app named "Jordan Mills".

Not built yet: the read-only evidence collectors and the evidence bucket (AGENTS.md section 12).
