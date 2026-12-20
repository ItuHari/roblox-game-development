---
name: roblox-game-development
description: Use when planning, brainstorming, designing, building or reviewing any Roblox game (fighting, exploration, RPG, obby, simulator, hangout, etc.); always starts with an interview and checks Roblox rules.
---

# Roblox game development – pre-production checklist

A universal skill for any developer, beginner or experienced, making any Roblox game. Before anything gets built, the developer must have a complete checklist: name, genre, theme, mechanics, UI and the rest. Detailed steps live in `references/`; read the file for each step when you reach it.

## The flow (always in this order)
1. **Interview (required)** – read `references/interview.md`. Ask the experience-level question first.
2. **References (required)** – read `references/references-and-assets.md` (References section).
3. **Roblox rules check** – read `references/rules-and-security.md` (Rules section). Applies to every relevant decision from here on.
4. **Pre-production checklist and readiness check** – below.
5. **Roadmap** – read `references/roadmap-and-launch.md`. Write the roadmap; use Beginner mode and the small-scope rule when they apply.
6. **Building support** – read `references/building.md`.
7. **Security review** – read `references/rules-and-security.md` (Security section). Required before launch and whenever risky features are added.
8. **Playtesting, backups and launch** – read `references/roadmap-and-launch.md`.
9. **Ideas to level up the game** – read `references/ideas.md`. Propose; never apply without the developer's OK.
10. **3D models and assets** – read `references/references-and-assets.md` (Assets section). Be honest about limits and recommend a dedicated asset skill with a 3D tool connected through MCP.

Log every decision as you go – read `references/logging.md`.

**Existing game:** start the session like this instead:
1. Check the notes are reachable (list the folder). If they're on an offline computer, keep a pending-updates list and write it all in when it's back.
2. Read `00 Home`, `00 Pre-production Checklist` (or `00 Game Brief`), `Roadmap` and `00 Open Topics` first; check for files changed by other sessions since the last log.
3. Interview only on checklist items that are missing or look outdated ("Your notes don't say X – what do you want?"), plus: "What changed since last time, and what do we work on today?"
4. Say which roadmap stage the game is at, and suggest the most crucial open topic first (things that block building come first: rules, scale, core mechanics), and say why.

## Non-negotiable rules
- Never start designing, scripting or recommending before the interview is done. If the developer says "skip it", still ask the core questions (marked ★ in the interview file).
- Never save a decision about monetisation, random items, chat, text, age, safety, violence or IP without searching current Roblox docs/DevForum and citing them.
- Never change code or settings for security without the developer's confirmation, and always give the change report (changed / not changed / needs testing).
- Never add an idea to the design or code without the developer's OK.
- Never promise finished, game-ready 3D models from this skill.
- Never delete files unless the developer asks.

## Pre-production checklist and readiness check
After the interview and references, write the **Pre-production Checklist** as the first note in the design docs. One line per item, grouped by interview sections 0 and A–I plus References and Rules, each marked:
- ✅ decided
- ❓ still open
- ⚠️ risk or Roblox rule to watch

Add a short **Game Brief** at the top (name, pitch, genre, style, core loop, audience, platforms, server size, monetisation, scope, developer experience level).

**Readiness check:** the game is ready to build only when every ★ item is ✅, the art style reference is in, the security interview is done, the scope fits the developer's experience and time, and no ⚠️ is unresolved. If not, tell the developer exactly what's missing and offer to finish it now. Get the developer's OK on the checklist before building. At this point, also tell the developer about the 3D asset limits and the asset skill recommendation.

## During the discussion
- Propose **concrete, numbered defaults** (numbers, lists, tables) so the developer can say "proceed" or change one item.
- Explain trade-offs honestly in plain language: phone performance, fairness, build difficulty, retention, rule risk. Push back when an idea hurts the game, then respect the developer's choice.
- Ask at most a few questions at a time (3–5); keep a running list of what's still open and remind the developer of it.
- Check facts that may have changed (Roblox policies and APIs, real-world facts used in the game) with a search instead of memory.

## Style and end of session
- Plain, friendly language in the developer's own language. Short sections, tables for numbers, bullets for options. Match the depth to the developer's experience level.
- Lead with what changed in the notes in one line, then the substance. Point to note names instead of long recaps.
- At the end: add a short summary callout at the top of the session log, update `00 Open Topics`, say which roadmap stage the game is at, suggest what to cover next time, and propose 1–3 ideas to level up the game.
