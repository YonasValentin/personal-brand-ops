# personal-brand-ops

A Claude Code skill that runs the entire playbook for building a personal brand that converts customers — not just one that racks up views.

<p align="left">
  <a href="https://github.com/sponsors/YonasValentin">
    <img src="https://img.shields.io/badge/Sponsor_on_GitHub-30363D?style=for-the-badge&logo=github-sponsors&logoColor=EA4AAA" alt="Sponsor on GitHub" />
  </a>
  <a href="https://www.buymeacoffee.com/YonasValentin">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" />
  </a>
  <img src="https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Skill" />
</p>

---

## What this is

A complete operating system for personal brand strategy, packaged as a Claude Code skill. When the skill activates, Claude stops giving generic advice and starts running specific plays from a coherent methodology.

The plays come from one consistent worldview: *branding is the intentional pairing of relevant things, done consistently. Brand is what the audience inherently associates you with as a result.* Everything downstream follows from that.

If you've ever consumed brand content for hours, taken notes, and still felt stuck — this is the difference. The frameworks aren't theory. They're worksheets, decision matrices, hiring funnels, and stage-specific playbooks you can run this week.

## Why this exists

Most personal brand advice fails for the same reason: it gives identical playbooks to a creator at 5k followers and a CEO at 5M. The plays that work at 50k will quietly kill a 5M brand. The plays that work at 5M will burn out a 50k creator inside a month.

This skill knows the difference. It identifies your audience-size stage first, then loads the right reference file and hands you the right worksheet.

## Who this is for

- Founders building a personal brand alongside their company
- Creators trying to convert audience into actual customers
- Operators running (or about to build) a media team
- Anyone who's hit a content ceiling and can't figure out why

## What's inside

| Component | Count | Purpose |
|---|---|---|
| Reference docs | 6 | Loaded on demand — keep SKILL.md lean |
| Asset templates | 21 | Fill-in-the-blank worksheets ready to use today |
| Named frameworks | 40+ | Indexed for fast lookup in `frameworks-index.md` |
| Stage-aware playbooks | 4 | 0-100k, 100k-1M, 1M-10M, 10M+ |
| Lines of content | ~4,300 | Across all references and assets |

The skill is structured for progressive disclosure. SKILL.md (the entry point) is under 200 lines and tells Claude which reference to load based on what you're asking. The heavy material stays out of context until you need it.

## The methodology in 60 seconds

Four pillars, one strategic spine.

**Pillar 1 — Brand.** Reverse engineer from the outcome. Use the Brand Journey Framework (4 questions) to surface what you actually want, then derive what you need to be known for to get there. Layer in the 3 Levers of Positioning (contrarian beliefs, delivery, wrapping paper) and Non-Negotiables that every piece of content must reinforce.

**Pillar 2 — Content.** Pick one medium and run with it. Prioritize 2-3 platforms (Eye of Sauron pattern, one focus at a time). Use the Accordion Method: high volume early to discover what your audience calls quality, then compress effort into higher-investment pieces. Distribute via Waterfall, report performance as multipliers (not absolute views), and bake experimentation into the calendar.

**Pillar 3 — Team.** Hire to remove bottlenecks, never to fill an org chart. The Content Director is the critical Stage 2 hire. Maker/Manager schedule protects deep work. Stage-based org charts show what your team should look like at every audience-size stage.

**Pillar 4 — Monetize.** Trust is the currency that precedes the transaction. Three prerequisites before any monetization move. Five paths, one offer stack progression, and a trust audit you run on every decision.

**The spine — Audience-size stages.** The same question gets four different answers depending on whether you're at 0-100k, 100k-1M, 1M-10M, or 10M+. The skill always identifies your stage before recommending anything.

## Install

This is a Claude Code skill. You need [Claude Code](https://claude.com/claude-code) installed first.

**Option 1: Download the packaged skill**

Grab `personal-brand-ops.skill` from the [releases page](https://github.com/YonasValentin/personal-brand-ops/releases) and double-click to install.

**Option 2: Clone into your skills directory**

```bash
git clone https://github.com/YonasValentin/personal-brand-ops.git \
  ~/.claude/skills/personal-brand-ops
```

That's it. The skill auto-registers. Start a new Claude Code session and it's available.

## Try it

The skill activates on phrases like:

- "Help me figure out my personal brand"
- "What should I post on YouTube"
- "Should I hire an editor or an agency"
- "My content isn't converting — what am I missing"
- "How do I scale from 100k to 1M followers"
- "Build me a 30/60/90 day onboarding plan for a Content Director"

It will identify your stage, surface the right framework, and hand you a fillable worksheet from `assets/`.

### Sample exchange

> **You:** I'm at 80k followers on LinkedIn and my engagement is stalling. I want to add YouTube but feel overwhelmed.

> **Claude (with skill active):** You're at the end of Stage 1, transitioning into Stage 2. Adding a second platform now is fine, but only if you're willing to put one on maintenance mode while you build the other. Before YouTube, let's check two things: (1) Is your LinkedIn cadence sustainable without you burning out? (2) Have you identified your Signature Formats — the 2 repeatable + 1 enjoyable that you'd run for the next two years? If yes, here's the Waterfall Distribution Matrix you'd use to extract YouTube content from your LinkedIn pillar pieces...

That kind of response. Specific. Stage-aware. With a worksheet ready.

## Frameworks included (partial list)

- Brand Journey Framework (4-question reverse engineering)
- 3 Levers of Brand Positioning
- Brand Story Framework (Catalyst / Core Truth / Proof)
- Two-Column Differentiation Breakdown
- Niche-Adjacent Topic Expansion
- Non-Negotiables for Your Brand
- 80/20 Interest Stacking
- Signature Formats Worksheet
- Storytelling Framework (Hook / Problem / Journey / Lesson / CTA)
- Recurring Series Builder (6-step)
- Waterfall Distribution Method
- The Accordion Method (cadence)
- The Multiplier Sheet (performance reporting)
- Top 10% Audit
- Filming Environment Playbook
- Sh*t You Don't Like Log
- Content Hackathon Playbook
- 70/20/10 Experimentation Rule
- The 4Rs Job Description Framework
- Content Director JD Template
- 6-Stage Hiring Funnel
- Try-Out System
- FTE vs Contractor vs Agency Decision Matrix
- 30/60/90 Onboarding Framework
- Effective 1:1 Template
- Maker/Manager Schedule
- Stage-Based Media Team Org Charts
- Offer Stack Progression
- Trust Audit
- The Decade Frame

The full index is in `references/frameworks-index.md`.

## What this skill won't do

- It won't promise virality. Vanity metrics are noise; conversions are signal.
- It won't tell you to "be authentic" without specifics. Every framework here has a worksheet.
- It won't cover paid acquisition, SEO, or visual design. Use specialized skills for those.
- It won't sell you on anything. The methodology is here, free, complete.

## Project structure

```
personal-brand-ops/
├── SKILL.md                          # Entry point, routing, principles
├── references/
│   ├── audience-size-stages.md       # The strategic spine
│   ├── brand.md                      # Pillar 1
│   ├── content.md                    # Pillar 2
│   ├── team.md                       # Pillar 3
│   ├── monetize.md                   # Pillar 4
│   └── frameworks-index.md           # Quick lookup
├── assets/                           # 21 fillable worksheets
│   ├── brand-journey-worksheet.md
│   ├── 3-levers-of-positioning-worksheet.md
│   ├── recurring-series-builder.md
│   ├── media-team-org-charts-by-stage.md
│   └── ...
└── README.md
```

## How to customize for your business

The skill is opinionated by design. If you disagree with a framework, fork it. Most of the references are markdown — editing is straightforward.

Common customizations:
- Swap example brands in `references/brand.md` for ones in your industry
- Adjust compensation ranges in `assets/content-director-job-description-template.md` to your market
- Add a new platform (e.g., Threads, Bluesky) to `references/content.md`

If you build something useful on top of this, open a PR. I'll merge anything that strengthens the methodology without diluting it.

## Roadmap

Things I'm considering for v2:

- A `paid-acquisition.md` reference for the moment in Stage 3 when ads start to matter
- A `crisis-comms.md` playbook for when things go wrong publicly
- B2B vs B2C variants for several frameworks
- Diagrams for the maker/manager schedule and org charts

Open an issue if you want one of these prioritized, or if there's a gap you'd fill.

## Contributing

PRs welcome. The bar for merge is:
- Doesn't contradict the foundational definition of branding
- Adds a real framework, worksheet, or improvement (not just a wording tweak)
- Stays in the existing voice — direct, specific, opinionated

For typos, broken links, or formatting fixes, just open the PR. No issue needed.

## Sponsor

If this skill saves you hours or unlocks a hire that pays for itself, consider sponsoring. It funds continued maintenance and new features.

<p align="left">
  <a href="https://github.com/sponsors/YonasValentin">
    <img src="https://img.shields.io/badge/Sponsor_on_GitHub-30363D?style=for-the-badge&logo=github-sponsors&logoColor=EA4AAA" alt="Sponsor on GitHub" />
  </a>
  <a href="https://www.buymeacoffee.com/YonasValentin">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" />
  </a>
</p>

GitHub Sponsors is the best way to fund ongoing work. Sponsors get first input on the roadmap and early access to new frameworks. Buy Me a Coffee is great for a one-off tip if the skill helped you with something specific.

## Other skills I've built

- **[llm-council](https://github.com/YonasValentin/llm-council)** — Pressure-test any decision through 5 AI advisors with anonymous peer review
- **[guardian](https://github.com/YonasValentin/guardian)** — Pre-install security scanner for Claude Code packages

## License

MIT. Use it, fork it, build on it, sell what you make from it. Attribution is appreciated but not required.

## Keywords

claude-code · claude-skill · personal-brand · content-strategy · creator-economy · brand-building · media-team · content-marketing · ai-skill · founder-marketing · content-operations · brand-positioning · creator-tools
