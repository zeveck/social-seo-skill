# Social & SEO Skill

A reusable skill for agentic coding assistants that implements comprehensive SEO and social sharing for any website — games, apps, blogs, portfolios, business sites, documentation, and more.

## What It Does

This skill guides an AI assistant through implementing:

- **Phase 1 (Essential)**: Meta tags, Open Graph, Twitter Cards, social card images, favicons, robots.txt, sitemap.xml
- **Phase 2 (Enhancement)**: JSON-LD structured data (templates for games, apps, blogs, portfolios, business, docs), share buttons with Web Share API, optional PWA with service worker
- **Phase 3 (Advanced)**: Shareable result/state links with encoded URL parameters

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (install this) |
| `reference.md` | Detailed reference guide with full code examples |

## Installation

### Claude Code

```bash
# Clone to your project
git clone https://github.com/zeveck/social-seo-skill.git

# Copy to your project's skill directory
mkdir -p .claude/skills/social-seo
cp social-seo-skill/SKILL.md .claude/skills/social-seo/
cp social-seo-skill/reference.md .claude/skills/social-seo/
```

Or install globally (available in all projects):

```bash
mkdir -p ~/.claude/skills/social-seo
cp social-seo-skill/SKILL.md ~/.claude/skills/social-seo/
cp social-seo-skill/reference.md ~/.claude/skills/social-seo/
```

**Usage:** Type `/social-seo` in Claude Code, optionally with `phase1`, `phase2`, or `phase3` argument.

---

### OpenAI Codex CLI

Add to your project's `AGENTS.md` or instruction file:

```bash
# Copy the skill content to your agents file
cat social-seo-skill/SKILL.md >> AGENTS.md
```

Or reference it in your Codex configuration:

```markdown
# AGENTS.md

## Available Skills

For SEO and social sharing implementation, follow the instructions in:
- [Social SEO Skill](https://github.com/zeveck/social-seo-skill/blob/main/SKILL.md)
```

**Usage:** Ask Codex to "implement social and SEO using the social-seo skill" or reference the instructions directly.

---

### Google Gemini CLI

Add to your project's instruction context:

```bash
# Create a skills directory
mkdir -p .gemini/skills

# Copy skill files
cp social-seo-skill/SKILL.md .gemini/skills/social-seo.md
cp social-seo-skill/reference.md .gemini/skills/social-seo-reference.md
```

Or include in your `GEMINI.md` project instructions:

```markdown
# GEMINI.md

## Skills

When implementing SEO and social sharing, follow:
@import .gemini/skills/social-seo.md
```

**Usage:** Ask Gemini to "run the social-seo skill" or "implement SEO following the social-seo instructions."

---

### Sourcegraph Amp

Add to your Amp workspace configuration:

```bash
# Create amp instructions directory
mkdir -p .amp/skills

# Copy skill files
cp social-seo-skill/SKILL.md .amp/skills/social-seo.md
cp social-seo-skill/reference.md .amp/skills/social-seo-reference.md
```

Reference in your `.amp/instructions.md`:

```markdown
# Amp Instructions

## Available Skills

### Social & SEO Implementation
For implementing SEO and social sharing, use the skill at:
.amp/skills/social-seo.md
```

**Usage:** Ask Amp to "implement social/SEO using the social-seo skill."

---

## Manual Usage (Any LLM)

For any AI coding assistant, you can paste the skill content directly:

1. Copy the contents of `SKILL.md`
2. Paste into your conversation with context like: "Follow these instructions to implement SEO for my project:"
3. Provide the required project information when prompted

## Requirements

- **Playwright browser control** (optional but recommended): Either Playwright MCP or Playwright CLI, for generating social card images via screenshots. Do NOT install Playwright from npm or write Playwright scripts.
- **ImageMagick** (optional): For converting PNG screenshots to optimized JPG

## What Gets Created

```
your-project/
├── index.html          # Updated <head> with meta tags
├── favicon.ico         # 32x32 legacy browser icon
├── icon.svg            # Scalable modern browser icon
├── apple-touch-icon.png # 180x180 iOS home screen
├── icon-192.png        # 192x192 Android/PWA (PWA only)
├── icon-512.png        # 512x512 PWA splash (PWA only)
├── social-card.jpg     # 1200x630 social preview
├── manifest.json       # PWA configuration (PWA only)
├── sw.js               # Service worker (PWA only)
├── screenshot-wide.png # 1280x720 PWA install preview (PWA only)
├── screenshot-mobile.png # 750x1334 PWA install preview (PWA only)
├── robots.txt          # Search engine instructions
└── sitemap.xml         # Page listing for search engines
```

## Information Needed

Before running the skill, gather:

| Information | Example | Used For |
|-------------|---------|----------|
| Site name | "My Site" | Title, OG tags |
| Site type | game, app, art/gallery, blog, personal, etc. | Structured data |
| Tagline | "A Short Tagline" | Meta description |
| Full description | 150-160 characters | Meta tags |
| Production domain | mysite.example.com | URLs |
| Brand/Author name | "My Studio" or "Jane Doe" | og:site_name |
| Primary color | #3b82f6 | theme-color |
| Secondary color | #1e40af | PWA background |

## License

MIT License - free to use, modify, and distribute. No warranty; use at your own risk.

## Contributing

Issues and PRs welcome at https://github.com/zeveck/social-seo-skill
