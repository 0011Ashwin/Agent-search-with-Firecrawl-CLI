---
name: research
description: Research topics using Firecrawl CLI and create a cited Markdown report. Use this skill when the user asks to research, investigate, analyze, compare, or gather current information from the web.
---

# Research Skill

When the user asks to research a topic, perform web research using the Firecrawl CLI.

## Workflow

### 1. Understand the request

Identify:

- The research topic
- Important constraints
- Whether current/latest information is required
- Specific technologies, companies, products, people, or sources mentioned

### 2. Find relevant sources

Use Firecrawl to search for relevant web pages.

Aim for 5–10 high-quality sources when possible.

Prefer:

1. Official documentation
2. Primary sources
3. Research papers
4. Reputable technical publications
5. Trusted news and industry sources

### 3. Scrape the sources

Use the Firecrawl CLI to retrieve clean Markdown content from the relevant pages.

Do not rely only on search-result snippets when the actual page can be scraped.

### 4. Analyze the information

For each source:

- Extract important facts
- Extract useful data points
- Identify technical details
- Identify limitations
- Compare claims with other sources
- Identify outdated or uncertain information

If sources disagree, explicitly mention the disagreement.

### 5. Create the report

Create a directory if necessary:

research/

Save the final report as:

research/[topic].md

Use this structure:

# Research: [Topic]

## Executive Summary

Provide a concise summary of the most important findings.

## Key Facts and Data

List the important facts, statistics, technical details, and findings.

## Different Perspectives

Explain meaningful differences between sources, approaches, or opinions.

## Contradictions and Uncertainty

Clearly identify:

- Conflicting information
- Unverified claims
- Outdated information
- Missing information

## Practical Takeaways

Explain what the research means in practical terms.

## Sources

For every source include:

- Page title
- Website
- URL
- What the source contributed

## Further Questions

End with exactly 3 useful questions that could be investigated next.

### Citation Rules

Always cite sources.

Never present uncertain information as fact.

If two sources disagree, explicitly state the disagreement.

Prefer primary sources over secondary sources.

For technical topics, prioritize official documentation and original research.

### Output Rules

The final result must be a clean Markdown report.

Do not include large amounts of raw scraped content.

Do not copy entire web pages.

Summarize and analyze the information instead.