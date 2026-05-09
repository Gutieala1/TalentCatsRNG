# Cat Talent Show — Handoff (foundation slice complete)

**Last updated:** 2026-05-09
**Status:** MVP foundation done. Phase 1 MVP per the design doc is ~30% complete.

---

## What's working (verified end-to-end)

- WEPPY MCP bridge connecting Claude Code Desktop ↔ Roblox Studio.
- Knit framework loaded at `game.ReplicatedStorage.Packages` (with all 12 deps + `_Index`).
- ProfileService loaded at `game.ServerScriptService.Packages.ProfileService` (~2414 lines).
- Server-authoritative coin balance via `CurrencyService` (Knit service).
- Click button → server adds coin → UI updates via signal.
- **Persistence verified** — coins survive Studio Stop → wait → Play cycle.

---

## File / instance map

```
game
├── ReplicatedStorage
│   ├── Packages/                  ← Knit + deps (Comm, Component, Promise, Signal, etc.)
│   └── Shared/                    ← empty, future shared modules
├── ServerScriptService
│   ├── Packages/
│   │   └── ProfileService         ← ModuleScript, full source
│   ├── Services/
│   │   └── CurrencyService        ← ModuleScript, Knit service (75 lines)
│   └── KnitInit                   ← Script, server bootstrap (3 lines)
├── StarterPlayer.StarterPlayerScripts
│   ├── Controllers/
│   │   └── CurrencyController     ← ModuleScript, Knit controller (48 lines, builds GUI in code)
│   └── KnitInit                   ← LocalScript, client bootstrap (3 lines)
└── StarterGui                     ← empty, GUI built programmatically by controller
```

## Local file map (D:\cat-talent-show\)

- `start-weppy.cmd` — wrapper script that fixes WEPPY's cwd. Don't delete.
- `ProfileService.lua` — source copy used for clipboard paste. Can keep as reference.
- `weppy-project-sync/` — WEPPY's sync data, do not modify by hand.
- `HANDOFF.md` — this file.

## Studio settings enabled

- Place: published to Roblox (has a placeId)
- Game Settings → Security → Allow Studio Access to API Services: ON
- Game Settings → Security → Allow HTTP Requests: ON (was for an abandoned approach, can stay on)

## ProfileService data schema (current)

`PlayerData` DataStore, key format `Player_<UserId>`, template:
```lua
{ coins = 0 }
```

This is intentionally minimal. Phase 2 expands to include cats, inventory, etc. per design doc Section 4.4.

---

## Phase 1 MVP — what's still TODO

Per the design doc Section 7.2, MVP scope includes (✅ = done, ⏳ = TODO):

- ✅ Currency display (basic)
- ✅ Currency persistence (ProfileService)
- ⏳ One cat (single tier, single name, basic stat) — placeholder mesh from Creator Store or Mesh Generation
- ⏳ Pedestal in world that you put a cat on
- ⏳ Show flow — every 30 seconds, 20-second show window
- ⏳ Click minigame — timing bar, optional, +0/+5/+10/+15% boost (cap 15%)
- ⏳ Score calculation — server-side, sum of stats × (1 + boost), simulated opponents
- ⏳ Place system based on player count (always 1st when solo, multiplier scaling)
- ⏳ Win/place/lose UI overlay
- ⏳ Coin reward integrated with show outcome (replaces +1-per-click placeholder)

Currently `Add 1 Coin` button is a placeholder for "earn coins from gameplay." It will be removed in Phase 1 completion when shows pay out.

---

## Architectural decisions locked

From the design conversation:

- **Stats**: { performance, charisma, agility }, each 0-1000 internally, displayed as `"850 (A)"`. Tier (stars) caps the max roll. Distribution skewed so anything above B is rare. Tie-break by tier.
- **Star tiers**: 10 → 20,000, ladder added incrementally with content drops.
- **Show**: server-local, opt-in via cat-on-pedestal, spectate vs auto mode (spectate = play minigame, auto = no boost), always-1st-when-solo with player/tier coin multipliers.
- **Mutations**: cosmetic-only, multiply breeder NPC sale price, do not affect stats.
- **Breeder NPC**: separate from shows, buys cats at base × mutation_multiplier.
- **Breeding (Phase 4)**: offspring tier = probability distribution around parent average (~66% worst, ~166% best), food shifts curve right.
- **Food**: tier-gated for age-up + breed gates, also biases breeding outcome distribution. Coins-only source for now (no drops).
- **Items**: stat boosts ≤ 10% (most expensive), or cosmetic.

Hard rules (don't violate):
- Server-authoritative for all economic actions
- No "fight/battle/combat" terminology — talent show framing only
- Minigame boost cap: 15%
- No scope creep before MVP fun-test (per Section 7.4)

---

## How to resume next session

1. Open Roblox Studio to your published Cat Talent Show place.
2. Open Claude Code Desktop. Bridge should auto-connect (start-weppy.cmd handles cwd).
3. Paste the resume note below at start of new chat, then say what you want to work on.

### Resume note for next Claude

> Resuming Cat Talent Show project. Foundation slice complete: Knit + ProfileService loaded, server-authoritative CurrencyService working with persistence verified. See `D:\cat-talent-show\HANDOFF.md` for full status. Next priority: continuing Phase 1 MVP — pick from TODO list (cat placeholder, pedestal+show flow, click minigame, server-side scoring). Do NOT re-litigate locked design decisions.

---

## Known issues / gotchas

- **WEPPY runs in Basic mode**: `execute_luau` is Pro-locked, `place_info` is Pro-locked, `mass_*` mutations are Pro-locked. We work around by doing individual ops. Pro upgrade would speed future scaffolding.
- **Studio sometimes spawns multiple WEPPY instances**: if you see the bridge act weird, restart Claude Code Desktop. The wrapper script + cwd fix prevents the original system32 mkdir crash.
- **ProfileService session lock**: if you Stop and immediately Play in Studio, the previous session lock might still be held briefly. Wait 3-5 seconds between Stop and Play.
- **Toolbox installs can duplicate**: when you click a Toolbox asset, it can insert multiple copies if Studio has any hiccup. Always check the Explorer for duplicate `Packages` folders after a Toolbox install.
