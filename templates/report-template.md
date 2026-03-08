# GEO Audit Report Template

Use this structure when outputting the upgrade report. Adapt section depth
to the audit scope (quick audit = shorter, deep analysis = full template).

---

## Report Structure

```markdown
# GEO Audit: [Article Title or URL]

**Audited:** [Date]
**Target platforms:** [Google AIO / Perplexity / SearchGPT / Copilot]
**Content type:** [Blog post / Product page / Documentation / Landing page]
**Word count:** [N words] | **Paragraphs:** [N] | **Avg paragraph length:** [N words]

---

## Score Summary

| Dimension | Rating | Key Issue |
|---|---|---|
| Semantic Density | 🔴/🟡/🟢 | [One-line summary] |
| Atomic Structure | 🔴/🟡/🟢 | [One-line summary] |
| Answer-First Format | 🔴/🟡/🟢 | [One-line summary] |
| Question-Based Headers | 🔴/🟡/🟢 | [One-line summary] |
| Structured Data | 🔴/🟡/🟢 | [One-line summary] |
| Cross-Verification | 🔴/🟡/🟢 | [One-line summary] |
| Freshness Signals | 🔴/🟡/🟢 | [One-line summary] |

**Overall GEO Readiness:** [🔴 Not Ready / 🟡 Partial / 🟢 Strong]

---

## Critical Fixes (🔴)

### [Dimension Name]: [Issue]

**Original:**
> [Quote the specific passage from the user's content]

**Upgraded:**
> [Show the rewritten version]

**Why this matters:** [Which platform mechanism this addresses, what changes in
citation probability]

[Repeat for each critical item]

---

## Improvements (🟡)

### [Dimension Name]: [Issue]

**Current:** [Describe what's there]
**Recommended:** [Specific action]
**Impact:** [Which platforms benefit and how]

[Repeat for each improvement item]

---

## Platform-Specific Notes

### [Platform Name]
- [Specific finding about how this content performs on this platform]
- [Targeted recommendation]

[Repeat for each target platform]

---

## Technical Infrastructure

[Only include if user's content is web-hosted]

- [ ] llms.txt deployed at domain root
- [ ] Article Schema with datePublished/dateModified
- [ ] FAQPage Schema for Q&A sections
- [ ] AI crawlers allowed in robots.txt
- [ ] Markdown alternative available for key pages
- [ ] XML sitemap with lastmod dates

---

## Recommended Update Cadence

| Content section | Refresh frequency | Next update by |
|---|---|---|
| [Section] | [Quarterly/Monthly/etc] | [Date] |
```

## Adaptation Rules

- **Quick audit** (user wants a fast take): Score Summary + Critical Fixes only
- **Standard audit**: Full template minus Technical Infrastructure (unless web content)
- **Deep analysis** (competitor comparison): Full template + competitor side-by-side scores
- **Chat format** (default): Use the template structure but present conversationally,
  not as a raw markdown document
