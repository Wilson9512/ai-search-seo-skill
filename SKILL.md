---
name: ai-search-seo-analyst
description: >
  Analyze and upgrade content for AI search engine visibility (GEO - Generative Engine Optimization).
  Triggers when the user provides an article file (.txt, .md, .html), outerHTML snippet,
  or URL and asks to optimize it for AI search engines like ChatGPT, Perplexity,
  Google AI Overviews, or Copilot. Also triggers on: "AI SEO", "GEO audit",
  "answer engine optimization", "AI visibility", "optimize for Perplexity/ChatGPT",
  "LLM-ready", "AI citation", "upgrade article for AI search", semantic density analysis,
  llms.txt setup, or any request to make content more citable by AI systems.
  The user MUST provide content (file, URL, or pasted text) for this skill to activate.
---

# AI Search SEO Analyst

Make content citable by AI search engines. This skill audits articles against
how LLMs actually retrieve and rank sources, then produces concrete upgrade actions.

## Input Requirements

This skill activates when the user provides **at least one** of:

| Input type | How to handle |
|---|---|
| `.txt` / `.md` / `.html` file path | Read from `/mnt/user-data/uploads/` or the path given |
| Pasted text / outerHTML | Analyze directly from conversation context |
| URL | `web_fetch` the URL, extract main content |
| Multiple URLs (competitor comparison) | `web_fetch` each, run audit side-by-side |

If the user only describes a topic without providing content, ask them to share
the actual article first. No content = no audit.

## Workflow

### 1. Ingest & Parse

Extract the article's raw content. Identify:
- Title, headings structure (H1/H2/H3 hierarchy)
- Paragraph count, average paragraph length
- Presence of tables, lists, Schema markup
- Publication date and update timestamps (if visible)
- Outbound citations / source references

### 2. Audit (7 Dimensions)

Read **`references/audit-rubric.md`** for the full scoring criteria.

Score each dimension as 🔴 Critical / 🟡 Needs Work / 🟢 Strong:

1. Semantic Density
2. Atomic Structure
3. Answer-First Format
4. Question-Based Headers
5. Structured Data Readiness
6. Cross-Verification Strength
7. Freshness Signals

### 3. Platform Research (web_search)

Use `web_search` to gather current context. Suggested queries:

- `{article topic} site:perplexity.ai` — check if topic already has AI answers
- `GEO generative engine optimization best practices {current_year}`
- `{brand or domain} AI search visibility` — check brand's current AI presence
- `{article topic} latest data {current_year}` — find fresher stats to recommend

Scale searches to complexity: 2-3 for a quick audit, 5-8 for deep analysis.

### 4. Platform-Specific Scoring

Read **`references/platforms.md`** for each engine's mechanics.

Evaluate the content against the user's target platforms.
If the user hasn't specified, default to all four: Google AIO, Perplexity, SearchGPT, Copilot.

### 5. Generate Upgrade Report

Read **`templates/report-template.md`** for the output structure.

For each 🔴 and 🟡 item, provide:
- The **original text** (quote the specific passage)
- The **upgraded version** (concrete rewrite)
- **Why** — which platform mechanism this addresses

Read **`references/upgrade-patterns.md`** for rewrite patterns and the
technical infrastructure checklist (llms.txt, Schema, robots.txt).

### Output Format

- **Default**: Conversational analysis in chat (for quick audits)
- **If user asks for a document**: Use the `docx` skill to produce a formal report
- **If user asks for markdown**: Output using the report template structure
