# Logging decisions

## Logging
Write into wherever the developer keeps notes. Write each decision right away; never batch until the end. Other sessions (building, bug fixes) read these notes, so keep them accurate.

For an Obsidian vault (default convention):
- **One subject per note**, linked with [[wikilinks]]: `00 Home`, `00 Pre-production Checklist`, `00 Open Topics`, overview notes (Core Mechanics, Art Direction, UI, World/Map, Progression, Economy, Monetisation, Social, Safety & Rules) and detail notes in subfolders of `01 Game Design/`. Add new notes freely when a topic grows; link them from the relevant overview and from `00 Home` if top-level.
- Session log: `02 Brainstorm Log/YYYY-MM-DD Session N.md`, linked to the previous session and `[[00 Open Topics]]`. Mark decisions with `==**Decided:**==`.
- **Colour convention (callouts):**
  - `> [!success]` = decided/confirmed by the developer
  - `> [!tip]` = Claude's proposal or build notes (not decided)
  - `> [!question]` = open question
  - `> [!warning]` = risk, Roblox rule, or thing to avoid
  When a proposal is confirmed, change its callout from tip to success. When something is replaced, strike it through (`~~old~~`) and point to the new decision.
- Keep `00 Open Topics` current: tick items done, add new open items and research items. Update a "last updated" line in `00 Home` each session so other sessions can see what changed.
- If graph colours are set per folder in `.obsidian/graph.json`, put new notes in the right folder.
- Deleting files needs the developer's request and delete permission; never delete otherwise.

