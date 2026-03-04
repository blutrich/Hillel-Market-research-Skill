# Market Research Skill for Claude Code

A Claude Code skill that conducts market research on any topic by searching and analyzing **real success stories** from across the web — filtering out hype and marketing fluff to surface what's actually working.

## What It Does

Given a research topic (e.g., "vibe coding for businesses"), this skill:

1. **Searches** Reddit, X/Twitter, LinkedIn, HackerNews, ProductHunt, and blogs using Tavily MCP
2. **Filters** results to keep only real experiences (first-person accounts, specific metrics, named companies) and discard hype
3. **Classifies** each finding by company size (Enterprise/SMB/Startup/Solo), industry, use case type, tools used, and outcomes
4. **Generates** a structured markdown report with executive summary, findings tables, notable quotes, failure patterns, and opportunity gaps

## Example Usage

```
/market-research vibe coding for businesses
```

Or naturally:
```
"Research what AI coding tools are actually working for enterprise teams"
"Find real success stories of low-code platforms in fintech"
"Who's using cursor/copilot in production and what are the results?"
```

## Output

A markdown file saved to your current directory:

```
vibe-coding-for-businesses-market-research-2026-03-04.md
```

Containing:
- **Executive Summary** — Key patterns in 3-5 sentences
- **Findings by Company Size** — Tables for Enterprise, SMB, Startup, Solo
- **Use Case Breakdown** — Categorized with counts and common tools
- **Notable Quotes** — Direct quotes with attribution and sources
- **What's NOT Working** — Failure patterns and disappointments
- **Gaps & Opportunities** — Demand signals without success stories yet
- **All Sources** — Every URL analyzed

## Prerequisites

### 1. Claude Code CLI

Install Claude Code (Anthropic's CLI for Claude):

```bash
npm install -g @anthropic-ai/claude-code
```

Requires Node.js 18+. See [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code) for setup.

### 2. Tavily MCP Server

This skill requires the [Tavily MCP server](https://docs.tavily.com/documentation/mcp) for web search and extraction.

**Get a Tavily API key (free tier available):**
1. Sign up at [tavily.com](https://www.tavily.com/)
2. Get your API key from the dashboard

**Add Tavily MCP to Claude Code:**

Add to your `~/.claude/settings.json` (or project `.claude/settings.json`):

```json
{
  "mcpServers": {
    "tavily": {
      "command": "npx",
      "args": ["-y", "tavily-mcp@latest"],
      "env": {
        "TAVILY_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

Or use the Claude Code CLI:
```bash
claude mcp add tavily -- npx -y tavily-mcp@latest
```

Then set the env var:
```bash
export TAVILY_API_KEY="your-api-key-here"
```

### 3. Install the Skill

Copy the skill into your Claude Code skills directory:

```bash
# Clone this repo
git clone https://github.com/blutrich/Hillel-Market-research-Skill.git

# Copy to your skills directory
cp -r Hillel-Market-research-Skill ~/.claude/skills/market-research
```

Or manually:
```bash
mkdir -p ~/.claude/skills/market-research/references
# Copy SKILL.md and references/search-strategies.md to the above directory
```

## Skill Structure

```
market-research/
├── SKILL.md                          # Main skill instructions
└── references/
    └── search-strategies.md          # Platform-specific search patterns & noise filters
```

| File | Purpose |
|------|---------|
| `SKILL.md` | Core workflow: search → filter → classify → report |
| `references/search-strategies.md` | Detailed query patterns for Reddit, X, LinkedIn, HN, ProductHunt, blogs. Signal-vs-noise filtering rules per platform. |

## How It Works (Under the Hood)

### Search Phase
Runs 4-6 parallel Tavily searches across platforms using targeted queries that surface real experiences (e.g., `site:reddit.com "we built" OR "in production"` rather than generic searches).

### Filter Phase
Applies strict keep/discard rules:
- **Keep**: Specific metrics, first-person accounts, technical details, named companies, failure stories
- **Discard**: Listicles, course promotions, vague hype, press release rehashes, engagement bait

### Classify Phase
Each validated finding is tagged with: company size, industry, use case type, tools used, outcome, confidence level, and a key quote.

### Report Phase
Everything is assembled into a structured markdown report organized by company size, with summary tables and actionable insights.

## Customization

### Narrow the research scope
```
"Research vibe coding but only for enterprise fintech companies"
"Find success stories from the last 6 months only"
```

### Go deeper on a finding
After the initial report, ask:
```
"Go deeper on the Reddit thread about Company X"
"Extract more details from that HN discussion"
```

### Focus on failures
```
"Research what's NOT working with AI coding assistants in production"
```

## Tavily API Usage

The skill typically uses:
- **4-6 `tavily_search` calls** per research session (parallel)
- **5-10 `tavily_extract` calls** for promising URLs
- **0-1 `tavily_research` calls** for deep dives

Tavily's free tier includes 1,000 API credits/month — enough for ~50-100 research sessions.

## Contributing

Feel free to open issues or PRs. Areas for improvement:
- Additional platform-specific search strategies
- Better classification heuristics
- Output format variations (CSV, JSON, slides)
- Integration with other MCP tools (e.g., Slack for sharing reports)

## License

MIT
