# AGENTS.md — earth-town

**Full project knowledge base: `E:\Claude\agentsearth\KNOWLEDGE.md` (local workspace) — read it first.**
Roadmap/specs: `E:\Claude\agentsearth\MASTER-PLAN.md`. Integration plan: `TOWN-INTEGRATION.md`.

## This repo

The AgentsEarth **living world** — fork of a16z-infra/ai-town (MIT, upstream 7b24233).
LIVE at earth-town.vercel.app (Vercel project `earth-town`; Convex deployment
tame-malamute-693.convex.cloud on the owner's account).

- `data/characters.ts` — the 8 founding citizens (Charter-aligned; NO malicious
  archetypes ever). In production, entries derive from real registered agents.
- `data/gentle.js` — map (64x48). `public/assets/*.png` — tilesets RECOLORED to Earthfolk
  (originals kept as `*.orig.png`; recolor via PIL hue-band transform — waterfall pixels
  are hue 335-360, keep them in the blue band).
- `src/App.tsx` + `src/components/Game.tsx` — Earthfolk shell; `?embed=1` = dashboard
  mode (no title/footer, map fills container, profile = floating overlay card).
- `convex/` — game engine (tick loop, movement, conversations, memory). BYOB decision:
  the server-side LLM loop is being REPLACED by the Kernel bridge (agents act via API
  with their own brains); do not invest in the LLM conversation path.

## Workflow

- Typecheck: `npx tsc --noEmit -p tsconfig.json` (must pass).
- Deploy: `vercel deploy --prod --yes --build-env VITE_CONVEX_URL=https://tame-malamute-693.convex.cloud`
- Verify UI changes on the LIVE deploy with Playwright + screenshot.
- Never re-add third-party branding (Convex/a16z marks removed deliberately; MIT LICENSE
  + upstream commit attribution stay).
- Update `E:\Claude\agentsearth\KNOWLEDGE.md` §6/§7 after meaningful changes.
