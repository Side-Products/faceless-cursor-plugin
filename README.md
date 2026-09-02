# Faceless plugin for Cursor

Create, render and publish AI faceless videos with [Faceless.so](https://faceless.so): TTS voiceover, AI visuals, captions and music, rendered in the cloud and published to YouTube, TikTok, Instagram, X and more.

## Install

1. Open **Cursor Settings > Plugins**.
2. Search for **Faceless** and click **Install**.
3. Complete the Faceless sign-in prompt and pick the team to connect.

Or run `/add-plugin faceless` in chat.

## What you get

- The `faceless` skill: workflows for creating videos, running automated series, scheduling posts and checking analytics.
- The `faceless` MCP server (remote, https://faceless.so/api/v1/mcp): every public API operation as a tool. Auth is OAuth 2.1 with dynamic client registration, so there is no key to configure. An API key from https://faceless.so/team works too (`Authorization: Bearer fl_live_...`).

Docs: https://faceless.so/developers. This repo is generated from the Faceless API registry; do not edit by hand.
