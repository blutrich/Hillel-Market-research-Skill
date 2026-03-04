# Platform-Specific Search Strategies

## Reddit
Best for: Raw, unfiltered user experiences. People share failures and real numbers here.

**Search patterns:**
- `site:reddit.com {topic} "we use" OR "we built" OR "our team" OR "in production"`
- `site:reddit.com {topic} "revenue" OR "saved us" OR "increased" OR "reduced"`
- `site:reddit.com {topic} "lessons learned" OR "mistake" OR "what worked"`
- Subreddits to target: r/startups, r/SaaS, r/smallbusiness, r/entrepreneur, r/programming, r/webdev, r/devops, r/ExperiencedDevs

**Filtering signal from noise:**
- Prioritize posts with 10+ upvotes (indicates community validation)
- Look for detailed comments over top-level hype posts
- "Ask HN"-style discussion threads are gold
- Ignore promotional posts (check if OP has a product link)

## X/Twitter
Best for: Real-time sentiment, founder stories, build-in-public threads.

**Search patterns:**
- `site:twitter.com {topic} "we shipped" OR "launched" OR "built this" OR "case study"`
- `site:twitter.com {topic} "ARR" OR "MRR" OR "revenue" OR "customers"`
- `{topic} (thread OR "1/") "built" OR "shipped" -giveaway -promote`

**Filtering signal from noise:**
- Look for threads (multi-tweet stories) over single tweets
- Prioritize accounts with < 50k followers (less likely to be influencers selling courses)
- Build-in-public accounts often share real metrics
- Ignore tweets that end with a CTA to buy something

## LinkedIn
Best for: Enterprise/B2B use cases, professional outcomes, company announcements.

**Search patterns:**
- `site:linkedin.com {topic} "case study" OR "results" OR "implemented" OR "deployed"`
- `site:linkedin.com {topic} "enterprise" OR "Fortune 500" OR "our company"`

**Filtering signal from noise:**
- Look for specific numbers and outcomes (not vague "game-changer" posts)
- Posts from CTOs/VPs of Engineering carry more weight than consultants
- Company announcement posts > personal opinion posts
- Ignore "hot take" engagement-bait posts

## Hacker News
Best for: Technical depth, honest critique, startup stories.

**Search patterns:**
- `site:news.ycombinator.com {topic} "Show HN" OR "Ask HN" OR "we built"`
- `site:news.ycombinator.com {topic} "production" OR "customers" OR "revenue"`
- Use Algolia HN search: `https://hn.algolia.com/?q={topic}`

**Filtering signal from noise:**
- "Show HN" posts with 50+ points indicate real traction
- Comment threads often contain the real insights (not the post itself)
- Look for follow-up "Show HN" posts (indicates sustained usage, not just a weekend project)

## Product Hunt
Best for: New products, early traction signals, market validation.

**Search patterns:**
- `site:producthunt.com {topic}`
- Look for products with 100+ upvotes

**Filtering signal from noise:**
- Check if product is still active (many PH launches die within months)
- Look at comments for real user feedback
- Maker comments often reveal business metrics

## Blogs & Case Studies
Best for: Detailed technical implementations, ROI analysis.

**Search patterns:**
- `{topic} "case study" "results" -template -download`
- `{topic} "how we" OR "why we" "built" OR "switched" OR "adopted"`
- `{topic} "lessons learned" "production" OR "scale"`

**Filtering signal from noise:**
- First-party case studies (company blogs) > third-party summaries
- Look for specific metrics, timelines, and team sizes
- Ignore listicles ("Top 10 ways to...")
- Technical blogs with code snippets indicate real usage
