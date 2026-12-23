# Firecrawl Web Research Skill.

This repository is a small, reusable web-research workflow for Claude Code. It defines a custom `research` skill that instructs Claude Code to use the Firecrawl CLI to find and scrape web sources, analyze the material, and save a cited Markdown report under `research/`.

The goal is to turn a research request into an organized, source-backed report without manually opening and copying content from many pages. The repository contains the skill instructions and example research reports; it does **not** contain a standalone application, scraper implementation, or command-line program.

## What the project does

When asked to investigate a topic, the skill guides Claude Code through these steps:

1. Clarify the topic, constraints, requested recency, and any named technologies or sources.
2. Find roughly 5–10 relevant, high-quality web pages when possible. It prioritizes official documentation, primary sources, research papers, and reputable publications.
3. Use Firecrawl CLI to retrieve clean Markdown from the selected pages rather than relying only on search snippets.
4. Compare the sources, extract key facts and technical details, and identify limitations, uncertainty, outdated information, and disagreements.
5. Summarize and analyze the findings in a new report at `research/[topic].md`, creating the `research/` directory if needed.

The skill requires citations, prefers primary sources, and says not to present uncertain claims as facts or copy entire pages. The report format is:

- **Executive Summary**
- **Key Facts and Data**
- **Different Perspectives**
- **Contradictions and Uncertainty**
- **Practical Takeaways**
- **Sources** (title, website, URL, and what the source contributed)
- **Further Questions** (exactly three questions)

## Repository contents

```text
.
├── .claude/
│   └── skills/
│       └── research/
│           └── SKILL.md
├── research/
│   ├── ai-coding-assistants.md
│   └── my-research-1.md
└── README.md
```

- [`SKILL.md`](.claude/skills/research/SKILL.md) contains the `research` skill's metadata, source-selection guidance, workflow, and report requirements. Claude Code can use it when the user explicitly invokes the skill or asks for matching research work.
- [`research/ai-coding-assistants.md`](research/ai-coding-assistants.md) and [`research/my-research-1.md`](research/my-research-1.md) are existing research outputs. They illustrate the repository's purpose; they are not source code or required inputs to the skill.
- `README.md` explains how to set up and use the workflow.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), run from this repository or another project where the skill is available.
- Node.js and npm, if needed to install the Firecrawl CLI.
- A Firecrawl account and API key with access to the CLI's search and scrape features.
- Internet access to Firecrawl and the source websites.

Firecrawl usage is subject to the account's plan, API limits, and the availability of the requested websites. Claude Code is responsible for orchestrating the workflow; this repository does not include a separate runtime or dependency manifest.

## Setup

1. Clone the repository and open its root directory in Claude Code.
2. Install and authenticate the Firecrawl CLI using the [official Firecrawl documentation](https://github.com/mendableai/firecrawl). The existing setup uses:

   ```sh
   npm install -g firecrawl
   ```

3. Make the Firecrawl API key available to the Claude Code process. For the current PowerShell session:

   ```powershell
   $env:FIRECRAWL_API_KEY = "your_firecrawl_api_key"
   ```

   For Bash or Zsh:

   ```sh
   export FIRECRAWL_API_KEY="your_firecrawl_api_key"
   ```

   Use your normal secure secret-storage method if the key needs to persist. Never commit API keys, tokens, or other credentials to the repository.
4. Start Claude Code from the repository root so it can discover `.claude/skills/research/SKILL.md`.

The skill file describes the research process; the Firecrawl CLI performs the web search and page scraping. Keep the CLI installed and the API key available in the environment in which Claude Code runs.

## Run a research task

Ask Claude Code to research a topic. For example:

```text
/research "agentic workflows" — explain how teams implement them and which tools they use.
Focus on practical examples, cite sources, and save the report in research/agentic-workflows.md.
```

Or use a normal natural-language request:

```text
Research current AI coding assistants. Compare their main features, pricing,
and documented limitations. Prefer official sources and save a cited Markdown
report in research/ai-coding-assistants.md.
```

The skill uses `research/[topic].md` as its default output pattern. Include a short, filesystem-safe topic name in the request when you want a specific filename. Review the report before relying on its conclusions, especially for fast-changing subjects, disputed claims, or important decisions.

## Adding research reports

- Save new reports under `research/` and use descriptive filenames such as `research/agentic-workflows.md`.
- Follow the report structure in `SKILL.md` so findings are easy to scan and compare.
- Include source titles, publishers, direct URLs, and a short note describing each source's contribution.
- Clearly mark uncertainty, conflicting claims, and information that may be out of date.
- Summarize source material in your own words; do not paste entire scraped pages into a report.
- Do not add API keys, private account information, or other secrets to reports or repository configuration.

## Scope and limitations

- This repository provides instructions for a Claude Code skill; it does not implement its own search engine, browser, scraper, report renderer, or scheduled job.
- Research quality depends on the sources Firecrawl can find and retrieve, the available API quota, and Claude Code's synthesis. Search results are not exhaustive.
- A cited source supports traceability, but citations do not guarantee that a claim is correct, current, or independently verified.
- The skill asks for 5–10 sources when possible; fewer may be used if the topic is narrow or suitable pages are unavailable.
- Research files are saved in the working tree. Review and commit them deliberately; the skill does not publish reports or push repository changes.

## Troubleshooting

| Symptom | Things to check |
| --- | --- |
| Claude Code does not use the research workflow | Start Claude Code in the repository root, confirm `.claude/skills/research/SKILL.md` exists, or invoke `/research` explicitly. |
| Firecrawl CLI is unavailable | Install the CLI and confirm its executable is on the `PATH` used by Claude Code. |
| Firecrawl authentication fails | Confirm `FIRECRAWL_API_KEY` is set in the environment of the Claude Code process and that the key is valid. Do not paste the key into a committed file. |
| A page cannot be scraped | Try an official or alternate source, and note inaccessible pages or missing evidence in the report. |
| Research is incomplete or contradictory | Ask for additional sources, narrower scope, or a follow-up investigation. The report should explicitly retain unresolved contradictions and uncertainty. |
