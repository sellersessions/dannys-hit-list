# Contributing to Curated Resources

This guide explains how to add new items to the resource library, especially from mobile devices using GitHub Copilot.

---

## Quick Add (Mobile/On-the-Go)

When you find a useful repo while researching, tell Copilot:

```
Add to our curated-resources inbox:
- URL: https://github.com/owner/repo-name
- Description: What it does
- Context: Why you found it / what you were researching
```

Copilot will add it to `inbox/pending.yml` for later review.

---

## Full Add (Desktop/Manual)

### Step 1: Check Criteria

Before adding, verify the repo meets these thresholds:

**General Tools:**
- 200+ stars
- Updated within 6 months
- Has MIT/Apache-2.0/BSD license
- README with examples

**Niche/Specialized:**
- 50+ stars
- Updated within 12 months
- Any OSS license
- Basic documentation

**Official Tools:**
- Always included regardless of stars

### Step 2: Find the Right Domain File

| If it's about... | Add to... |
|------------------|-----------|
| Claude SDK, extensions | `domains/claude-code.yml` |
| MCP servers | `domains/mcps.yml` |
| Amazon selling | `domains/amazon-seller.yml` |
| TikTok, video | `domains/tiktok.yml` |
| Workflow automation | `domains/automation.yml` |
| Unsure | `inbox/pending.yml` |

### Step 3: Add the Entry

Use this format:

```yaml
- name: owner/repo-name
  url: https://github.com/owner/repo-name
  description: One-line description of what it does
  stars: 500+
  updated: 2025-12
  license: MIT
  tags: [tag1, tag2, tag3]
  use_case: When would you use this
  notes: Optional notes or gotchas
```

### Step 4: Commit

```bash
git add domains/filename.yml
git commit -m "Add owner/repo-name to domain-name"
git push
```

---

## Rejecting Items

If a repo doesn't meet criteria:

1. Add to `inbox/rejected.yml`:
```yaml
- url: https://github.com/owner/repo-name
  reviewed: 2025-12-07
  reason: low_stars | inactive | no_license | poor_docs | abandoned | duplicate
  notes: Optional explanation
```

2. This helps avoid re-reviewing the same repo later.

---

## Copilot Prompts for Research

Use these prompts to find new tools:

**Find MCP servers:**
```
Search GitHub for MCP servers with 100+ stars updated in last 6 months
```

**Find Amazon tools:**
```
Search GitHub for Amazon SP-API libraries with good documentation
```

**Find TikTok tools:**
```
Search GitHub for TikTok video automation tools
```

**Check a specific repo:**
```
Review github.com/owner/repo - does it meet our curation criteria?
Stars? Last updated? License? Documentation quality?
```

---

## Maintenance Schedule

- **Weekly:** Review `inbox/pending.yml`, sort items
- **Monthly:** Verify top items still active
- **Quarterly:** Full audit, remove stale entries

---

## AI Integration Tips

### Claude Code
Reference in your `CLAUDE.md`:
```markdown
## Resources
Check `curated-resources/domains/` for vetted tools before researching alternatives.
```

### GitHub Copilot
Copilot automatically indexes this repo. Ask:
```
What MCP servers do we have for web scraping?
Find TikTok tools from our curated list
```

---

## Questions?

If unsure whether something belongs, add it to `inbox/pending.yml` with your question in the notes field.
