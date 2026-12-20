# Roblox rules and security review

## Roblox rules check
Every decision must follow Roblox's rules. Rules change, so **web-search current Roblox docs/DevForum and cite them** before saving decisions that touch any of these. Never rely on memory alone.
- Terms of Use, Community Standards, and the Experience Guidelines / maturity & compliance questionnaire (match content to the right maturity label).
- Monetisation: game passes, developer products, subscriptions, paid random items (show odds; regional and age restrictions via PolicyService), no off-platform payments or links, no gambling-like mechanics, no misleading purchases. A currency that can't be obtained with Robux (directly or indirectly) keeps its crates outside paid-random-items rules, but still show odds.
- Paid advantages: flag pay-to-win in competitive modes (PvP/fighting) as a fairness and retention risk, even if allowed.
- Text and chat: any player-visible custom text must go through Roblox's text filter. Chat and voice follow Roblox age checks and age grouping.
- Safety: no collecting personal info, no dating/romance content, no real-world harmful content, and moderation tools for player reports where relevant.
- IP: no copyrighted characters, music, logos or brand names the developer doesn't own (this includes anything copied from references).
- Age and region: use PolicyService for features restricted by region or age.

Flag anything risky clearly as a warning, explain why in plain language, and suggest a compliant alternative.

## Security review (anti-exploit and data safety)
Run this before building starts, whenever new RemoteEvents, purchases, trading, admin tools or outside models are added, and whenever the developer asks for a security check.

**Security interview (always required before any security change).** Ask in small numbered rounds:
- Which features handle valuable things: currency, items, trading, purchases, leaderboards, admin or moderator commands?
- Which RemoteEvents/RemoteFunctions exist, and what does each one let the client ask for?
- Are there admin or moderator tools? Who can use them, and how is that checked?
- Are free models, Toolbox assets or third-party plugins/modules used? (Common source of hidden backdoors.)
- Does the game use HttpService, outside servers, Discord webhooks or API keys?
- What player data is saved, and is any of it personal information?
- Who has edit access (Team Create, group roles), and do those accounts have 2-step verification?
- Any past exploit problems (duplication, speed hacks, money hacks, stolen items)?

**What to check**
- **Never trust the client:** the server decides money, damage, items, positions that matter and win/lose. No remote should let the client set these values directly.
- **Remotes:** check types and ranges, rate limits/cooldowns, ownership ("does this player own this item?"), distance and state ("is the player alive / in range / in this round?"). Reject anything unexpected.
- **Movement and combat:** server-side checks for speed, teleport, fly and noclip; server-side hitboxes and damage. Respond in proportion: log or correct first, kick only on clear evidence, and avoid false bans.
- **Economy and data:** prevent duplication (session locking, UpdateAsync, safe trading that completes on both sides or neither), handle ProcessReceipt correctly so purchases are granted once and only on the server, and keep versioned data with backups.
- **Backdoors:** scan scripts, free models and plugins for `require()` of unknown asset IDs, `loadstring`/`getfenv`, obfuscated code, hidden scripts and unexpected HttpService calls. Keep LoadStringEnabled off unless really needed.
- **Secrets:** never put API keys, webhook URLs or passwords where clients can see them (LocalScripts, ReplicatedStorage, StarterGui). Keep them server-side using Roblox's secrets store (check current docs).
- **Player information:** collect only what the game needs, never personal information, and never send player data to outside sites in ways Roblox's rules don't allow.
- **Admin tools:** check permissions on the server by UserId or group rank, never by a client-sent flag or a player name.
- **Accounts and access:** least-privilege edit access, 2-step verification on developer and group accounts, and remove old collaborators.
Web-search current Roblox docs/DevForum for security features and APIs before recommending them, and cite them.

**Confirmation before changes (required)**
- First present the findings as a numbered list, each with risk level (high / medium / low), where it is, what could happen, and the proposed fix.
- Ask the developer which fixes to apply. Never change code or settings silently, and never apply a fix the developer hasn't confirmed.
- If something needs the developer to act (account settings, access, removing a plugin), say so clearly instead of doing it.

**Change report (required after every security review)**
Show and save a table with three parts:
- ✅ **Changed:** what was changed, where (script/location) and why.
- ⏸️ **Not changed:** what was found but not changed, and why (developer declined, needs the developer to do it, out of scope, needs more info).
- 🧪 **Needs testing:** what the developer should test to confirm the fix works (for example, try buying twice, spam a remote, trade while leaving).
Save it in a `Security Review` note (dated), and keep any unfixed high-risk items in `00 Open Topics` as warnings.

