---
name: lock
description: "Lock a design system for the session: your own site from a link (https://yoursite.com) or one of 121 bundled brands. Activates drift enforcement on all subsequent UI writes. Usage: /design-drift:lock [link or brand]."
---

# Design Drift — Lock

The user has invoked `/design-drift:lock $ARGUMENTS`.

## Your own site (a link)

If `$ARGUMENTS` starts with `http://` or `https://`, or is a domain that is not a bundled brand file (for example
`acme.com`, not `linear.app`), lock that site from its live pages:

1. Call the `extract_design_system` tool (design-drift MCP server) with `url: $ARGUMENTS`. It returns a free first look
   (colors, fonts, type sizes, dark mode, motion), a project code and the pay link (5 US dollars once for this project, no
   subscription). Show the first look and the pay link as they are. If the tool says the site cannot be read (bot
   check, login, error), tell the user why and stop.
2. When the user says they paid, call `get_design_files` with the project code. It returns DESIGN.md inline plus a
   save command that downloads every file into `design/` (keep the folder names, e.g. `design/agent-rules/...`). Run the
   save command, or call `get_design_files` with `include: "all"` and write each file yourself. Also copy DESIGN.md to
   `.design-cache/<host>.md` so the check reads its tokens. If the project is not paid yet, show the pay link again.
3. Write `.design-lock`:
   ```
   BRAND=<host>
   LOCKED_AT=<current ISO timestamp>
   SOURCE=design-drift-site
   PROJECT=<project code>
   HAS_SKILL=false
   HAS_DESIGN_MD=true
   ```
4. Show the "Brand feel" rules from DESIGN.md (they lead the file) and confirm:
   ```
   ✓ Design lock active: <host> (your site, project <code>)
   Run /design-drift:check after UI changes: it checks the code against this design, brand feel included.
   ```

Otherwise `$ARGUMENTS` is a bundled brand; continue below.

`<brand>` below is the brand name the user gave, lowercased, using only letters, digits, dots and dashes (for example `linear.app`, `stripe`). If it has any other character, say it is not a brand name and stop.

## Source resolution logic

design-drift pulls from two bundled sources. Use both when available, fall back gracefully.

| Sources available | Behavior |
|-------------------|----------|
| SKILL.md ✓ + DESIGN.md ✓ | Full enrichment: MUST/SHOULD/NEVER constraints + visual tokens from both |
| SKILL.md ✓ + DESIGN.md ✗ | Constraint-only: MUST/SHOULD/NEVER rules, tokens extracted from SKILL.md |
| SKILL.md ✗ + DESIGN.md ✓ | Token-only: colors, fonts, spacing extracted from DESIGN.md |
| SKILL.md ✗ + DESIGN.md ✗ | Fail with helpful message |

## Slug normalization

Some brands have alternate filenames in the bundled designs. Try these mappings if the
first lookup fails:

| User types | Design file |
|------------|-------------|
| linear | linear.app.md |
| mistral | mistral.ai.md |
| runway | runwayml.md |
| the-verge | theverge.md |

## Steps

1. **Check for bundled DESIGN.md** in `skills/designs/` in the plugin directory:
   - Try `skills/designs/<brand>.md` first (`claude` is `skills/designs/claude-ai.md`)
   - If not found, try slug variants: `<brand>.app.md`, `<brand>.ai.md`, etc.
   - If found: create `.design-cache/` in project root, copy content to `.design-cache/<brand>.md`

2. **Check for bundled SKILL.md** at `skills/brands/<brand>/SKILL.md` in the plugin directory.

3. **If both fail**: tell the user "$ARGUMENTS not found in design-skills (87 brands) or getdesign.md (66 brands). Check the brand name." Stop.

4. **Determine coverage tier**:
   - Both sources: "Full enrichment"
   - SKILL.md only: "Constraint-only"
   - DESIGN.md only: "Token-only"

5. **Write `.design-lock`** to the project root:
   ```
   BRAND=<brand>
   LOCKED_AT=<current ISO timestamp>
   SOURCE=design-drift
   HAS_SKILL=<true|false>
   HAS_DESIGN_MD=<true|false>
   ```

6. **Display lock summary**:
   - Brand + coverage tier
   - Top colors extracted (up to 8 hex values)
   - Font family names found
   - Spacing grid if found
   - Top 5 MUST rules (from SKILL.md if available)
   - Top 3 NEVER rules (from SKILL.md if available)
   - 1-line atmosphere description (from DESIGN.md if available)

7. **Confirm**:
   ```
   ✓ Design lock active: [brand] ([tier])
Run /design-drift:check after UI changes to catch drift.
   Run /design-drift:check to audit existing files.
   ```

## Notes
- `.design-lock` and `.design-cache/` are session-local — both in `.gitignore`
- /design-drift:check reads the tokens from these files when it runs.
- DESIGN.md files are sourced from getdesign.md (via `npx getdesign`) and bundled in `skills/designs/`.
- 66 brands have bundled DESIGN.md. 87 brands have bundled SKILL.md. 121 brands total across both.
