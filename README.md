# Claude Skills

Six production-quality [Claude Agent Skills](https://github.com/anthropics/skills) for research, coding, web development, marketing, and document generation. Built to the official `SKILL.md` open standard supported by Claude Code, Claude.ai, the Claude API, and other compatible tools.

## Skills

| Skill | Folder | Description |
|-------|--------|-------------|
| Deep Research | `deep-research/` | PhD-dissertation-quality research from academic papers, preprints, and books |
| Coding | `coding/` | Bug-free, production-ready code with edge-case analysis and security checks |
| Website Builder | `website-builder/` | Full-cycle website design, development, and deployment |
| Marketing Content | `marketing-content/` | Focused marketing strategy and platform-ready content generation |
| Social Publisher | `social-publisher/` | Content fine-tuning and social media publishing with approval gate |
| Doc Generator | `doc-generator/` | Professional documents of any type — specs, SOPs, proposals, whitepapers |

## Installation

### Option A: Project-level (one project only)

```bash
cp -r .claude/skills/ /path/to/your-project/.claude/skills/
```

### Option B: Global (all Claude Code sessions)

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/* ~/.claude/skills/
```

### Option C: Install a single skill

```bash
mkdir -p ~/.claude/skills/deep-research
cp .claude/skills/deep-research/SKILL.md ~/.claude/skills/deep-research/SKILL.md
```

## Usage

Skills activate in two ways:

**Auto-activation**: Claude detects when a task matches a skill's description and loads it automatically. For example, asking "research the latest on transformer attention mechanisms" will trigger `deep-research`.

**Manual invocation**: Type the skill name as a slash command in Claude Code:

```
/deep-research quantum computing error correction
/coding implement a rate limiter in Python
/website-builder build a SaaS landing page for a productivity app
/marketing-content launch strategy for a B2B developer tool
/social-publisher [paste your draft content here]
/doc-generator technical specification for a REST API
```

> `social-publisher` has `disable-model-invocation: true` — Claude will not auto-activate it because it has side effects (posting to social media). You must invoke it manually.

## Skill Details

### `deep-research`
Conducts systematic literature reviews at PhD level. Uses `WebSearch` and `WebFetch` to find and synthesize peer-reviewed papers, preprints, books, and technical sources. Outputs: executive summary, background, current state, key findings, methodology analysis, controversies, gaps, future directions, and APA references. Includes a `references/` folder with source databases and citation format guides.

### `coding`
Senior engineer approach to every task. Pre-coding checklist forces edge case analysis before writing. Applies a 10-point self-review checklist covering nulls, off-by-one errors, async bugs, resource leaks, injection vulnerabilities, and XSS. Delivers runnable code + edge cases handled + known limitations + test cases. Has `Read`, `Edit`, `Write`, `Bash` access.

### `website-builder`
Gated five-phase workflow: requirements → design approval → code → pre-launch checklist → deployment. Never skips a phase or proceeds without user sign-off. Targets Core Web Vitals green (LCP < 2.5s, CLS < 0.1, INP < 200ms). Covers Vercel, Netlify, Railway, Fly.io, and VPS deployment.

### `marketing-content`
Produces a complete marketing package: audience profile, positioning statement, key messages mapped to buyer journey stages, channel mix with rationale, 30/60/90 day action plan, and content pillars. Content generation includes hook, body, CTA, hashtags, and an A/B variant per piece. Uses `WebSearch` for current platform trends.

### `social-publisher`
Takes draft content → refines for platform → presents formatted approval package → posts only after explicit APPROVE. Supports LinkedIn, Twitter/X, Instagram, Facebook, and email. Has `disable-model-invocation: true` so it never activates automatically. Logs every post with timestamp and link.

### `doc-generator`
Outline-first workflow: always presents structure for approval before writing. Supports 10 document types. Applies precision rules (quantify everything, one term per concept, active voice). Every document gets a metadata block with title, type, audience, version, date, and status.

## Structure

```
.claude/skills/
├── deep-research/
│   ├── SKILL.md
│   └── references/
│       └── research-sources.md
├── coding/
│   └── SKILL.md
├── website-builder/
│   └── SKILL.md
├── marketing-content/
│   └── SKILL.md
├── social-publisher/
│   └── SKILL.md
└── doc-generator/
    └── SKILL.md
```

## Format

Each skill follows the [Agent Skills open standard](https://github.com/anthropics/skills):
- Folder name in `kebab-case` matching the `name` field
- `SKILL.md` (case-sensitive) with YAML frontmatter
- Optional `scripts/`, `references/`, and `assets/` folders
- Progressive loading: Claude sees name + description (~100 tokens) first; full SKILL.md loads only when the skill is relevant

## Customization

Every `SKILL.md` is plain Markdown. Edit it to:
- Add brand voice or company-specific guidelines
- Change default output formats
- Restrict or expand `allowed-tools`
- Add domain-specific constraints or terminology

## Contributing

PRs welcome. Each skill must:
- Follow the `SKILL.md` frontmatter spec (name, description required)
- Stay under 500 lines in the SKILL.md body
- Have a clear, testable use case
- Include `allowed-tools` appropriate to the task

## License

MIT
