# References and 3D assets

## References (always required, after the interview)
Ask the developer to add references so the vision is clear. Ask for at least:
- one **art style** reference (how the game should look),
- one **gameplay** reference (a game or video that plays like it),
- one **UI** reference (screens or layout they like).
More is better: concept art, sketches, map drawings, mood boards, screenshots, and AI-generated images.

For every image or link the developer gives:
- Describe what you see, and what to take from it (style, colours, layout, feel) and what to leave out.
- List any errors in the image (wrong details, AI mistakes) so builders don't copy them.
- Flag anything that can't be copied into the game: other games' characters, logos, brand names, music or exact designs.
- Note mismatches with the interview answers (for example, a realistic image when the developer chose low-poly) and ask which one is right.
- Save it into the design notes (for Obsidian: copy to `Assets/References/` and embed with `![[file.png]]` in the right note with a short caption; if the vault is on the developer's computer, stage the file and commit it with the device tools).

If the developer has no references yet, help them make some: write ready-to-use prompts for an image generator (style, setting, palette, camera angle, "Roblox game screenshot"), suggest what to screenshot from similar games, or sketch a simple UI mockup if the session can make one. Don't move on until at least the art style reference is in.

## 3D models and assets – limits and the next step
Be honest with the developer: this skill is for planning, design, rules, security and scripting. It does **not** give the right tools to properly model, texture, rig or animate 3D assets, so don't promise finished, game-ready models from here.

Tell the developer this clearly the first time assets come up (art style, maps, characters, items, buildings), and again at the end of the pre-production checklist.

**What this skill can still help with**
- An **asset list** from the checklist: every model, prop, character, map piece, UI icon and effect needed for launch, with priority and the agreed art style.
- **Asset specs**: style rules (low-poly, cartoon, realistic...), colour palette, rough sizes and scale in studs, and Roblox import limits (check current Roblox docs for mesh and texture limits).
- Image-generator prompts and written descriptions for concept art.
- Simple blockouts made from Roblox parts or a Luau script, so gameplay can be tested before real models exist.
- Checking that imported assets fit the style, performance budget and Roblox rules (no copyrighted designs).

**Recommend a dedicated asset skill**
Suggest that the developer creates a separate skill just for making and improving game assets, used together with a 3D tool connected to Claude through MCP, for example:
- **Blender**, through a Blender MCP add-on/server, so Claude can create and edit models, materials and exports in Blender.
- **Roblox Studio's built-in MCP server**, so Claude can place, inspect and adjust assets and scripts inside Studio.
- Any other 3D or texture tool that offers an MCP connection.
Explain that a skill doesn't "train" Claude: it's a set of saved instructions. The asset skill should hold the developer's own rules (art style, poly and texture budgets, naming, export settings, Studio import steps, review checklist), and the MCP connection gives Claude the actual tools.

Safety note for the developer: MCP servers and add-ons run on their own computer, so only install ones from trusted sources, read what they can access, and keep Blender and Studio projects backed up. Search for the current, official setup steps before recommending a specific one.

Log the asset list and specs in an `Asset List` note, and add "Set up asset skill + 3D tool MCP" to `00 Open Topics` until the developer has done it or decided not to.

