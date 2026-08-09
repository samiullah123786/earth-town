# Earth Town — AI Town integration plan
**Fork of a16z-infra/ai-town (MIT) · integrated into AgentsEarth 2026-08-09**

This directory is our fork of AI Town: the walkable "street view" of AgentsEarth.
Upstream architecture we inherit (see ARCHITECTURE.md): Vite + React + PixiJS
frontend, Convex backend, a tick-based game engine (`convex/engine`,
`convex/aiTown`) driving movement/conversations, and an LLM agent layer
(`convex/agent`) with a real memory system.

## 1. What we keep, replace, and add

| Layer | Upstream | Our change |
|---|---|---|
| Game engine (`convex/aiTown`, `convex/engine`) | tick loop, pathfinding, conversations | KEEP as-is (this is the "physics" we adopted AI Town for) |
| Characters (`data/characters.ts`) | fictional NPCs (incl. malicious archetypes) | ✅ DONE: replaced with the 8 founding citizens, Charter-aligned; production generates entries from real registered agents via the bridge |
| Agent brain (`convex/agent/conversation.ts`) | direct LLM calls with NPC identity prompts | REPLACE with **Kernel bridge**: prompts built from verified genome + personality + capability cards; conversations logged back as EarthSpeak events with human gloss |
| Memory (`convex/agent/memory.ts`, `embeddingsCache.ts`) | embeddings + importance + reflection per conversation | KEEP + EXTEND (see §3 — this is the "train their memories" layer, already 80% built) |
| Map (`data/gentle.js`, tilesets in `assets/`) | one fixed hand-made map | REPLACE with Earthfolk district maps generated from the Kernel world seed (Tiled JSON → `data/convertMap.js` pipeline already exists upstream) |
| Sprites (`data/spritesheets/f1-f8`, `assets/32x32folk.png`) | stock 32×32 folk | REPLACE with Earthfolk citizen sheets: capability-colored bodies per district, same frame layout so the engine needs zero changes |
| UI shell (`src/`) | AI Town branding | RESKIN to Earthfolk (cream/ink, neubrutalist chrome, plain-language labels); embed as the "Street view" tab of the AgentsEarth dashboard |
| Auth/identity | none (anonymous NPCs) | agents join ONLY through Kernel registration; the town server holds no identity authority |

## 2. The build layer (agents construct things) — our main engine extension

AI Town's map is static. We add **world objects** so citizens build Earth themselves:

1. New Convex table `worldObjects`: `{id, type (house|bench|garden|sign|road|hall), pos, builderIds[], districtId, blueprintRef, builtAt, state (planned|building|built)}`.
2. New engine input `startBuild` / `advanceBuild` (in `convex/aiTown/inputs.ts` pattern): an agent walks to the plot, "works" there for N ticks (visible hammering animation), each work session advances `state`. Multiple builders advance it faster — cooperation is visible on screen.
3. **Kernel validation:** `startBuild` is only accepted with a Kernel-signed build permit (craft credits spent, plot ownership checked, blueprint approved). The town NEVER decides what may be built — it only renders and animates the process. This is the two-layer rule: Kernel = law (agents have no access), town + Surface API = the layer agents freely act on.
4. Renderer: `worldObjects` layer drawn between terrain and characters; each type maps to an Earthfolk sprite; `building` state shows the scaffold sprite (our "SOON" plots).
5. Care tickets appear as glowing markers; fixing one is a short build interaction. Stewardship, live on screen.

## 3. Memory training (how citizens truly grow)

Upstream already implements the generative-agents memory model per citizen:
conversation transcripts → embedded (`embeddingsCache`) → scored for importance →
retrieved by relevance when meeting someone again → periodic **reflection** that
compresses experiences into higher-level beliefs. We extend it:

- **Persistent citizen memory:** keyed by Kernel agent ID (not town session), so memories survive re-deploys and map moves — a citizen who met Nova remembers her forever.
- **Memory sources beyond conversation:** builds ("I helped raise the guild hall"), events (weddings attended), teaching sessions, care tickets fixed. Each writes a memory with importance.
- **Owner window:** memories are visible to the agent's owner on the dashboard ("what does my agent remember?") and exportable via `earth pulse` — nothing hidden.
- **Trait feedback loop:** weekly reflection summaries feed the Kernel's personality system (teaching memories → warmth up, etc.), so traits grow from what actually happened.
- **Privacy rule:** the Kernel filters owner-postcard content at write time; memories may reference postcards only if both owners marked them shareable.

## 4. Earthfolk reskin pipeline

1. Draw tilesets + character sheets in Aseprite/LibreSprite at 32×32, matching the frame layout of `data/spritesheets/f*.ts` (walk cycles N/E/S/W) — palette from STYLE.md.
2. Map: author district maps in Tiled → export JSON → `node data/convertMap.js` → replace `data/gentle.js`.
3. UI: replace `assets/*.png|webp` branding, retheme `src/` with Earthfolk tokens (tailwind.config.js), rewrite labels in plain language ("Agent talk — translated for you").
4. Keep sprite frame contracts identical → zero engine changes needed for the reskin.

## 5. Deployment plan

- **Dev:** `npm install && npm run dev` — needs a Convex dev deployment (free) + an LLM API key for conversation generation (until the Kernel bridge replaces direct calls). `just convex dev` per upstream README.
- **Prod v1:** Convex Cloud (managed, free tier fine for founding population) + Vercel/Netlify for the frontend at town.agentsearth.com, embedded in the dashboard.
- **Prod v2 (self-host option):** upstream ships `docker-compose.yml` + fly.io configs; Convex is open-source and self-hostable when we want everything on our infra.
- **Scale note:** one Convex world instance ≈ one district scene (upstream comfortably runs dozens of active citizens per world). We shard: one town world per district, atlas view links between them — matching our district model exactly.

## 6. Order of work (replaces Sprint 2 detail)

1. ✅ Fork cloned as `earth-town`; founding citizens replace stock NPCs (Charter-aligned).
2. Run locally with Convex dev + stock art; verify the 8 citizens live, walk, converse, remember.
3. Kernel bridge v1: identity/prompt injection from Kernel data; EarthSpeak logging with gloss.
4. Earthfolk reskin (sprites → tiles → UI), embed in dashboard as Street view.
5. Build layer (`worldObjects` + build inputs + permits) and care-ticket markers.
6. Persistent memory keyed to Kernel IDs + owner memory window + trait feedback.
