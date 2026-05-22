# Claude Skills

A collection of high-quality Claude Code custom commands for professional-grade AI assistance.

## Skills Included

| Command | Description |
|---------|-------------|
| `/research` | PhD-grade scientific research from papers, books, and blogs |
| `/coding` | Bug-free, production-ready code with full edge-case analysis |
| `/website` | Full-cycle website design, development, and launch |
| `/marketing-content` | Concise marketing strategy and content generation |
| `/do-marketing` | Content fine-tuning and social media publishing (with approval gate) |
| `/document` | Professional document generation for any format or audience |

## Installation

### Option 1: Project-level (apply to one project)

Copy the `.claude/commands/` directory into your project root:

```bash
cp -r .claude/commands/ /path/to/your-project/.claude/commands/
```

### Option 2: Global (apply to all Claude Code sessions)

Copy the command files into your global Claude config:

```bash
cp .claude/commands/*.md ~/.claude/commands/
```

> Create the directory first if it doesn't exist: `mkdir -p ~/.claude/commands`

## Usage

In any Claude Code session, invoke a skill with its slash command:

```
/research [topic]
/coding [task description]
/website [project description]
/marketing-content [product/topic]
/do-marketing [content to refine and post]
/document [document type and purpose]
```

## Skill Details

### `/research`
Conducts PhD-dissertation-quality research. Synthesizes peer-reviewed papers, preprints, books, and technical sources. Outputs: executive summary, literature review, key findings, methodology analysis, controversies, gaps, and references.

### `/coding`
Senior engineer approach to coding. States edge cases before writing, applies a self-review checklist, and delivers complete runnable implementations with known limitations documented.

### `/website`
End-to-end website workflow: requirements → wireframes/design → code → pre-launch checklist → deployment guide. Requires user approval at each phase before proceeding.

### `/marketing-content`
Creates focused marketing strategies and platform-ready content. Delivers positioning, channel mix, 90-day plan, and content batches with hooks, copy, and CTAs. No filler words or vague advice.

### `/do-marketing`
Takes draft content, refines it per platform (LinkedIn, Twitter/X, Instagram, Facebook, email), presents a formatted approval package, and only publishes after explicit approval.

### `/document`
Generates professional documents of any type: specs, SOPs, proposals, whitepapers, reports, user guides. Always outlines structure first, then writes full document with consistent formatting.

## Customization

Each skill file is a plain Markdown file. Edit it to:
- Adjust output format or structure
- Add brand voice guidelines
- Change default platforms or frameworks
- Add domain-specific constraints

## Contributing

Pull requests welcome. Keep skill files focused on one job, and test them in Claude Code before submitting.

## License

MIT
