# design-drift

> Lock your design system, from your own site or 121 brands. Stop AI drift.

**design-drift** is a Claude plugin that keeps AI agents on your design system: lock it once, Claude builds to it,
and `/design-drift:check` catches anything off the design.

```
ihlamury/design-skills   →   87 brands, MUST/SHOULD/NEVER constraint layer
VoltAgent/awesome-design-md  →   59 brands, visual atmosphere + token layer
design-drift             →   121 brands + your own site from a link, drift checks
```

## Install

```bash
claude --plugin-dir https://github.com/ihlamury/design-drift
# or
/plugin install design-drift@ihlamury
```

## Lock your own site

```bash
/design-drift:lock https://yoursite.com
```

Reads your live site and gives a free first look: colors, fonts, type scale, dark mode, motion. For $5 per project
(once, no subscription) you get the full design system: DESIGN.md led by **brand feel** rules measured from the site
(color discipline, contrast, heading voice, corners, depth, spacing, motion), Tailwind config (v3 and v4), design
tokens, CSS variables, and rules files for Claude Code, Cursor and Codex. After that, `/design-drift:check` flags
anything off the design or off the brand's feel, with the value to use.

The Design Drift server also works on its own as a connector in Claude.ai or any MCP client:
`https://design-drift.llmpreneur.com/mcp`. More at https://design-drift.llmpreneur.com

## Motion

`/design-drift:motion https://example.com` records every animation on the page frame by frame in a real browser:
entrances, hovers, scroll effects, loops, orbits, cursor effects and springs. The paid project ($5 once) adds MOTION.md
with exact timings, easing curves and springs, plus code to rebuild each one.

## Usage

```bash
/design-drift:lock https://yoursite.com   # lock your own site
/design-drift:lock linear      # lock a brand
/design-drift:check            # audit all UI files
/design-drift:diff src/Button.tsx  # token diff on one file
/design-drift:fetch cursor     # preview any brand's DESIGN.md
```

Once locked, run `/design-drift:check` after UI changes (or ask Claude to check) to catch drift.

## Brand coverage — 121 brands

### Full enrichment (25) — SKILL.md + DESIGN.md
airbnb · airtable · anthropic · apple · cal · discord · figma · framer · github · intercom · linear · miro · monzo · notion · openai · pinterest · posthog · raycast · resend · shopify · slack · spotify · stripe · supabase · vercel

### Constraint-only (62) — SKILL.md
amplitude · arc · ashby · awwwards · bear · beehiiv · brex · clerk · coda · codeium · convertkit · convex · copy-ai · craft · deel · descript · dribbble · front · ghost · gumroad · gusto · hugging-face · jasper · lattice · launchdarkly · lemonsqueezy · liveblocks · loom · loops · mailchimp · matter · mem · mercury · mixpanel · mobbin · n26 · neon · obsidian · paddle · pitch · plaid · planetscale · railway · ramp · readwise · replit · retool · rippling · robinhood · segment · shortcut · substack · superhuman · things · ticktick · tldraw · todoist · upstash · warp · webflow · weights-biases · wise

### Token-only (34) — DESIGN.md via awesome-design-md
binance · bmw · bugatti · clay · clickhouse · cohere · coinbase · composio · cursor · elevenlabs · expo · ferrari · ibm · lamborghini · lovable · meta · minimax · mintlify · mistral · mongodb · nike · renault · replicate · revolut · runway · sanity · sentry · spacex · tesla · the-verge · uber · voltagent · wired · zapier

## How it works

**1. Lock** — `/design-drift:lock stripe`
Fetches DESIGN.md from awesome-design-md → cached to `.design-cache/stripe.md`
Loads bundled SKILL.md constraint layer → `skills/brands/stripe/SKILL.md`
Writes `.design-lock` with brand + coverage tier

**2. Build** — Claude follows the locked design
`.design-lock` points Claude at the brand's SKILL.md and DESIGN.md while it writes UI

**3. Audit** — `/design-drift:check`
Scans all UI files, returns structured violation report, offers auto-fix

## Powered by

- [ihlamury/design-skills](https://github.com/ihlamury/design-skills) — 87 brands, constraint enforcement layer
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — 59 brands, DESIGN.md layer (MIT)

## License

MIT
