---
name: market-research
description: |
  Conduct market research on any topic by searching and analyzing real success stories, use cases, and experiences from across the web (Reddit, X/Twitter, LinkedIn, HackerNews, ProductHunt, blogs).

  Use when the user wants to:
  - Research a market, trend, or technology adoption ("research vibe coding for businesses")
  - Find real use cases and success stories for a topic
  - Understand what's working in a space (not just hype)
  - Classify use cases by company size, industry, or outcome
  - Conduct competitive intelligence or market analysis
  - Run /market-research or says "market research" about any topic

  Triggers on: market research, research use cases, success stories, what's working, who's using, adoption, real-world examples, case studies, competitive analysis, market analysis.
---

# Market Research

Research any topic across the web, extract real stories (not hype), and produce a classified report.

## Workflow

### Phase 1: Search

Load Tavily tools via `ToolSearch` query `+tavily`. Run 4-6 parallel searches using `tavily_search` with `search_depth: "advanced"`:

Replace `{topic}` with user's research topic:

1. `{topic} site:reddit.com "we use" OR "we built" OR "in production"`
2. `{topic} site:twitter.com "shipped" OR "built" OR "launched"`
3. `{topic} site:news.ycombinator.com "Show HN" OR "Ask HN"`
4. `{topic} site:linkedin.com "case study" OR "implemented" OR "deployed"`
5. `{topic} "case study" "how we" OR "why we" results`
6. `{topic} "success story" OR "lessons learned" OR "real-world"`

Use `tavily_extract` on the top 5-10 most promising URLs for full content. For deeper dives, use `tavily_research` with: "What are real-world examples of {topic} being used successfully by businesses?"

For platform-specific query patterns and noise filters, read `references/search-strategies.md`.

### Phase 2: Filter

**KEEP** results that have:
- Specific metrics (revenue, time saved, cost, team size)
- First-person accounts ("we built", "our team", "I deployed")
- Technical detail (architecture, stack, implementation)
- Named company or product
- Failure stories with lessons

**DISCARD** results that are:
- Generic listicles ("Top 10 ways to...")
- CTA-ending posts selling courses/products
- Vague hype ("game-changer", "revolutionary", "the future")
- Rehashed press releases
- Influencer engagement bait

### Phase 3: Classify

Extract per finding:

| Field | Values |
|-------|--------|
| Source | Platform + URL |
| Company/Person | Who reported |
| Company Size | Enterprise (500+) / SMB (50-500) / Startup (<50) / Solo |
| Industry | Tech, Finance, Healthcare, E-commerce, Education, etc. |
| Use Case Type | Internal tools, customer-facing, automation, prototyping, etc. |
| Tools Used | Specific tools/platforms mentioned |
| Outcome | Quantified result or qualitative assessment |
| Key Quote | Most insightful direct quote |
| Confidence | High (verified metrics) / Medium (credible account) / Low (anecdotal) |

### Phase 4: Report

Output this structure:

```markdown
# Market Research: {Topic}
**Date:** {date} | **Sources:** {count} across {platforms} | **Validated findings:** {count}

## Executive Summary
3-5 sentences on key patterns.

## Key Patterns
- Pattern 1
- Pattern 2
- Pattern 3

## Findings by Company Size

### Enterprise (500+)
| Company | Industry | Use Case | Tools | Outcome | Source |
|---------|----------|----------|-------|---------|--------|

### SMB (50-500)
[same format]

### Startup (<50)
[same format]

### Solo/Freelancer
[same format]

## Use Case Breakdown
| Use Case Type | Count | Typical Size | Common Tools |
|---------------|-------|-------------|--------------|

## Notable Quotes
> "Quote" — Person, Company (source)

## What's NOT Working
Failure patterns and disappointments found.

## Gaps & Opportunities
Areas with demand signals but few success stories.

## All Sources
URLs with brief descriptions.
```

Save to `{topic-slug}-market-research-{YYYY-MM-DD}.md` in current directory.

## Tips

- If a platform returns thin results, broaden by removing `site:` restriction
- Always search for failure stories too — often more valuable
- Use `tavily_extract` to go deeper on any specific finding
- For niche topics, favor general queries over platform-specific ones
