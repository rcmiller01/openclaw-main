---
title: "System audit: functions, workflows, onboarding"
summary: "Comprehensive audit of OpenClaw capabilities, operational workflows, and onboarding paths"
---

# System audit: functions, workflows, onboarding

This document provides a practical audit of OpenClaw's major functions, operating model, and recommended onboarding/usage patterns.

## 1) System purpose and architecture

OpenClaw is a personal assistant control plane centered on a single Gateway process.

- The Gateway owns messaging channel connections and exposes one WebSocket API for clients and nodes.
- Operators (CLI, macOS app, Web UI, automations) and nodes (macOS/iOS/Android/headless) both connect over the same Gateway endpoint.
- The Gateway also serves HTTP surfaces such as Control UI, WebChat, and Canvas hosts.

## 2) Functional audit by subsystem

### Messaging channels

OpenClaw supports concurrent multi-channel operation with channel-specific integrations.

Core and extension channels include:

- WhatsApp
- Telegram
- Discord
- IRC
- Slack
- Google Chat
- Signal
- BlueBubbles (recommended iMessage path)
- iMessage legacy
- Microsoft Teams
- Feishu, Mattermost, LINE, Nextcloud Talk
- Matrix, Nostr, Tlon, Twitch
- Zalo and Zalo Personal
- WebChat (Gateway web surface)

Security posture for chat surfaces includes pairing and DM safety controls.

### Tooling surface (agent capabilities)

OpenClaw exposes first-class typed tools to the agent runtime:

- Runtime tools: `exec`, `process`
- File tools: `read`, `write`, `edit`, `apply_patch`
- Web tools: `web_search`, `web_fetch`
- UI tools: `browser`, `canvas`
- Node tools: `nodes`
- Messaging tool: `message`
- Automation tools: `cron`, `gateway`
- Session tools: `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`, `session_status`

Tool governance includes profiles (`minimal`, `coding`, `messaging`, `full`), explicit allow/deny lists, and provider-specific restrictions.

### Nodes and device capabilities

Nodes are paired peripherals that expose device-local actions through `node.invoke`:

- Canvas control and snapshots
- Camera photos and clips
- Screen recording
- Location retrieval
- macOS `system.run` and notifications
- Android SMS send (when permissions + telephony support are present)

### Gateway operations and lifecycle

Operational lifecycle features include:

- Service install/start/stop/restart for launchd/systemd
- Health/status/probe workflows
- Authenticated local/remote control
- Hot/hybrid/restart config reload modes
- Remote access via Tailscale or SSH tunnels

## 3) Workflow audit

### Primary user workflows

1. **Initial setup**
   - Install OpenClaw
   - Run `openclaw onboard --install-daemon`
   - Verify Gateway status
   - Open dashboard or configure channels

2. **Day-to-day usage**
   - Chat through Control UI or connected channels
   - Send proactive messages with `openclaw message send`
   - Run direct agent tasks with `openclaw agent --message ...`

3. **Operations and maintenance**
   - `openclaw gateway status --deep`
   - `openclaw channels status --probe`
   - `openclaw doctor`
   - Review logs with `openclaw logs --follow`

4. **Advanced automation**
   - Browser automation (snapshot/act/screenshot)
   - Scheduled cron jobs and wake events
   - Node-assisted media and device workflows

### Development workflows

- Source-based developer loop: `pnpm install`, `pnpm build`, `pnpm gateway:watch`
- Use isolated dev profiles where needed (`openclaw --dev ...`)
- Prefer one Gateway per host; run multiple only for explicit isolation requirements

## 4) Onboarding recommendations

### Recommended onboarding path

Use the CLI onboarding wizard as default across macOS/Linux/WSL2:

```bash
openclaw onboard --install-daemon
```

Wizard scope to complete:

1. Model/Auth provider selection
2. Workspace path and bootstrap
3. Gateway bind/port/auth
4. Channel connections
5. Daemon install
6. Health check
7. Skills install

### Alternate onboarding paths

- macOS app onboarding for GUI-first setup
- Remote mode onboarding when connecting to an existing remote Gateway

### Post-onboarding acceptance checklist

- Gateway status reports healthy
- Control UI opens successfully
- At least one chat surface works (Web UI or channel)
- Pairing/allowlist safety is configured
- Tool profile is intentionally selected for risk posture

## 5) Safe usage baseline

- Keep Gateway bound to loopback unless intentionally exposing it.
- Require token/password auth for remote access.
- Keep DM pairing/allowlist protections on untrusted surfaces.
- Use allowlist security mode for remote `exec`/node execution where possible.
- Treat camera/screen/system actions as privileged and consent-gated operations.

## 6) Practical command map

High-value commands grouped by role:

- **Onboarding/config**: `setup`, `onboard`, `configure`, `config`
- **Runtime**: `gateway`, `health`, `status`, `logs`, `doctor`
- **Messaging/agent**: `message`, `agent`, `sessions`, `channels`
- **Devices/tools**: `nodes`, `devices`, `node`, `approvals`, `browser`, `cron`
- **Modeling and memory**: `models`, `memory`, `skills`

## 7) Summary

OpenClaw is best understood as a secure, always-on Gateway control plane with:

- Multi-channel messaging ingress/egress
- A typed tool runtime for automation and coding-style tasks
- Device-node augmentation for local physical-world capabilities
- Structured onboarding and operational guardrails for long-running personal assistant use
