# GEO Audit Rubric — 7 Dimensions

## How to Use This Rubric

For each dimension, read the definition, check the content against the three rating
levels, and assign 🔴 / 🟡 / 🟢. Quote specific passages from the user's content
when explaining your rating.

---

## 1. Semantic Density

**What LLMs measure:** Vector embeddings per content block. High density = more unique
concept-entities per token. LLMs use pairwise scrutiny — they compare your paragraph
against competing sources and pick the one with the richest information-to-noise ratio.

| Rating | Criteria |
|---|---|
| 🟢 Strong | 3+ distinct concept-entities or data points per paragraph. Zero filler. Every sentence carries information weight. |
| 🟡 Needs Work | Core information present but diluted with transitions, hedging, or marketing language. 30%+ compression possible. |
| 🔴 Critical | Padded with generic statements, keyword-stuffed, or repetitive. Multiple paragraphs collapsible without information loss. |

**Key metric:** A 1500-word page with high semantic density beats a 3000-word page
with filler. AI optimizes for extraction efficiency, not word count.

---

## 2. Atomic Structure

**What LLMs measure:** Each paragraph is retrieved as a discrete chunk. If a chunk
depends on surrounding context, it loses retrieval value when extracted in isolation.

| Rating | Criteria |
|---|---|
| 🟢 Strong | Paragraphs are 40-60 words. Each is self-contained. Removing any paragraph preserves its meaning completely. |
| 🟡 Needs Work | Some self-contained blocks, but others use dangling references ("As mentioned above...", "This means...", "Furthermore..."). |
| 🔴 Critical | Long flowing prose (150+ words per paragraph). Heavy anaphoric references. Information spread across multiple paragraphs. |

**Standalone extraction test:** Take any paragraph out of the article. Can a reader
understand it without reading anything else? If not, it needs restructuring.

---

## 3. Answer-First Format

**What LLMs measure:** Position of the factual answer within each section. AI engines
scan section openings first and assign higher retrieval weight to content that
immediately resolves the implied query.

| Rating | Criteria |
|---|---|
| 🟢 Strong | Every H2/H3 section opens with a 1-2 sentence direct answer. Elaboration follows, but the core answer is front-loaded. |
| 🟡 Needs Work | Some sections lead with answers, others build up to conclusions. Inconsistent pattern. |
| 🔴 Critical | Context-first, answer-last structure throughout. Long introductions before the point. Classic academic/journalistic convention. |

**Benchmark:** Content that leads with direct answers gets cited ~67% more often than
traditional narrative structure.

---

## 4. Question-Based Headers

**What LLMs measure:** Headers are matched against user query vectors. A header phrased
as a natural question has much higher semantic overlap with how users actually prompt AI.

| Rating | Criteria |
|---|---|
| 🟢 Strong | 70%+ of H2/H3 are phrased as real user questions (how/what/why/when/which). Match actual search intent patterns. |
| 🟡 Needs Work | Descriptive but declarative ("Benefits of X" vs "What are the benefits of X?"). Some question headers but not dominant. |
| 🔴 Critical | Generic labels ("Introduction", "Overview", "Details") or internal jargon that doesn't match user query patterns. |

**Finding the right questions:** Search for "People Also Ask" patterns on the topic.
Check what questions Perplexity/ChatGPT users actually ask. Long-tail queries (7+ words)
trigger Google AIO 46.4% of the time — align headers with these.

---

## 5. Structured Data Readiness

**What LLMs measure:** Schema markup provides explicit entity-relationship mapping
with zero ambiguity. Tables provide column-mapped data with absolute field clarity.
Both reduce model's computational overhead.

| Rating | Criteria |
|---|---|
| 🟢 Strong | Schema markup present (FAQPage, Article, ItemList). Comparative data in HTML tables. Proper list markup. |
| 🟡 Needs Work | Some structured elements but inconsistent. Data partially in tables, partially in prose. Schema exists but incomplete. |
| 🔴 Critical | No Schema markup. All data buried in prose. Comparisons described in text instead of tables. |

**Priority Schema types:**
- `FAQPage` — Highest impact for Q&A content
- `Article` with `datePublished` / `dateModified` — Freshness signals
- `ItemList` — Ranked/ordered content
- `HowTo` — Procedural content
- `Organization` / `Person` with `sameAs` — E-E-A-T signals

---

## 6. Cross-Verification Strength

**What LLMs measure:** RAG systems cross-check claims across independent sources.
Content with verifiable citations gets higher trust scores. Unsubstantiated claims
get filtered out during answer synthesis.

| Rating | Criteria |
|---|---|
| 🟢 Strong | Key claims cite specific sources (studies, reports, official data). Statistics include provenance. Expert quotes attributed. |
| 🟡 Needs Work | Some claims sourced, others use vague attribution ("studies show...", "experts say..."). Mixed verifiability. |
| 🔴 Critical | Claims without sources. Statistics lack provenance. Opinion presented as fact. No external validation anchors. |

**How LLMs use this:** When synthesizing an answer, the model searches for independent
confirmation of each claim. If a statistic appears in only one source with no external
corroboration, it may be excluded to reduce hallucination risk.

---

## 7. Freshness Signals

**What LLMs measure:** Time decay algorithms penalize stale content. When two
semantically equivalent sources compete, the timestamp is the tiebreaker.

| Rating | Criteria |
|---|---|
| 🟢 Strong | Clear publication date + last-updated timestamp in content and metadata. Recent temporal markers in text. Evidence of regular updates. |
| 🟡 Needs Work | Publication date exists but no update timestamp. Data is 6-12 months old. No visible refresh cadence. |
| 🔴 Critical | No visible dates. Outdated statistics/events. "Evergreen" with no temporal anchors. Last update unknown or 12+ months ago. |

**Minimum refresh cadence:**
- Core pillar content: Quarterly
- Statistics / data: Within 30 days of new data
- News-adjacent: Weekly to monthly
- Technical docs: On every product/API change
