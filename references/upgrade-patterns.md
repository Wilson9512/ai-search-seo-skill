# Upgrade Patterns & Rewrite Examples

When generating upgrade recommendations, use these patterns. Always show the
original text alongside the upgraded version so the user sees exactly what changed.

---

## Pattern 1: Density Compression

Strip filler, compress to concept-entities only.

**Before (low density):**
> In today's rapidly evolving digital landscape, it's more important than ever
> to understand how search engines work. Many businesses are finding that their
> traditional approaches are no longer sufficient to maintain visibility online.

**After (high density):**
> AI search engines evaluate content through vector embeddings, scoring each
> paragraph on unique concept density per token. Pages with 3+ distinct entities
> per block consistently outperform longer, diluted alternatives in citation
> probability.

**What changed:** Removed generic opener ("rapidly evolving digital landscape"),
replaced with specific mechanism (vector embeddings, concept density per token)
and measurable claim (3+ entities per block).

---

## Pattern 2: Atomic Paragraph Split

Break dependent paragraphs into self-contained units.

**Before (context-dependent):**
> This approach has several advantages. Furthermore, it also reduces costs
> significantly. As mentioned earlier, the timeline for implementation is
> typically 3-6 months.

**After (atomic):**
> Microservice architecture reduces infrastructure costs by 30-40% compared
> to monolithic deployment.

> Implementation timeline for microservice migration averages 3-6 months
> for mid-size applications with 10-50 API endpoints.

**What changed:** Removed anaphoric references ("This approach", "As mentioned
earlier"), made each paragraph self-contained with explicit subject and data.

---

## Pattern 3: Answer-First Inversion

Move the answer from the end to the start of each section.

**Before (context-first):**
> ## Cloud Computing Benefits
> Cloud computing has been around since the early 2000s. Companies like Amazon
> pioneered the space with AWS in 2006. Over the years, adoption has grown
> steadily across industries. The main benefit is cost reduction of 30-40%.

**After (answer-first):**
> ## What are the main benefits of cloud computing?
> Cloud computing reduces infrastructure costs by 30-40% compared to on-premises
> deployment. Additional benefits include elastic scaling, global availability,
> and reduced maintenance overhead.
>
> AWS pioneered commercial cloud services in 2006, and enterprise adoption has
> since grown to 94% of businesses using at least one cloud service (Flexera 2024).

**What changed:** Question-based header, direct answer in first sentence,
supporting context follows with specific citation.

---

## Pattern 4: Header Question Conversion

Transform declarative headers into query-matching questions.

| Before (declarative) | After (question-based) |
|---|---|
| Benefits of React | What are the benefits of using React? |
| Pricing Overview | How much does [product] cost? |
| Installation | How do I install [product]? |
| Security Features | Is [product] secure? What security features does it offer? |
| Performance | How fast is [product] compared to alternatives? |
| Troubleshooting | How do I fix common [product] errors? |

**Why:** "Why" queries trigger Google AIO 59.8% of the time. Long-tail question
queries (7+ words) trigger at 46.4%. Declarative headers miss these entirely.

---

## Pattern 5: Prose → Table Conversion

Convert comparison prose into structured tables.

**Before (prose-buried data):**
> Plan A costs $29/month and includes 5 users with 10GB storage. Plan B is
> $79/month with 25 users and 100GB storage. Enterprise pricing starts at
> $199/month for unlimited users and 1TB storage.

**After (table):**

```html
<table>
  <thead>
    <tr><th>Plan</th><th>Price</th><th>Users</th><th>Storage</th></tr>
  </thead>
  <tbody>
    <tr><td>Plan A</td><td>$29/mo</td><td>5</td><td>10 GB</td></tr>
    <tr><td>Plan B</td><td>$79/mo</td><td>25</td><td>100 GB</td></tr>
    <tr><td>Enterprise</td><td>$199/mo</td><td>Unlimited</td><td>1 TB</td></tr>
  </tbody>
</table>
```

**Why:** LLMs assign higher confidence scores to table-formatted data because
column-field mapping is unambiguous. Prose-buried data forces extra inference
cycles, reducing selection probability.

---

## Pattern 6: Citation Hardening

Replace vague attribution with verifiable sources.

| Before (vague) | After (verifiable) |
|---|---|
| Studies show that... | A 2024 McKinsey report found that... |
| Experts recommend... | Dr. Jane Smith (Stanford CS) recommends... |
| It's widely known that... | According to IEEE Spectrum (March 2024)... |
| Research indicates... | A Nature study (doi:10.1038/...) demonstrated... |

**Why:** RAG systems cross-check claims across sources. Vague attribution
cannot be verified, so it gets filtered. Named sources with dates create
corroboration vectors that strengthen trust scoring.

---

## Pattern 7: Freshness Injection

Add temporal markers and current data references.

**Upgrades to apply:**
- Add visible "Last updated: [date]" near the top of the article
- Replace outdated statistics with current-year equivalents
- Add `dateModified` to Article Schema markup
- Include phrases like "As of Q1 2025..." or "The latest [year] data shows..."
- Reference recent events or developments in the field

---

## Technical Infrastructure Upgrades

When the user's content is on a website, recommend these technical fixes
as a separate section in the report:

**llms.txt setup:**
```markdown
# [Company Name]

> [One-line factual description of the company/site]

## Core Resources
- [Main Product/Service Page](https://example.com/product.md): Description
- [Pricing](https://example.com/pricing.md): Current pricing details
- [Documentation](https://example.com/docs.md): Technical documentation

## Optional
- [Blog](https://example.com/blog.md): Industry insights
- [Case Studies](https://example.com/cases.md): Customer success stories
```

**Schema markup template (Article):**
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Article Title",
  "datePublished": "2025-01-15",
  "dateModified": "2025-03-01",
  "author": {
    "@type": "Person",
    "name": "Author Name",
    "url": "https://example.com/about/author",
    "sameAs": ["https://linkedin.com/in/author"]
  },
  "publisher": {
    "@type": "Organization",
    "name": "Company Name"
  }
}
```

**FAQPage Schema template:**
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Question text here?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Direct answer text here."
      }
    }
  ]
}
```
