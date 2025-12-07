# 🎯 Danny's Hit List

**A curation of the very best tools and resources**

**Purpose:** Structured, curated GitHub repos for AI-assisted development.  
**Owner:** @dannymcmillan  
**Last Updated:** 7 December 2025

---

## What Is This?

A **quality-filtered library** of GitHub repositories organised by domain. Designed for **AI assistants** (Claude Code, GitHub Copilot) to reference when you need tools, dependencies, or starting points.

### Why It Exists

Instead of:
- Copy/pasting links from Perplexity
- Digging through Notion exports
- Re-researching the same tools

You say:
```
"Check Danny's Hit List for MCP servers"
"What Amazon SP-API tools do we have?"
```

---

## Quick Usage

**From Copilot/Claude:**
```
"Check our hit list for MCP servers that handle web scraping"
"Find Amazon seller tools from Danny's Hit List"
"What TikTok automation tools do we have curated?"
```

**From Mobile (Copilot):**
When you find something useful, say:
```
"Add this to our inbox: [repo link] - [what it does]"
```
Then it gets reviewed and sorted into the right domain.

---

## Domains

| Domain | File | What's In It |
|--------|------|--------------|
| **Claude Code** | `domains/claude-code.yml` | Claude SDK, extensions, proxy tools |
| **MCP Servers** | `domains/mcps.yml` | Model Context Protocol servers (74k⭐ official repo) |
| **Amazon Seller** | `domains/amazon-seller.yml` | SP-API wrappers (best: python-amazon-sp-api 609⭐) |
| **TikTok/Video** | `domains/tiktok.yml` | FFmpeg, Whisper, yt-dlp, TTS tools |

---

## Curation Thresholds

Domain-specific quality criteria:

| Domain | Minimum Stars | Activity | Notes |
|--------|---------------|----------|-------|
| Claude/MCPs | 100+ general, 30+ niche | 6 months | Active ecosystem |
| Video/TikTok | 200+ | 12 months | Mature tools |
| Amazon Seller | **20+** | 12 months | Niche vertical, fewer options |
| Official repos | Any | Any | Always included |

---

## Current Count

| Domain | Repos |
|--------|-------|
| Claude Code | 3 |
| MCPs | 2 |
| Amazon Seller | 1 |
| TikTok/Video | 6 |
| **Total** | **~12-17** |

This is a **lean, quality-first list** - not a dump of everything on GitHub.

**Quick Score:** Count ✅ signals. 4-5 = Strong, 3 = Good, 2 = Acceptable, <2 = Skip

---

## File Format

All domain files use YAML:

```yaml
# domains/example.yml
domain: example
description: What this category covers
min_stars: 200
last_curated: 2025-12-07

items:
  - name: owner/repo-name
    url: https://github.com/owner/repo-name
    description: One-line description of what it does
    stars: 1500
    updated: 2025-11
    license: MIT
    tags: [tag1, tag2, tag3]
    use_case: When would you use this
    notes: Optional notes or gotchas
```

---

## Workflow: Adding New Items

### 1. Quick Add (Mobile/On-the-go)
Add to `inbox/pending.yml`:
```yaml
- url: https://github.com/example/repo
  found: 2025-12-07
  context: "Found while researching TikTok automation"
```

### 2. Review & Curate
Run through criteria checklist, then move to appropriate domain file.

### 3. Reject
If it doesn't meet criteria, add to `inbox/rejected.yml` with reason.

---

## Folder Structure

```
curated-resources/
├── README.md           # This file
├── CRITERIA.md         # Detailed curation rules
├── domains/
│   ├── claude-code.yml
│   ├── mcps.yml
│   ├── amazon-seller.yml
│   ├── tiktok.yml
│   ├── automation.yml
│   └── video-production.yml
└── inbox/
    ├── pending.yml     # Items awaiting review
    └── rejected.yml    # Items that didn't make the cut
```

---

## Maintenance Schedule

- **Weekly:** Review inbox, curate pending items
- **Monthly:** Verify top items still active, remove stale entries
- **Quarterly:** Full audit of all domains

---

## Integration with AI Tools

### Claude Code
Add to your `CLAUDE.md`:
```markdown
## Resource Library
Check `curated-resources/domains/` for pre-vetted tools before researching new options.
```

### GitHub Copilot
Copilot will automatically index this repo if it's in your workspace or linked repository.

---

## Contributing

See `CONTRIBUTING.md` for how to add items from mobile, via Copilot, or manually.
