# AI Search Platform Mechanics

Quick lookup for platform-specific evaluation. When auditing content, check which
platforms the user cares about and evaluate against that platform's specific signals.

---

## Google AI Overviews (AIO)

**Trigger rates by query type:**
- "Why" queries → ~60% trigger (highest)
- Yes/No boolean → ~57%
- Definition queries → ~47%
- Long-tail 7+ words → ~46%
- Navigation / single keyword → <10%

**Key mechanisms:**

**NavBoost** — Reranking driven by user interaction logs (clicks, pogo-sticking,
dwell time). Poor historical engagement = demoted from AIO ingestion. Traditional
UX metrics still matter on Google even in the GEO era.

**Query Fan-Out** — Complex prompts decomposed into parallel sub-queries across
text, images, video transcripts. Content that ranks across multiple sub-topics of
a fan-out sees geometric citation probability increases.

**Hard prerequisite:** 99.5% of AIO-cited sources already rank in organic top 10.
Baseline SEO health is the entry ticket — GEO without it is ineffective on Google.

**When AIO appears:** Traditional organic CTR drops from ~15% to ~8%. Being in
the AI summary is mathematically more valuable than traditional top-10 ranking.

**What to recommend:**
- Maintain Core Web Vitals and technical SEO as foundation
- Build content clusters covering multiple sub-aspects (fan-out coverage)
- Optimize for "why" and long-tail question formats
- Multi-modal content (text + images + video transcripts)

---

## Perplexity AI

**Key mechanisms:**

**L3 Entity Reranking** — Three-layer ML filter. When query involves a specific
entity, initial results are filtered for topic authority and factual accuracy.
Documents below threshold are discarded entirely — system re-retrieves from scratch.
Content must show extreme semantic alignment, comprehensive explanations with
synonymous rephrasing and concrete examples.

**Manual Domain Boosts** — Algorithmic bonuses to high-authority domains: Amazon,
GitHub, LinkedIn, major academic repositories. Presence on these = chain authority.

**Memory Networks** — Interconnected clusters of relevant pages score higher
collectively than isolated pages. Interlinked topical content > standalone articles.

**Freshness + YouTube Sync** — Aggressive time-decay for trending topics. When a
webpage title matches a trending YouTube query, rapid visibility boost occurs
(cross-platform behavioral signal validation).

**What to recommend:**
- Extreme semantic depth: comprehensive explanations, multiple phrasings, examples
- Build interlinked content clusters (memory network advantage)
- Maintain presence on boosted domains (GitHub, LinkedIn, academic publications)
- For trending topics: align titles with rising YouTube search queries
- Every claim must be independently verifiable (L3 demands it)

---

## SearchGPT (OpenAI)

**Key mechanisms:**

**Conversational Continuity** — Optimized for multi-turn dialogue. Tracks entity
and intent state across follow-up questions. Content supporting extended exploration
gets preferential treatment.

**Reasoning-First Synthesis** — GPT-4/5 + o3 reasoning models evaluate logical
coherence and argumentative structure, not just keyword relevance.

**Bing Index Dependency** — Relies on Bing's underlying index. Site speed, Core
Web Vitals, mobile compatibility are prerequisites — Bing crawler must process the
page before the LLM can synthesize from it.

**Format Preferences** — Strong preference for lists, data tables, structured
examples. These reduce token overhead during parsing and reorganization.

**What to recommend:**
- Structure as natural Q&A: question-based subheadings + immediate factual answers
- Long-form but zero filler — extreme fact density required
- Lists and tables extensively (reduces model parsing cost)
- Verify Bing indexing: submit sitemap to Bing Webmaster Tools
- Support multi-turn exploration: sections lead naturally to deeper questions

---

## Microsoft Copilot

**Key mechanisms:**

**Semantic Chunk Parsing** — Pages broken into small structured semantic chunks,
each evaluated independently. Content must be chunk-friendly: discrete, self-contained
paragraphs with clear topic boundaries.

**Search Context Windows** — Strict limits on how many source chunks influence the
answer. Mathematically forces out secondary resources. Only the most semantically
dense, most cross-verified paragraphs survive.

**Device-Intent Mapping** (from 37.5M conversation analysis):
- Mobile → Health, advice, local search. Strategy: quick, scannable solutions.
- Desktop (business hours) → Technical, coding, financial queries. Strategy: deep,
  rigorous, mathematically precise documentation.

**Stricter thresholds for finance/tech** — Higher cross-verification requirements
for financial and technical datasets.

**What to recommend:**
- Atomic paragraphs that score well as individual extracted chunks
- Maximum semantic density per chunk — every sentence carries weight
- For tech/finance: rigorous evidence chains with multiple independent citations
- Device-specific optimization: mobile = scannable, desktop = depth
- HTML table markup for all comparative/numerical data

---

## Cross-Platform Technical Checklist

These benefit visibility on ALL platforms:

1. **llms.txt** at domain root — Markdown format. H1 = org name, blockquote = brand
   summary, H2 for Core/Optional resources. Point to `.md` versions of pages.
   Optional: `llms-full.txt` concatenating all core content for single-pass ingestion.

2. **Schema Markup** — FAQPage, Article (datePublished/dateModified), ItemList,
   HowTo, Organization/Person with sameAs.

3. **Robots.txt** — Allow: OpenAIbot, ClaudeBot, PerplexityBot, Bingbot.
   Blocking = invisible to AI search.

4. **Markdown alternatives** — For key pages, provide `.md` versions alongside HTML.

5. **Sitemap** — XML sitemap to Google Search Console + Bing Webmaster Tools.
   Include `lastmod` dates.

6. **Freshness infrastructure** — Automated datePublished/dateModified timestamps
   in Schema and visible text.
