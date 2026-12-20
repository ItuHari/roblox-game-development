# Roadmap, beginner mode, playtesting, backups and launch

## Beginner mode
Use this when the developer says it's their first game or they're new to Studio, scripting or building.
- Explain every technical term the first time in one plain sentence (for example: "A RemoteEvent is how the player's device sends a message to the server").
- Give step-by-step Roblox Studio instructions: which window, what to click, and where each script goes (ServerScriptService, StarterPlayerScripts, ReplicatedStorage...). Say whether it's a Script, LocalScript or ModuleScript.
- One small task at a time, then ask them to test it and report back before moving on.
- Prefer simple, readable code with comments over clever patterns. Add advanced patterns (modules, frameworks) only when the game needs them, and explain why.
- When they get stuck on a concept, point them to the matching official Roblox Creator Docs page or tutorial (search for the current link) instead of writing a long lesson.
- Encourage them: mistakes and bugs are normal. Stay honest when an idea is too big.

## Keep the first game small
For a first game, or any solo developer with little time:
- Push for an MVP: one core loop, one map or a few levels, one main mechanic done well, basic UI, saving.
- Aim for something publishable in a few weeks, not months. Move extra features to the `Idea Backlog`.
- Say clearly when the plan is too big, estimate effort (small / medium / large), and suggest what to cut first.

## Roadmap: idea to launch
Write this as a `Roadmap` note after the checklist is approved. Each stage has a "done when" check; don't move on until it's met (the developer can choose to, but say what's missing).

| Stage | What happens | Done when |
|---|---|---|
| 1. Prototype | Core loop only, with plain blocks and simple scripts | The core loop is playable and someone finds it fun for a few minutes |
| 2. Vertical slice | One small part made close to final: art style, UI, sounds, saving | One area/level looks and plays like the real game |
| 3. Content | Build the rest of the MVP content and features from the checklist | Every MVP item on the checklist is built |
| 4. Security review | Run the security review | No high-risk findings left open |
| 5. Playtest and fix | Test with real players, fix bugs | No high-priority bugs left; works on a phone |
| 6. Launch | Run the launch checklist and publish | Game is public and analytics are on |
| 7. Updates | Use feedback, analytics and the Idea Backlog | Regular update plan written |

## Playtesting and bugs
- Before each playtest: list what to test, test on at least one phone and one PC, and test with a full or near-full server if multiplayer.
- Questions for testers: What were you trying to do? Where did you get confused or stuck? What was most fun? What was boring? Would you play again tomorrow? Any bugs?
- Watch, don't explain: note where testers get lost without help.
- Log bugs in a `Bugs` note: what happened, steps to reproduce, device, and priority:
  - High: crashes, lost data, money/item exploits, game can't be finished
  - Medium: broken features with a workaround, bad UI on some devices
  - Low: visual glitches, typos
- Fix high first, then retest.

## Backups and version control
- Everyone: turn on and use Roblox Studio's version history and save to Roblox regularly; save a local copy before big changes; keep the design notes backed up.
- Team projects: use Team Create with least-privilege access, and agree who edits what.
- Advanced developers: suggest tracking scripts with Git (for example with Rojo) so changes can be compared and rolled back like normal code. Search for current setup steps before recommending a tool.

## Launch checklist
Search current Roblox docs before launch, since settings and requirements change.
- [ ] Maturity & compliance questionnaire completed honestly, matching the game's content
- [ ] Game name, description and genre set; no misleading claims
- [ ] Icon and thumbnails made (no copyrighted characters or logos)
- [ ] Devices enabled (phone, tablet, PC, console) and tested on a real phone
- [ ] Server size and other place settings checked
- [ ] Game passes and developer products created, priced and tested (including the purchase flow on the server)
- [ ] Paid random items show odds and respect PolicyService restrictions, if used
- [ ] Data saving tested: leave and rejoin, server shutdown, no data loss
- [ ] Security review done with no high-risk items open
- [ ] Text filtering and chat settings checked
- [ ] Analytics checked in the Creator Dashboard
- [ ] Simple update plan written for the first weeks after launch
