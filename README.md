# LINE Platform Cheat Sheet

> Single-page bilingual reference for LINE Developers Console architecture — where every token, secret, and setting lives.

**Live:** Deployed on Vercel (see Deployments tab)

## What this is

A quick-reference visual map for the LINE platform hierarchy, built because navigating between LINE Developers Console and LINE Official Account Manager is confusing the first (and tenth) time you do it.

## Coverage

- **L1–L4 mental model** — Platform → Provider → Channel → Credentials
- **Two-console split** — developers.line.biz (technical) vs manager.line.biz (operational)
- **Token location table** — which tab holds Channel secret, access token, webhook URL, LIFF ID
- **Visual SVG map** — all four layers on one canvas
- **Applied workflow** — end-to-end setup flow for a Messaging API + n8n pipeline

## Language

Bilingual zh-TW / EN throughout. No emojis, no icon libraries, all vector.

## Tech

Single-file HTML. No build step. No dependencies.

## Deploy

- **Framework preset:** Other
- **Build / Install / Output Command:** all override toggles ON, fields blank
- **Root file:** `index.html`

---

Reference sheet, not official LINE documentation. For official docs see [developers.line.biz/en/docs](https://developers.line.biz/en/docs/).
