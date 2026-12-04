---
name: ourtube-channels
description: Use when the user says "add youtube", "add youtube channel", "add channel", or mentions a YouTube URL/@handle to subscribe. Covers adding or removing YouTube channels in OurTube, which now lives inside syscd-app.
---

# OurTube Channels

OurTube is part of syscd-app. Subscriptions live in its Postgres database, per
account. Nothing in this repo holds the channel list any more: the standalone
`ourtube` app and its `channels` values were removed.

## Add or remove a channel

Use any of these; they all go through the syscd API:

- The app: OurTube, Settings, Subscriptions (paste a channel link, an @handle,
  or any video link).
- The CLI, from the syscd-app repo after `bun run cli login`:
  ```bash
  bun run cli ourtube subscriptions subscribe --url "@HANDLE"
  bun run cli ourtube subscriptions unsubscribe --channelId UCxxxxxxxxxxxxxxxxxxxxxx
  ```
- The MCP tool `ourtube_subscriptions_subscribe`.

The server resolves handles and links itself; no channel id lookup is needed.

## The seed list

`k8s/applications/syscd-app.yaml` has an `ourtube-channels` ConfigMap. It is a
default for a fresh database only: the API applies it at boot when the owner
account has no subscriptions. Editing it does not change an existing account.
