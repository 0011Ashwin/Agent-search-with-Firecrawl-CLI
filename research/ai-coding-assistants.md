> ## Documentation Index
>
> Fetch the complete documentation index at: [/docs/llms.txt](https://code.claude.com/docs/llms.txt)
>
> Use this file to discover all available pages before exploring further.

[Skip to main content](https://code.claude.com/docs#content-area)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

English

Search...

Ctrl KAsk Assistant

- [Claude Developer Platform](https://platform.claude.com/)
- [Claude Code on the Web](https://claude.ai/code)
- [Claude Code on the Web](https://claude.ai/code)

Search...

Navigation

Getting started

Overview

[Getting started](https://code.claude.com/docs/en/overview) [Build with Claude Code](https://code.claude.com/docs/en/agents) [Administration](https://code.claude.com/docs/en/admin-setup) [Configuration](https://code.claude.com/docs/en/settings) [Reference](https://code.claude.com/docs/en/cli-reference) [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) [What's New](https://code.claude.com/docs/en/whats-new) [Resources](https://code.claude.com/docs/en/legal-and-compliance)

### Getting started

- [Overview](https://code.claude.com/docs/en/overview)
- [Quickstart](https://code.claude.com/docs/en/quickstart)
- [Changelog](https://code.claude.com/docs/en/changelog)

### Core concepts

- [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Extend Claude Code](https://code.claude.com/docs/en/features-overview)
- [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)
- [Explore the context window](https://code.claude.com/docs/en/context-window)
- [Prompt caching](https://code.claude.com/docs/en/prompt-caching)

### Use Claude Code

- [Store instructions and memories](https://code.claude.com/docs/en/memory)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Manage sessions](https://code.claude.com/docs/en/sessions)
- [Common workflows](https://code.claude.com/docs/en/common-workflows)
- [Prompt library](https://code.claude.com/docs/en/prompt-library)
- [Best practices](https://code.claude.com/docs/en/best-practices)

### Platforms and integrations

- [Overview](https://code.claude.com/docs/en/platforms)
- [Remote Control](https://code.claude.com/docs/en/remote-control)
- Claude Code on the web

- Claude Code on desktop

- [Mobile](https://code.claude.com/docs/en/mobile)
- [Chrome extension](https://code.claude.com/docs/en/chrome)
- [Computer use (preview)](https://code.claude.com/docs/en/computer-use)
- [Visual Studio Code](https://code.claude.com/docs/en/vs-code)
- [JetBrains IDEs](https://code.claude.com/docs/en/jetbrains)
- Code review & CI/CD

- [Claude Code in Slack](https://code.claude.com/docs/en/slack)
- [Claude Tag](https://code.claude.com/docs/en/claude-tag)

## On this page

- [Get started](https://code.claude.com/docs#get-started)
- [What you can do](https://code.claude.com/docs#what-you-can-do)
- [Use Claude Code everywhere](https://code.claude.com/docs#use-claude-code-everywhere)
- [Next steps](https://code.claude.com/docs#next-steps)

Getting started

# Overview

Copy pageCopy page

Claude Code is an agentic coding tool that reads your codebase, edits files, runs commands, and integrates with your development tools. Available in your terminal, IDE, desktop app, and browser.

Copy pageCopy page

Claude Code is an AI-powered coding assistant that helps you build features, fix bugs, and automate development tasks. It understands your entire codebase and can work across multiple files and tools to get things done.

## [​](https://code.claude.com/docs\#get-started)  Get started

Claude Code runs on several surfaces: the terminal, IDE extensions, a desktop app, and the web. Choose one from the tabs below to get started. Most surfaces require a [Claude subscription](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=overview_pricing) or [Anthropic Console](https://console.anthropic.com/) account. The Terminal CLI and VS Code also support [third-party providers](https://code.claude.com/docs/en/third-party-integrations).

- Terminal

- VS Code

- Desktop app

- Web

- JetBrains


The full-featured CLI for working with Claude Code directly in your terminal. Edit files, run commands, and manage your entire project from the command line.To install Claude Code, use one of the following methods:

- Native Install (Recommended)

- Homebrew

- WinGet


**macOS, Linux, WSL:**

```
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell:**

```
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD:**

```
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

If you see `The token '&&' is not a valid statement separator`, you’re in PowerShell, not CMD. If you see `'irm' is not recognized as an internal or external command`, you’re in CMD, not PowerShell. Your prompt shows `PS C:\` when you’re in PowerShell and `C:\` without the `PS` when you’re in CMD.If the install command fails with `syntax error near unexpected token '<'`, a `403`, or another curl error, see [Troubleshoot installation](https://code.claude.com/docs/en/troubleshoot-install#find-your-error) to match the error to a fix and for alternative install methods.[Git for Windows](https://git-scm.com/downloads/win) is recommended on native Windows so Claude Code can use the Bash tool. If Git for Windows is not installed, Claude Code uses PowerShell as the shell tool instead. WSL setups do not need Git for Windows.

Native installations automatically update in the background to keep you on the latest version.

```
brew install --cask claude-code
```

Homebrew offers two casks. `claude-code` tracks the stable release channel, which is typically about a week behind and skips releases with major regressions. `claude-code@latest` tracks the latest channel and receives new versions as soon as they ship.

Homebrew installations do not auto-update. Run `brew upgrade claude-code` or `brew upgrade claude-code@latest`, depending on which cask you installed, to get the latest features and security fixes.

```
winget install Anthropic.ClaudeCode
```

WinGet installations do not auto-update. Run `winget upgrade Anthropic.ClaudeCode` periodically to get the latest features and security fixes.

You can also install with [apt, dnf, or apk](https://code.claude.com/docs/en/setup#install-with-linux-package-managers) on Debian, Fedora, RHEL, and Alpine.Then start Claude Code in any project. Replace `your-project` with the path to a project directory on your machine:

```
cd your-project
claude
```

You’ll be prompted to log in on first use. If you’ve set the `ANTHROPIC_API_KEY` environment variable, Claude Code skips the login prompt and asks you to approve the key instead. That’s it! [Continue with the Quickstart →](https://code.claude.com/docs/en/quickstart)

See [advanced setup](https://code.claude.com/docs/en/setup) for installation options, manual updates, or uninstallation instructions. Visit [installation troubleshooting](https://code.claude.com/docs/en/troubleshoot-install) if you hit issues.

The VS Code extension provides inline diffs, @-mentions, plan review, and conversation history directly in your editor.

- [Install for VS Code](vscode:extension/anthropic.claude-code)
- [Install for Cursor](cursor:extension/anthropic.claude-code)

Or search for “Claude Code” in the Extensions view (`Cmd+Shift+X` on Mac, `Ctrl+Shift+X` on Windows/Linux). After installing, open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), type “Claude Code”, and select **Open in New Tab**.[Get started with VS Code →](https://code.claude.com/docs/en/vs-code#get-started)

A standalone app for running Claude Code outside your IDE or terminal. Review diffs visually, run multiple sessions side by side, schedule recurring tasks, and kick off cloud sessions.Download and install:

- [macOS](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect?utm_source=claude_code&utm_medium=docs) (Intel and Apple Silicon)
- [Windows](https://claude.ai/api/desktop/win32/x64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs) (x64)
- [Windows ARM64](https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs)

After installing, launch Claude, sign in, and click the **Code** tab to start coding. A [paid subscription](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=overview_desktop_pricing) is required.[Learn more about the desktop app →](https://code.claude.com/docs/en/desktop-quickstart)

Run Claude Code in your browser with no local setup. Kick off long-running tasks and check back when they’re done, work on repos you don’t have locally, or run multiple tasks in parallel. Available on desktop browsers and [the Claude app for iOS and Android](https://code.claude.com/docs/en/mobile).Start coding at [claude.ai/code](https://claude.ai/code).[Get started on the web →](https://code.claude.com/docs/en/web-quickstart)

A plugin for IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs with interactive diff viewing and selection context sharing.Install the [Claude Code plugin](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-) from the JetBrains Marketplace and restart your IDE. The plugin requires the Claude Code CLI, installed separately; see the [JetBrains setup steps](https://code.claude.com/docs/en/jetbrains#installation).[Get started with JetBrains →](https://code.claude.com/docs/en/jetbrains)

## [​](https://code.claude.com/docs\#what-you-can-do)  What you can do

Here are some of the ways you can use Claude Code:

Automate the work you keep putting off

Claude Code handles the tedious tasks that eat up your day: writing tests for untested code, fixing lint errors across a project, resolving merge conflicts, updating dependencies, and writing release notes.

```
claude "write tests for the auth module, run them, and fix any failures"
```

Build features and fix bugs

Describe what you want in plain language. Claude Code plans the approach, writes the code across multiple files, and verifies it works.For bugs, paste an error message or describe the symptom. Claude Code traces the issue through your codebase, identifies the root cause, and implements a fix. See [common workflows](https://code.claude.com/docs/en/common-workflows) for more examples.

Create commits and pull requests

Claude Code works directly with git. It stages changes, writes commit messages, creates branches, and opens pull requests.

```
claude "commit my changes with a descriptive message"
```

In CI, you can automate code review and issue triage with [GitHub Actions](https://code.claude.com/docs/en/github-actions) or [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd).

Connect your tools with MCP

The [Model Context Protocol (MCP)](https://code.claude.com/docs/en/mcp) is an open standard for connecting AI tools to external data sources. With MCP, Claude Code can read your design docs in Google Drive, update tickets in Jira, pull data from Slack, or use your own custom tooling. The [MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart) connects your first server end to end.

Customize with instructions, skills, and hooks

[`CLAUDE.md`](https://code.claude.com/docs/en/memory) is a markdown file you add to your project root that Claude Code reads at the start of every session. Use it to set coding standards, architecture decisions, preferred libraries, and review checklists. Claude also builds [auto memory](https://code.claude.com/docs/en/memory#auto-memory) as it works, saving learnings like build commands and debugging insights across sessions without you writing anything.Create [skills](https://code.claude.com/docs/en/skills) to package repeatable workflows your team can share, like `/review-pr` or `/deploy-staging`.[Hooks](https://code.claude.com/docs/en/hooks) let you run shell commands before or after Claude Code actions, like auto-formatting after every file edit or running lint before a commit.

Run agent teams and build custom agents

Spawn [multiple Claude Code agents](https://code.claude.com/docs/en/sub-agents) that work on different parts of a task simultaneously. A lead agent coordinates the work, assigns subtasks, and merges results.To run several full sessions in parallel and watch them from one screen, use [background agents](https://code.claude.com/docs/en/agent-view). For fully custom workflows, the [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) lets you build your own agents powered by Claude Code’s tools and capabilities, with full control over orchestration, tool access, and permissions.

Pipe, script, and automate with the CLI

Claude Code is composable and follows the Unix philosophy. Pipe logs into it, run it in CI, or chain it with other tools:

```
# Analyze recent log output
tail -200 app.log | claude -p "Slack me if you see any anomalies"

# Automate translations in CI
claude -p "translate new strings into French and raise a PR for review"

# Bulk operations across files
git diff main --name-only | claude -p "review these changed files for security issues"
```

See the [CLI reference](https://code.claude.com/docs/en/cli-reference) for the full set of commands and flags.

Schedule recurring tasks

Run Claude on a schedule to automate work that repeats: morning PR reviews, overnight CI failure analysis, weekly dependency audits, or syncing docs after PRs merge.

- [Routines](https://code.claude.com/docs/en/routines) run in the cloud, so they keep running even when your computer is off. They can also trigger on API calls or GitHub events. Create them from the web, the Desktop app, or by running `/schedule` in the CLI.
- [Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) run on your machine, with direct access to your local files and tools
- [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) repeats a prompt within a CLI session for quick polling

Work from anywhere

Sessions aren’t tied to a single surface. Move work between them as your context changes:

- Step away from your desk and keep working from your phone or any browser with [Remote Control](https://code.claude.com/docs/en/remote-control)
- Message [Dispatch](https://code.claude.com/docs/en/desktop#sessions-from-dispatch) a task from your phone and open the Desktop session it creates
- Kick off a long-running task on the [web](https://code.claude.com/docs/en/claude-code-on-the-web) or the [Claude mobile app](https://code.claude.com/docs/en/mobile), then pull it into your terminal with `claude --teleport`. Teleport requires a claude.ai subscription.
- Run `/desktop` to continue your current terminal session in the [Desktop app](https://code.claude.com/docs/en/desktop), where you can review diffs visually. The `/desktop` handoff requires a claude.ai subscription. Available on macOS and x64 Windows.
- Route tasks from team chat: mention `@Claude` in [Slack](https://code.claude.com/docs/en/slack) with a bug report and get a pull request back

## [​](https://code.claude.com/docs\#use-claude-code-everywhere)  Use Claude Code everywhere

Each [surface](https://code.claude.com/docs/en/glossary#surface) connects to the same underlying Claude Code engine, so your CLAUDE.md files, settings, and MCP servers work across all of them.Beyond the [Terminal](https://code.claude.com/docs/en/quickstart), [VS Code](https://code.claude.com/docs/en/vs-code), [JetBrains](https://code.claude.com/docs/en/jetbrains), [Desktop](https://code.claude.com/docs/en/desktop), and [Web](https://code.claude.com/docs/en/claude-code-on-the-web) surfaces above, Claude Code integrates with CI/CD, chat, and browser workflows:

| I want to… | Best option |
| --- | --- |
| Continue a local session from my phone or another device | [Remote Control](https://code.claude.com/docs/en/remote-control) |
| Push events from Telegram, Discord, iMessage, or my own webhooks into a session | [Channels](https://code.claude.com/docs/en/channels) |
| Start a task locally, continue on mobile | [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-web), then the [Claude mobile app](https://code.claude.com/docs/en/mobile) |
| Run Claude on a recurring schedule | [Routines](https://code.claude.com/docs/en/routines) or [Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| Automate PR reviews and issue triage | [GitHub Actions](https://code.claude.com/docs/en/github-actions) or [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd) |
| Get automatic code review on every PR | [GitHub Code Review](https://code.claude.com/docs/en/code-review) |
| Route bug reports from Slack to pull requests | [Slack](https://code.claude.com/docs/en/slack) |
| Debug live web applications | [Chrome](https://code.claude.com/docs/en/chrome) |
| Build custom agents for your own workflows | [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) |

## [​](https://code.claude.com/docs\#next-steps)  Next steps

Once you’ve installed Claude Code, these guides help you go deeper.

- [Quickstart](https://code.claude.com/docs/en/quickstart): walk through your first real task, from exploring a codebase to committing a fix
- [Store instructions and memories](https://code.claude.com/docs/en/memory): give Claude persistent instructions with CLAUDE.md files and auto memory
- [Common workflows](https://code.claude.com/docs/en/common-workflows) and [best practices](https://code.claude.com/docs/en/best-practices): patterns for getting the most out of Claude Code
- [A harness for every task](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code): how the Claude Code team uses [dynamic workflows](https://code.claude.com/docs/en/workflows) to orchestrate subagents at scale
- [Settings](https://code.claude.com/docs/en/settings): customize Claude Code for your workflow
- [Troubleshooting](https://code.claude.com/docs/en/troubleshooting): solutions for common issues
- [code.claude.com](https://code.claude.com/): demos, pricing, and product details

Was this page helpful?

YesNo

[Quickstart](https://code.claude.com/docs/en/quickstart)

Ctrl+I

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

[x](https://x.com/AnthropicAI) [linkedin](https://www.linkedin.com/company/anthropicresearch)

Company

[Anthropic](https://www.anthropic.com/company) [Careers](https://www.anthropic.com/careers) [Economic Futures](https://www.anthropic.com/economic-futures) [Research](https://www.anthropic.com/research) [News](https://www.anthropic.com/news) [Trust center](https://trust.anthropic.com/) [Transparency](https://www.anthropic.com/transparency)

Help and security

[Availability](https://www.anthropic.com/supported-countries) [Status](https://status.anthropic.com/) [Support center](https://support.claude.com/)

Learn

[Courses](https://www.anthropic.com/learn) [MCP connectors](https://claude.com/partners/mcp) [Customer stories](https://www.claude.com/customers) [Engineering blog](https://www.anthropic.com/engineering) [Events](https://www.anthropic.com/events) [Powered by Claude](https://claude.com/partners/powered-by-claude) [Service partners](https://claude.com/partners/services) [Startups program](https://claude.com/programs/startups)

Terms and policies

[Privacy choices](https://www.anthropic.com/legal/privacy) [Privacy policy](https://www.anthropic.com/legal/privacy) [Disclosure policy](https://www.anthropic.com/responsible-disclosure-policy) [Usage policy](https://www.anthropic.com/legal/aup) [Commercial terms](https://www.anthropic.com/legal/commercial-terms) [Consumer terms](https://www.anthropic.com/legal/consumer-terms)

Assistant

Responses are generated using AI and may contain mistakes.[Skip to content](https://github.com/features/copilot#start-of-content)

Dev Days are here! Sign up to host an in-person event near you to teach your community about the GitHub Copilot app and Copilot CLI. [Sign up](https://gh.io/dev-days-2026?utm_source=github&utm_medium=banner&utm_campaign=dev_days_organizer)

## Navigation Menu

[Homepage](https://github.com/)

[Sign in](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Ffeatures%2Fcopilot)

- Platform



  - AI CODE CREATION

    - [GitHub CopilotWrite better code with AI](https://github.com/features/copilot)
    - [GitHub Copilot appDirect agents from issue to merge](https://github.com/features/ai/github-app)
    - [MCP RegistryIntegrate external tools](https://github.com/mcp)

  - DEVELOPER WORKFLOWS

    - [ActionsAutomate any workflow](https://github.com/features/actions)
    - [CodespacesInstant dev environments](https://github.com/features/codespaces)
    - [IssuesPlan and track work](https://github.com/features/issues)
    - [Code ReviewManage code changes](https://github.com/features/code-review)
    - [Code QualityEnforce quality at merge](https://github.com/features/code-quality)

  - APPLICATION SECURITY

    - [GitHub Advanced SecurityFind and fix vulnerabilities](https://github.com/security/advanced-security)
    - [Code securitySecure your code as you build](https://github.com/security/advanced-security/code-security)
    - [Secret protectionStop leaks before they start](https://github.com/security/advanced-security/secret-protection)

  - EXPLORE

    - [Why GitHub](https://github.com/why-github)
    - [Documentation](https://docs.github.com/)
    - [Blog](https://github.blog/)
    - [Changelog](https://github.blog/changelog)
    - [Marketplace](https://github.com/marketplace)

[View all features](https://github.com/features)

- Solutions



  - BY COMPANY SIZE

    - [Enterprises](https://github.com/enterprise)
    - [Small and medium teams](https://github.com/team)
    - [Startups](https://github.com/enterprise/startups)
    - [Nonprofits](https://github.com/solutions/industry/nonprofits)

  - BY USE CASE

    - [App Modernization](https://github.com/solutions/use-case/app-modernization)
    - [DevSecOps](https://github.com/solutions/use-case/devsecops)
    - [DevOps](https://github.com/solutions/use-case/devops)
    - [CI/CD](https://github.com/solutions/use-case/ci-cd)
    - [View all use cases](https://github.com/solutions/use-case)

  - BY INDUSTRY

    - [Healthcare](https://github.com/solutions/industry/healthcare)
    - [Financial services](https://github.com/solutions/industry/financial-services)
    - [Manufacturing](https://github.com/solutions/industry/manufacturing)
    - [Government](https://github.com/solutions/industry/government)
    - [View all industries](https://github.com/solutions/industry)

[View all solutions](https://github.com/solutions)

- Resources



  - EXPLORE BY TOPIC

    - [AI](https://github.com/resources/articles?topic=ai)
    - [Software Development](https://github.com/resources/articles?topic=software-development)
    - [DevOps](https://github.com/resources/articles?topic=devops)
    - [Security](https://github.com/resources/articles?topic=security)
    - [View all topics](https://github.com/resources/articles)

  - EXPLORE BY TYPE

    - [Customer stories](https://github.com/customer-stories)
    - [Events & webinars](https://github.com/resources/events)
    - [Ebooks & reports](https://github.com/resources/whitepapers)
    - [Business insights](https://github.com/solutions/executive-insights)
    - [GitHub Skills](https://skills.github.com/)

  - SUPPORT & SERVICES

    - [Documentation](https://docs.github.com/)
    - [Customer support](https://support.github.com/)
    - [Community forum](https://github.com/orgs/community/discussions)
    - [Trust center](https://github.com/trust-center)
    - [Partners](https://github.com/partners)

[View all resources](https://github.com/resources)

- Open Source



  - COMMUNITY

    - [GitHub SponsorsFund open source developers](https://github.com/open-source/sponsors)

  - PROGRAMS

    - [Security Lab](https://securitylab.github.com/)
    - [Maintainer Community](https://maintainers.github.com/)
    - [Accelerator](https://github.com/open-source/accelerator)
    - [GitHub Stars](https://stars.github.com/)
    - [Archive Program](https://archiveprogram.github.com/)

  - REPOSITORIES

    - [Topics](https://github.com/topics)
    - [Trending](https://github.com/trending)
    - [Collections](https://github.com/collections)

- Enterprise



  - ENTERPRISE SOLUTIONS

    - [Enterprise platformAI-powered developer platform](https://github.com/enterprise)

  - AVAILABLE ADD-ONS

    - [GitHub Advanced SecurityEnterprise-grade security features](https://github.com/security/advanced-security)
    - [Copilot for BusinessEnterprise-grade AI features](https://github.com/features/copilot/copilot-business)
    - [Premium SupportEnterprise-grade 24/7 support](https://github.com/enterprise/premium-support)

- [Pricing](https://github.com/pricing)

Search `/`

[Sign in](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Ffeatures%2Fcopilot)

[Sign up](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2Ffeatures%2Fcopilot&source=header)

You signed in with another tab or window. [Reload](https://github.com/features/copilot) to refresh your session.You signed out in another tab or window. [Reload](https://github.com/features/copilot) to refresh your session.You switched accounts on another tab or window. [Reload](https://github.com/features/copilot) to refresh your session.Dismiss alert

{{ message }}

[AI](https://github.com/features/ai)

[GitHub Copilot](https://github.com/features/copilot)

- [Desktop App](https://github.com/features/ai/github-app)
- [Copilot in VS Code](https://github.com/features/copilot/ai-code-editor)
- [Agents on GitHub](https://github.com/features/copilot/agents)
- [Copilot CLI](https://github.com/features/copilot/cli)
- [For Business](https://github.com/features/copilot/copilot-business)
- [Tutorials](https://github.com/features/copilot/tutorials)
- [Plans & Pricing](https://github.com/features/copilot/plans)

GitHub Copilot

# Command your craft

Your AI accelerator for every workflow, from the editor to the enterprise.

[Get started](https://github.com/copilot?locale=en-US)

[See plans & pricing](https://github.com/features/copilot/plans?ref_cta=See+pricing+and+plans&ref_loc=hero&ref_page=%2Ffeatures_copilot_copilot_ai_code_editor&cft=copilot_li.features_copilot&locale=en-US)

Already have Visual Studio Code? [Open now](vscode://github.copilot-chat)

![GitHub Copilot App home screen showing sessions, repositories, a prompt box, and recent issues.](https://images.ctfassets.net/wfutmusr1t3h/408GOtU4YtxBmYvQfPEOUN/bf26d920c05f5c0cacddfb49d80d7f90/copilot-app.webp?fm=webp)

## Companies powered by GitHub

DuolingoFedExAmerican AirlinesShopifyStripeCocaColaCoyote LogisticsMercado LibreGeneral Motors

DuolingoFedExAmerican AirlinesShopifyStripeCocaColaCoyote LogisticsMercado LibreGeneral Motors

### Go beyond one-size-fits-all

Choose from leading LLMs optimized for speed, accuracy, or cost.

### Use your agents, your way

Use GitHub Copilot, your own custom agents, or the third-party ones you already rely on.

### Stay in your flow

Copilot works where you do—in GitHub, your IDE, the CLI, project tools, chat apps, and custom MCP servers.

Workflow

## Code, command, and collaborate

AI that works where you do, whether in your editor, on the command line, or across GitHub.

### Manage agent-driven work from one place

Launch work from GitHub, track progress across multiple agents, review changes, and merge completed work—all from one desktop workspace built natively on GitHub.

[Explore the GitHub Copilot app](https://github.com/features/ai/github-app?locale=en-US)

![GitHub Copilot desktop app showing a unified workspace for managing repositories, coding sessions, issues, and AI-assisted development workflows.](https://images.ctfassets.net/wfutmusr1t3h/5dfQWYUpcRFufJxjoz8cOf/83d4c7ee63067ca1df2a3e7c2c880ef2/copilot-app.webp?fm=webp)

### Make your editor your most powerful accelerator

Copilot in your editor does it all, from explaining concepts and completing code, to proposing edits and validating files with agent mode.

[Explore Copilot in the IDE](https://github.com/features/copilot/ai-code-editor?locale=en-US)

![VS Code Copilot agent mode showing 4 files changed with Keep/Undo options and an "Edit files in your workspace in agent mode" prompt.](https://images.ctfassets.net/wfutmusr1t3h/2S4j0NNeW8D2ZBOjTfh8Sm/c449e04daea6227dfd9bf3352759185d/TO_EXPORT__1_.png?fm=webp)

### Ship faster with AI that work alongside you

Assign tasks to agents like Copilot, Claude by Anthropic, and OpenAI Codex, and let them plan, explore, and execute work autonomously in the background.

[Explore Copilot cloud agent](https://github.com/features/copilot/agents?locale=en-US)

![GitHub issue page with an assignee picker open, highlighting Copilot as a selectable assignee.](https://images.ctfassets.net/wfutmusr1t3h/1PuneZLPDfldInHJRqEH3O/952965a2fb62e906f12ab8d9f332b9ef/TO_EXPORT__2_.png?fm=webp)

Grupo Boticário

### Grupo Boticário increases developer productivity by **94% with Copilot**

[Read customer story](https://github.com/customer-stories/grupoboticario?locale=en-US)

![Team meeting in a conference room, with colleagues gathered around a table as two presenters stand in front of screens displaying the Grupo Boticário logo.](https://images.ctfassets.net/wfutmusr1t3h/4o77suIunjzjPyfVXfnJ71/7c86ee162eb58a89d5aef7cb0d72ac40/groupo-boticario.png?fm=webp&w=720)

## Tailor-made for your organization

Shape Copilot to your business needs. Customize what it knows, how it acts, and where it connects.

Knowledge

### [Turn Copilot into a project expert](https://github.com/copilot/spaces?locale=en-US)

Scale knowledge and keep teams consistent by creating a shared source of truth that includes context from your docs and repositories.

Try Copilot Spaces

Governance

### [Manage agent usage with enterprise-grade controls](https://docs.github.com/en/copilot/concepts/agents/enterprise-management)

Track activity with detailed audit logs and enforce governance by managing agents from a single control plane.

Read the docs

Security

### [Secure your  MCP integrations](https://docs.github.com/en/copilot/how-tos/administer-copilot/configure-mcp-server-access)

Control which MCP servers developers can access from their IDEs, and use allow lists to prevent unauthorized access.

Read the docs

Plans

## Take flight with GitHub Copilot

For individualsFor businesses

### Free

For getting started with GitHub Copilot.

$0USDper user / month

[Get started](https://github.com/copilot?locale=en-US) [Open in VS Code](vscode://github.copilot-chat)

#### What's included

- 2,000 completions per month
- Access to Haiku 4.5, GPT-5 mini, and more
- Copilot CLI
- Community Support

No credit card required. Verified students have access to the GitHub Copilot Student plan. [Learn more](https://github.com/education/students?locale=en-US)

### Pro

For everyday coding with agents in GitHub Copilot.

$10USDper user / month

[Get started](https://github.com/github-copilot/pro?cft=copilot_li.copilot_plans.cfi)

#### Everything in Free and:

- Access to Cloud agent and code review[1](https://github.com/features/copilot#footnote-1)
- Unlimited code completion and next edit suggestions[2](https://github.com/features/copilot#footnote-2)
- Access to 3rd party agents (Claude Code and Codex)
- Model selection
- $15 monthly total credits for Pro[3](https://github.com/features/copilot#footnote-3)

### Pro+

For more complex development with premium models.

$39USDper user / month

[Get started](https://github.com/github-copilot/pro-plus?cft=copilot_li.copilot_plans.cfi)

#### Everything in Pro and:

- Access to premium models, including Opus
- Audit logs
- 4x+ included usage than Pro
- $70 monthly total credits for Pro+[3](https://github.com/features/copilot#footnote-3)

### Max

For sustained, high-volume agent workflows with GitHub Copilot.

$100USDper user / month

[Get started](https://github.com/github-copilot/max?cft=copilot_li.copilot_plans.cfi)

#### Everything in Pro+ and:

- Priority access to new models and features
- 2.9x+ included usage than Pro+
- $200 monthly total credits for Max[3](https://github.com/features/copilot#footnote-3)

Best value

### Business

For teams that want pooled credits and control.

$19USDper user / month

[Contact Sales](https://github.com/enterprise/contact?ref_cta=Contact+sales&ref_loc=pricing&ref_page=%2Ffeatures%2Fcopilot%2Fplans&scid=&utm_campaign=Copilot_feature_page_contact_sales_cta_CopilotBusiness_utmroutercampaign&utm_medium=site&utm_source=github&cft=copilot_li.copilot_plans)

#### What's included:

- Unlimited code completion and next edit
- Access to cloud agent and code review[1](https://github.com/features/copilot#footnote-1)
- Access to broad model catalog
- Access to 3rd party agents
- Access control, budget control, and governance
- IP indemnity and data privacy
- Web-based support

### Enterprise

For org-wide rollout and larger pooled credits.

$39USDper user / month

#### Everything in Business and:

- Priority access to new models and features
- 2x included usage than Business

Best value

GitHub Copilot is available on your favorite platforms:

- GitHubGitHub
- Visual StudioVisual Studio
- VS CodeVisual Studio Code
- XcodeXcode
- JetBrainsJetBrains
- NeovimNeovim
- Eclipse IDEEclipse IDE
- RaycastRaycast

[Compare all plan features](https://github.com/features/copilot/plans?locale=en-US#compare)

## Get the most out of GitHub Copilot

Changelog

### [Preview the latest features](https://github.com/features/preview?locale=en-US)

Be the first to explore what’s next for GitHub Copilot.

See previews

Blog

### [Explore the GitHub Blog](https://github.blog/tag/github-copilot/)

Discover the latest in software development with insights, best practices, and more.

Read blog

Trust Center

### [Visit the GitHub Copilot Trust Center](https://copilot.github.trust.page/)

Gain peace of mind with our security, privacy, and responsible Al policies.

Go to Trust Center

### Frequently Asked Questions

#### General

#### What is GitHub Copilot?

GitHub Copilot transforms the developer experience. Backed by the leaders in AI, GitHub Copilot provides contextualized assistance throughout the software development lifecycle, from inline suggestions and chat assistance in the IDE to code explanations and answers to docs in GitHub and more. With GitHub Copilot elevating their workflow, developers can focus on: value, innovation, and happiness.

GitHub Copilot enables developers to focus more energy on problem solving and collaboration and spend less effort on the mundane and boilerplate. That’s why developers who use GitHub Copilot report up to 75% higher satisfaction with their jobs than those who don’t and are up to 55% more productive at writing code without sacrifice to quality, which all adds up to engaged developers shipping great software faster.

GitHub Copilot integrates with leading editors, including Visual Studio Code, Visual Studio, JetBrains IDEs, and Neovim, and, unlike other AI coding assistants, is natively built into GitHub. Growing to millions of individual users and tens of thousands of business customers, GitHub Copilot is the world’s most widely adopted AI developer tool and the competitive advantage developers ask for by name.

#### Who is eligible to access GitHub Copilot for free?

GitHub Copilot Free is a new free pricing tier with limited functionality for individual developers. Users assigned a Copilot Business or Copilot Enterprise seat are not eligible for access. Users with access to Copilot Pro through a paid subscription, trial, or through an existing verified OSS, student, faculty, or MVP account may elect to use Free instead.

#### What languages, IDEs, and platforms does GitHub Copilot support?

GitHub Copilot is trained on all languages that appear in public repositories. For each language, the quality of suggestions you receive may depend on the volume and diversity of training data for that language. For example, JavaScript is well-represented in public repositories and is one of GitHub Copilot’s best supported languages. Languages with less representation in public repositories may produce fewer or less robust suggestions.

GitHub Copilot is available as an extension in Visual Studio Code, Visual Studio, Vim, Neovim, the JetBrains suite of IDEs, and Azure Data Studio. Although inline suggestion functionality is available across all these extensions, chat functionality is currently available only in Visual Studio Code, JetBrains, and Visual Studio. GitHub Copilot is also supported in terminals through GitHub CLI and as a chat integration in Windows Terminal Canary. With the GitHub Copilot Enterprise plan, GitHub Copilot is natively integrated into GitHub.com. All plans are supported in GitHub Copilot in GitHub Mobile. GitHub Mobile for Copilot Pro and Copilot Business have access to Bing and public repository code search. Copilot Enterprise in GitHub Mobile gives you additional access to your organization's knowledge.

#### Does GitHub Copilot “copy/paste”?

No, GitHub Copilot generates suggestions using probabilistic determination.

- When thinking about intellectual property and open source issues, it is critical to understand how GitHub Copilot really works. The AI models that create GitHub Copilot’s suggestions may be trained on public code, but do not contain any code. When they generate a suggestion, they are not “copying and pasting” from any codebase.

- To generate a code suggestion, the GitHub Copilot extension begins by examining the code in your editor—focusing on the lines just before and after your cursor, but also information including other files open in your editor and the URLs of repositories or file paths to identify relevant context. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.

- To generate a suggestion for chat in the code editor, the GitHub Copilot extension creates a contextual prompt by combining your prompt with additional context including the code file open in your active document, your code selection, and general workspace information, such as frameworks, languages, and dependencies. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.

- To generate a suggestion for chat on GitHub.com, such as providing an answer to a question from your chat prompt, GitHub Copilot creates a contextual prompt by combining your prompt with additional context including previous prompts, the open pages on GitHub.com as well as retrieved context from your codebase or Bing search. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.


#### What are the differences between the GitHub Copilot Business, GitHub Copilot Enterprise, and GitHub Copilot Individual plans?

GitHub Copilot has multiple offerings for organizations and an offering for individual developers. All the offerings include both inline suggestion and chat assistance. The primary differences between the organization offerings and the individual offering are license management, policy management, and IP indemnity.

Organizations can choose between GitHub Copilot Business and GitHub Copilot Enterprise. GitHub Copilot Business primarily features GitHub Copilot in the coding environment - that is the IDE, CLI and GitHub Mobile. GitHub Copilot Enterprise includes everything in GitHub Copilot Business. It also adds an additional layer of customization for organizations and integrates into GitHub.com as a chat interface to allow developers to converse with GitHub Copilot throughout the platform. GitHub Copilot Enterprise can index an organization’s codebase for a deeper understanding of the customer’s knowledge for more tailored suggestions and will offer customers access to fine-tuned custom, private models for inline suggestions.

GitHub Copilot Individual is designed for individual developers, freelancers, students, educators, and open source maintainers. The plan includes all the features of GitHub Copilot Business except organizational license management, policy management, and IP indemnity.

#### What data has GitHub Copilot been trained on?

GitHub Copilot is powered by generative AI models developed by GitHub, OpenAI, and Microsoft. It has been trained on natural language text and source code from publicly available sources, including code in public repositories on GitHub. Starting on April 24, GitHub may also use interactions from users with a Copilot Free, Copilot Pro, and Copilot Pro+ subscription - including inputs, outputs, code snippets, and associated context - to train and improve our AI models unless they have opted out. This allows us to build more intelligent, context-aware coding assistance for a more diverse set of coding tasks based on real-world development patterns. Users were notified 30 days before the change went into effect and can opt out from allowing their data to be used for training in their GitHub account settings at any time.

#### Which plan includes GitHub Copilot Autofix?

GitHub Copilot Autofix provides contextual explanations and code suggestions to help developers fix vulnerabilities in code, and is included in [GitHub Advanced Security](https://github.com/enterprise/advanced-security?locale=en-US).

#### What if I do not want GitHub Copilot?

GitHub Copilot is entirely optional and requires you to opt in before gaining access. You can easily configure its usage directly in the editor, enabling or disabling it at any time. Additionally, you have control over which file types GitHub Copilot is active for.

#### How do I control access to GitHub Copilot in my company?

Access to Copilot Business and Enterprise is managed by your GitHub Administrator. They can control access to preview features, models, and set GitHub Copilot policies for your organization. Additionally, you can use your network firewall to explicitly allow access to Copilot Business and/or block access to Copilot Pro or Free. For more details, refer to the [documentation](https://docs.github.com/en/copilot/managing-copilot/managing-github-copilot-in-your-organization/managing-access-to-github-copilot-in-your-organization).

#### Plans & Pricing

#### What are the differences between the Free, Pro, Pro+, Max, Business, and Enterprise plans?

GitHub Copilot has multiple offerings for organizations and an offering for individual developers. All the offerings include both code completion and chat assistance. The primary differences between the organization offerings and the individual offering are license management, policy management, and IP indemnity.

Organizations can choose between GitHub Copilot Business and GitHub Copilot Enterprise. GitHub Copilot Business primarily features GitHub Copilot in the coding environment - that is the IDE, CLI and GitHub Mobile. GitHub Copilot Enterprise includes everything in GitHub Copilot Business. It also adds an additional layer of customization for organizations and integrates into GitHub.com as a chat interface to allow developers to converse with Copilot throughout the platform. GitHub Copilot Enterprise can index an organization’s codebase for a deeper understanding of the customer’s knowledge for more tailored suggestions and will offer customers access to fine-tuned custom, private models for code completion.

GitHub Copilot Pro is designed for individual developers, freelancers, students, educators, and open source maintainers. The plan includes all the features of GitHub Copilot Business except organizational license management, policy management, and IP indemnity.

GitHub Copilot Max is built for heavy Copilot usage, including sustained agent-driven workflows, and includes $100/month in GitHub AI Credits.

#### How can I upgrade my GitHub Copilot Free license to Copilot Pro?

If you're on the Free plan, you can upgrade to Pro through your [Copilot settings page](https://github.com/settings/copilot?locale=en-US) or directly on the [Copilot marketing page](https://github.com/features/copilot?locale=en-US).

#### What is included in GitHub Copilot Free?

GitHub Copilot Free users are limited to 2000 completions and 50 chat requests (including Copilot Edits).

#### Which plan includes GitHub Copilot Autofix?

GitHub Copilot Autofix provides contextual explanations and code suggestions to help developers fix vulnerabilities in code, and is included in GitHub Advanced Security and available to all public repositories.

#### Can users in my organization use Copilot code reviews for their pull requests if they don’t have a Copilot license?

[Organizations can now enable Copilot code review on all pull requests on github.com—including pull requests from users who are not assigned a Copilot license](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agents/code-review).

This allows you to extend the quality and rich analysis of Copilot code review to all pull requests, regardless of its author, giving you complete coverage and confidence that pull requests have been reviewed.

To enable this functionality, an enterprise/org admin must first have Copilot enabled and then enabled two policies.

**Note**: This capability is not supported for Copilot code reviews in VS Code or other IDEs.

#### How does billing work for Copilot code review usage generated by users without a Copilot license?

Usage from non-licensed users is billed directly to your organization as GitHub AI Credits. This flexible model allows you to get full review coverage on every PR without purchasing a full Copilot seat for non-development contributors who may not need Copilot.

Usage from your existing licensed users continues to draw from their included monthly allowance as it does today. Beginning June 1, 2026, code review workflows also consume GitHub Actions minutes.

#### Is Copilot code review usage from users without a Copilot license enabled by default? How do I control the cost?

No. This capability is off by default and gives the enterprise admin control to enable or disable. An admin must explicitly enable two separate policies to activate:

1. **‘GitHub AI Credits paid usage’** must be enabled to allow enterprises to be charged for GitHub AI Credits exceeding their included usage.

2. A new Copilot code review policy ( **‘Allow members without a Copilot license to use Copilot code review in github.com’**) must also be enabled.


We encourage admins to [set up budgets to control spending on our metered products](https://docs.github.com/en/billing/tutorials/set-up-budgets), especially customers who have not enabled the ‘Premium request paid usage’ policy in the past. You can track all premium request usage in your billing dashboard to monitor and control spending.

#### What are GitHub AI Credits?

GitHub AI Credits are how you pay for AI usage in GitHub Copilot. Every plan includes a monthly allowance: 1 AI credit = $0.01 USD.

You use credits when you chat with Copilot, work with agents, or use Copilot CLI, and Spaces. Code completions and next edit suggestions don't use credits. They remain unlimited with every paid plan.

How many credits an interaction uses depends on the model you choose and the complexity of the task. A quick question to a lightweight model costs a fraction of a credit. A longer agent session on a frontier model across many files costs more.

#### What happens when I hit my usage limit?

When you've used your monthly allowance, you have a few options:

- Wait for your next cycle. Your included allowance resets every month.

- Keep working with paid usage. Set a dollar budget for additional usage and Copilot continues without interruption. Credits draw down at $0.01 each, so a $10 budget covers 1,000 credits.

- Switch to a less expensive model. Lightweight models use fewer credits per interaction and stretch your remaining allowance further.


On GitHub Copilot Business and GitHub Copilot Enterprise, admins set usage limits and decide whether additional paid usage is allowed. If it isn't, Copilot pauses until the next cycle.

You can track your usage and reset date in your Copilot settings, with alerts at 75%, 90%, and 100% of any configured budget.

#### Privacy

#### What personal data does GitHub Copilot process?

GitHub Copilot processes personal data based on how Copilot is accessed and used: whether via GitHub.com, mobile app, extensions, or one of various IDE extensions, or through features like suggestions for the command line interface (CLI), IDE code completions, or personalized chat on GitHub.com. The types of personal data processed may include:

- **User Engagement Data:** This includes pseudonymous identifiers captured on user interactions with Copilot, such as accepted or dismissed completions, error messages, system logs, and product usage metrics.

- **Prompts:** These are inputs for chat or code, along with context, sent to Copilot's AI to generate suggestions.

- **Suggestions:** These are the AI-generated code lines or chat responses provided to users based on their prompts.

- **Feedback Data:** This comprises real-time user feedback, including reactions (e.g., thumbs up/down) and optional comments, along with feedback from support tickets.


#### Does GitHub use Copilot Business or Enterprise data to train GitHub’s model?

No. GitHub does not use either Copilot Business or Enterprise data to train its models.

#### How does GitHub use the Copilot data from Business and Enterprise Subscribers?

How GitHub uses Copilot data depends on how the user accesses Copilot and for what purpose. Users can access GitHub Copilot through the web, extensions, mobile apps, computer terminal, and various IDEs (Integrated Development Environments). GitHub generally uses personal data to:

- Deliver, maintain, and update the services as per the customer's configuration and usage, to ensure personalized experiences and recommendations

- Troubleshoot, which involves preventing, detecting, resolving, and mitigating issues, including security incidents and product-related problems, by fixing software bugs and maintaining the online services' functionality and up-to-dateness

- Enhance user productivity, reliability, effectiveness, quality, privacy, accessibility, and security by keeping the service current and operational


These practices are outlined in GitHub’s Data Protection Agreement ( [DPA](https://github.com/customer-terms/github-data-protection-agreement?locale=en-US)), which details our data handling commitments to our data controller customers. GitHub also uses certain personal data with customer authorization under the DPA, for the following purposes:

- Billing and account management

- To comply with and resolve legal obligations

- For abuse detection, prevention, and protection, virus scanning, and scanning to detect violations of terms of service

- To generate summary reports for calculating employee commissions and partner incentives

- To produce aggregated reports for internal use and strategic planning, covering areas like forecasting, revenue analysis, capacity planning, and product strategy.


#### How does GitHub use the Copilot data from Individual (Free/Pro/Pro+) Subscribers?

GitHub uses the Copilot data from Individual subscribers for all the operational purposes described above for Business/Enterprise subscribers.

**In addition, for Individual subscribers only:** GitHub may use Copilot interaction data — including prompts (inputs), **s** uggestions (outputs), and code snippets generated during Copilot sessions — to train and improve AI models. This training helps improve code suggestions for all Copilot users.

Individual subscribers can opt out of having their data used for AI model training at any time through [https://github.com/settings/copilot/features](https://github.com/settings/copilot/features?locale=en-US). Opting out does not affect your access to Copilot features.

For details on GitHub's data processing activities as a controller, particularly for Copilot Free, Copilot Pro, and Copilot Pro customers, refer to the [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and the [GitHub Privacy Statement.](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

#### How long does GitHub retain Copilot data for Business and Enterprise customers?

If and for how long GitHub’s retains Copilot data depends on how a Copilot user accesses Copilot and for what purpose. The default settings for Copilot Business and Enterprise Customers are as follows:

**Access through IDE for Chat and Code Completions:**

- Prompts and Suggestions: Not retained

- User Engagement Data: Kept for two years.

- Feedback Data: Stored for as long as needed for its intended purpose.


**All other GitHub Copilot access and use:**

- Prompts and Suggestions: Retained for 28 days.

- User Engagement Data: Kept for two years.

- Feedback Data: Stored for as long as needed for its intended purpose.


#### Why do some Copilot features retain prompts and suggestions?

Retaining prompts and suggestions is necessary for chat on github.com, mobile, and CLI Copilot because those features’ effectiveness depends on using thread history to improve responses. The Copilot model requires access to previous interactions to deliver accurate and relevant suggestions.

#### Does GitHub Copilot support compliance with the GDPR and other data protection laws?

Yes. GitHub and customers can enter a [Data Protection Agreement](https://github.com/customer-terms/github-data-protection-agreement?locale=en-US) that supports compliance with the GDPR and similar legislation.

#### Does GitHub Copilot ever output personal data?

While we've designed GitHub Copilot with privacy in mind, the expansive definition of personal data under legislation like the EU’s General Data Protection Regulation (GDPR) means we can't guarantee it will never output such data. The Large Language Model (LLM) powering GitHub Copilot was trained on public code and there were instances in our tests where the tool made suggestions resembling personal data. These suggestions were typically synthesized and not tied to real individuals.

#### How does Copilot allow users to access, alter or delete personal data?

These actions are available to Copilot users as described in the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement#your-privacy-rights).

#### Responsible AI

#### What are the intellectual property considerations when using GitHub Copilot?

The primary IP considerations for GitHub Copilot relate to copyright. The model that powers Copilot is trained on a broad collection of publicly accessible code, which may include copyrighted code, and Copilot’s suggestions (in rare instances) may resemble the code its model was trained on. Here’s some basic information you should know about these considerations:

Copyright law permits the use of copyrighted works to train AI models: Countries around the world have provisions in their copyright laws that enable machines to learn, understand, extract patterns, and facts from copyrighted materials, including software code. For example, the European Union, Japan, and Singapore, have express provisions permitting machine learning to develop AI models. Other countries including Canada, India, and the United States also permit such training under their fair use/fair dealing provisions. GitHub Copilot’s AI model was trained with the use of code from GitHub’s public repositories—which are publicly accessible and within the scope of permissible copyright use.

What about copyright risk in suggestions? In rare instances (less than 1% based on GitHub’s research), suggestions from GitHub may match examples of code used to train GitHub’s AI model. Again, Copilot does not “look up” or “copy and paste” code, but is instead using context from a user’s workspace to synthesize and generate a suggestion.

Our experience shows that matching suggestions are most likely to occur in two situations: (i) when there is little or no context in the code editor for Copilot’s model to synthesize, or (ii) when a matching suggestion represents a common approach or method. If a code suggestion matches existing code, there is risk that using that suggestion could trigger claims of copyright infringement, which would depend on the amount and nature of code used, and the context of how the code is used. In many ways, this is the same risk that arises when using any code that a developer does not originate, such as copying code from an online source, or reusing code from a library. That is why responsible organizations and developers recommend that users employ code scanning policies to identify and evaluate potential matching code.

In Copilot, you can opt whether to allow Copilot to suggest code completions that match publicly available code on GitHub.com. For more information, see " [Configuring GitHub Copilot settings on GitHub.com](https://docs.github.com/enterprise-cloud@latest/copilot/managing-copilot/managing-copilot-as-an-individual-subscriber/managing-copilot-policies-as-an-individual-subscriber#enabling-or-disabling-suggestions-matching-public-code)". If you have allowed suggestions that match public code, GitHub Copilot can provide you with details about the matching code when you accept such suggestions. Matching code does not necessarily mean copyright infringement, so it is ultimately up to the user to determine whether to use the suggestion, and what and who to attribute (along with other license compliance) in appropriate circumstances.

#### Does GitHub Copilot include a filtering mechanism to mitigate risk?

Yes, GitHub Copilot does include an optional code referencing filter to detect and suppress certain suggestions that match public code on GitHub.

- GitHub has created a duplication detection filter to detect and suppress suggestions that contain code segments over a certain length that match public code on GitHub. This filter can be enabled by the administrator for your enterprise and it can apply for all organizations within your enterprise, or the administrator can defer control to individual organizations.

- With the filter enabled, Copilot checks code suggestions for matches or near-matches against public code on GitHub of 65 lexemes or more (on average,150 characters). If there is a match, the suggestion will not be shown to the user.

- In addition to off-topic, harmful, and offensive output filters, GitHub Copilot also scans the outputs for vulnerable code.


#### Does GitHub Copilot include features to make it easier for users to identify potentially relevant open source licenses for matching suggestions?

Yes, GitHub Copilot is previewing a [code referencing feature](https://github.blog/2023-08-03-introducing-code-referencing-for-github-copilot/) as an additional tool to assist users to find and review potentially relevant open source licenses. Code referencing is currently available in Visual Studio Code. This feature searches across public GitHub repositories for code that matches a Copilot suggestion. If there’s a match, users will find its information displayed in the Copilot console log, including where the match occurred, any applicable licenses, and a deep link to learn more. The deep link will take users to a navigable page on GitHub.com to browse examples of the code match and their repository licenses, and see how many repositories—including ones without licenses—that code appears in, as well as links to those repositories. Copilot users can review this information to determine whether the applicable suggestions are suitable for use, and whether additional measures may be necessary to use them.

#### Who owns the suggestions provided by GitHub Copilot?

We don’t determine whether a suggestion is capable of being owned, but we are clear that GitHub does not claim ownership of a suggestion. Whether a suggestion generated by an AI model can be owned depends on many factors (e.g. the intellectual property law in the relevant country, the length of the suggestion, the extent that suggestion is considered ‘functional’ instead of expressive, etc).

- If a suggestion is capable of being owned, our terms are clear: GitHub does not claim ownership.

- GitHub does not claim ownership of any suggestion. In certain cases, it is possible for Copilot to produce similar suggestions to different users. For example, two unrelated users both starting new files to code the quicksort algorithm in Java will likely get the same suggestion. The possibility of providing similar suggestions to multiple users is a common part of generative AI systems.


#### Can GitHub Copilot introduce insecure code in its suggestions?

Public code may contain insecure coding patterns, bugs, or references to outdated APIs or idioms. When GitHub Copilot synthesizes code suggestions based on this data, it can also synthesize code that contains these undesirable patterns. Copilot has filters in place that either block or notify users of insecure code patterns that are detected in Copilot suggestions. These filters target the most common vulnerable coding patterns, including [hardcoded credentials](https://cwe.mitre.org/data/definitions/798.html), [SQL injections](https://cwe.mitre.org/data/definitions/89.html), and [path injections](https://cwe.mitre.org/data/definitions/22.html). Additionally, in recent years we’ve provided tools such as GitHub Advanced Security, GitHub Actions, Dependabot, and CodeQL to open source projects to help improve code quality. Of course, you should always use GitHub Copilot together with good testing and code review practices and security tools, as well as your own judgment.

#### Is GitHub Copilot intended to fully automate code generation and replace developers?

No. Copilot is a tool intended to make developers more efficient. It’s not intended to replace developers, who should continue to apply the same sorts of safeguards and diligence they would apply with regard to any third-party code of unknown origin.

- The product is called “Copilot” not “Autopilot” and it’s not intended to generate code without oversight. You should use exactly the same sorts of safeguards and diligence with Copilot’s suggestions as you would use with any third-party code.

- Identifying best practices for use of third party code is beyond the scope of this section. That said, whatever practices your organization currently uses – rigorous functionality testing, code scanning, security testing, etc. – you should continue these policies with Copilot’s suggestions. Moreover, you should make sure your code editor or editor does not automatically compile or run generated code before you review it.


#### Can GitHub Copilot users simply use suggestions without concern?

Not necessarily. GitHub Copilot users should align their use of Copilot with their respective risk tolerances.

- As noted above, GitHub Copilot is not intended to replace developers, or their individual skill and judgment, and is not intended to fully automate the process of code development. The same risks that apply to the use of any third-party code apply to the use of Copilot’s suggestions.

- Depending on your particular use case, you should consider implementing the protections discussed above. It is your responsibility to assess what is appropriate for the situation and implement appropriate safeguards.

- You’re entitled to IP indemnification from GitHub for the unmodified suggestions when Copilot’s filtering is enabled. If you do elect to enable this feature, the copyright responsibility is ours, not our customers. As part of our ongoing commitment to responsible AI, GitHub and Microsoft extends our IP indemnity and protection support to our customers who are empowering their teams with GitHub Copilot. See [Microsoft's Copilot Copyright Commitment](https://blogs.microsoft.com/on-the-issues/2023/09/07/copilot-copyright-commitment-ai-legal-concerns/) for more details.


#### Does GitHub Copilot support accessibility features?

We are conducting internal testing of GitHub Copilot’s ease of use by developers with disabilities and working to ensure that GitHub Copilot is accessible to all developers. Please feel free to share your feedback on GitHub Copilot accessibility in our [feedback forum](https://github.com/github-community/community/discussions/categories/copilot?locale=en-US).

#### Does GitHub Copilot produce offensive outputs?

GitHub Copilot includes filters to block offensive language in the prompts and to avoid synthesizing suggestions in sensitive contexts. We continue to work on improving the filter system to more intelligently detect and remove offensive outputs. If you see offensive outputs, please report them directly to [copilot-safety@github.com](mailto:copilot-safety@github.com) so that we can improve our safeguards. GitHub takes this challenge very seriously and we are committed to addressing it.

#### Will GitHub Copilot work as well using languages other than English?

Given public sources are predominantly in English, GitHub Copilot will likely work less well in scenarios where natural language prompts provided by the developer are not in English and/or are grammatically incorrect. Therefore, non-English speakers might experience a lower quality of service.

GeneralPlans & PricingPrivacyResponsible AI

### General

#### What is GitHub Copilot?

GitHub Copilot transforms the developer experience. Backed by the leaders in AI, GitHub Copilot provides contextualized assistance throughout the software development lifecycle, from inline suggestions and chat assistance in the IDE to code explanations and answers to docs in GitHub and more. With GitHub Copilot elevating their workflow, developers can focus on: value, innovation, and happiness.

GitHub Copilot enables developers to focus more energy on problem solving and collaboration and spend less effort on the mundane and boilerplate. That’s why developers who use GitHub Copilot report up to 75% higher satisfaction with their jobs than those who don’t and are up to 55% more productive at writing code without sacrifice to quality, which all adds up to engaged developers shipping great software faster.

GitHub Copilot integrates with leading editors, including Visual Studio Code, Visual Studio, JetBrains IDEs, and Neovim, and, unlike other AI coding assistants, is natively built into GitHub. Growing to millions of individual users and tens of thousands of business customers, GitHub Copilot is the world’s most widely adopted AI developer tool and the competitive advantage developers ask for by name.

#### Who is eligible to access GitHub Copilot for free?

GitHub Copilot Free is a new free pricing tier with limited functionality for individual developers. Users assigned a Copilot Business or Copilot Enterprise seat are not eligible for access. Users with access to Copilot Pro through a paid subscription, trial, or through an existing verified OSS, student, faculty, or MVP account may elect to use Free instead.

#### What languages, IDEs, and platforms does GitHub Copilot support?

GitHub Copilot is trained on all languages that appear in public repositories. For each language, the quality of suggestions you receive may depend on the volume and diversity of training data for that language. For example, JavaScript is well-represented in public repositories and is one of GitHub Copilot’s best supported languages. Languages with less representation in public repositories may produce fewer or less robust suggestions.

GitHub Copilot is available as an extension in Visual Studio Code, Visual Studio, Vim, Neovim, the JetBrains suite of IDEs, and Azure Data Studio. Although inline suggestion functionality is available across all these extensions, chat functionality is currently available only in Visual Studio Code, JetBrains, and Visual Studio. GitHub Copilot is also supported in terminals through GitHub CLI and as a chat integration in Windows Terminal Canary. With the GitHub Copilot Enterprise plan, GitHub Copilot is natively integrated into GitHub.com. All plans are supported in GitHub Copilot in GitHub Mobile. GitHub Mobile for Copilot Pro and Copilot Business have access to Bing and public repository code search. Copilot Enterprise in GitHub Mobile gives you additional access to your organization's knowledge.

#### Does GitHub Copilot “copy/paste”?

No, GitHub Copilot generates suggestions using probabilistic determination.

- When thinking about intellectual property and open source issues, it is critical to understand how GitHub Copilot really works. The AI models that create GitHub Copilot’s suggestions may be trained on public code, but do not contain any code. When they generate a suggestion, they are not “copying and pasting” from any codebase.

- To generate a code suggestion, the GitHub Copilot extension begins by examining the code in your editor—focusing on the lines just before and after your cursor, but also information including other files open in your editor and the URLs of repositories or file paths to identify relevant context. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.

- To generate a suggestion for chat in the code editor, the GitHub Copilot extension creates a contextual prompt by combining your prompt with additional context including the code file open in your active document, your code selection, and general workspace information, such as frameworks, languages, and dependencies. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.

- To generate a suggestion for chat on GitHub.com, such as providing an answer to a question from your chat prompt, GitHub Copilot creates a contextual prompt by combining your prompt with additional context including previous prompts, the open pages on GitHub.com as well as retrieved context from your codebase or Bing search. That information is sent to GitHub Copilot’s model, to make a probabilistic determination of what is likely to come next and generate suggestions.


#### What are the differences between the GitHub Copilot Business, GitHub Copilot Enterprise, and GitHub Copilot Individual plans?

GitHub Copilot has multiple offerings for organizations and an offering for individual developers. All the offerings include both inline suggestion and chat assistance. The primary differences between the organization offerings and the individual offering are license management, policy management, and IP indemnity.

Organizations can choose between GitHub Copilot Business and GitHub Copilot Enterprise. GitHub Copilot Business primarily features GitHub Copilot in the coding environment - that is the IDE, CLI and GitHub Mobile. GitHub Copilot Enterprise includes everything in GitHub Copilot Business. It also adds an additional layer of customization for organizations and integrates into GitHub.com as a chat interface to allow developers to converse with GitHub Copilot throughout the platform. GitHub Copilot Enterprise can index an organization’s codebase for a deeper understanding of the customer’s knowledge for more tailored suggestions and will offer customers access to fine-tuned custom, private models for inline suggestions.

GitHub Copilot Individual is designed for individual developers, freelancers, students, educators, and open source maintainers. The plan includes all the features of GitHub Copilot Business except organizational license management, policy management, and IP indemnity.

#### What data has GitHub Copilot been trained on?

GitHub Copilot is powered by generative AI models developed by GitHub, OpenAI, and Microsoft. It has been trained on natural language text and source code from publicly available sources, including code in public repositories on GitHub. Starting on April 24, GitHub may also use interactions from users with a Copilot Free, Copilot Pro, and Copilot Pro+ subscription - including inputs, outputs, code snippets, and associated context - to train and improve our AI models unless they have opted out. This allows us to build more intelligent, context-aware coding assistance for a more diverse set of coding tasks based on real-world development patterns. Users were notified 30 days before the change went into effect and can opt out from allowing their data to be used for training in their GitHub account settings at any time.

#### Which plan includes GitHub Copilot Autofix?

GitHub Copilot Autofix provides contextual explanations and code suggestions to help developers fix vulnerabilities in code, and is included in [GitHub Advanced Security](https://github.com/enterprise/advanced-security?locale=en-US).

#### What if I do not want GitHub Copilot?

GitHub Copilot is entirely optional and requires you to opt in before gaining access. You can easily configure its usage directly in the editor, enabling or disabling it at any time. Additionally, you have control over which file types GitHub Copilot is active for.

#### How do I control access to GitHub Copilot in my company?

Access to Copilot Business and Enterprise is managed by your GitHub Administrator. They can control access to preview features, models, and set GitHub Copilot policies for your organization. Additionally, you can use your network firewall to explicitly allow access to Copilot Business and/or block access to Copilot Pro or Free. For more details, refer to the [documentation](https://docs.github.com/en/copilot/managing-copilot/managing-github-copilot-in-your-organization/managing-access-to-github-copilot-in-your-organization).

### Plans & Pricing

#### What are the differences between the Free, Pro, Pro+, Max, Business, and Enterprise plans?

GitHub Copilot has multiple offerings for organizations and an offering for individual developers. All the offerings include both code completion and chat assistance. The primary differences between the organization offerings and the individual offering are license management, policy management, and IP indemnity.

Organizations can choose between GitHub Copilot Business and GitHub Copilot Enterprise. GitHub Copilot Business primarily features GitHub Copilot in the coding environment - that is the IDE, CLI and GitHub Mobile. GitHub Copilot Enterprise includes everything in GitHub Copilot Business. It also adds an additional layer of customization for organizations and integrates into GitHub.com as a chat interface to allow developers to converse with Copilot throughout the platform. GitHub Copilot Enterprise can index an organization’s codebase for a deeper understanding of the customer’s knowledge for more tailored suggestions and will offer customers access to fine-tuned custom, private models for code completion.

GitHub Copilot Pro is designed for individual developers, freelancers, students, educators, and open source maintainers. The plan includes all the features of GitHub Copilot Business except organizational license management, policy management, and IP indemnity.

GitHub Copilot Max is built for heavy Copilot usage, including sustained agent-driven workflows, and includes $100/month in GitHub AI Credits.

#### How can I upgrade my GitHub Copilot Free license to Copilot Pro?

If you're on the Free plan, you can upgrade to Pro through your [Copilot settings page](https://github.com/settings/copilot?locale=en-US) or directly on the [Copilot marketing page](https://github.com/features/copilot?locale=en-US).

#### What is included in GitHub Copilot Free?

GitHub Copilot Free users are limited to 2000 completions and 50 chat requests (including Copilot Edits).

#### Which plan includes GitHub Copilot Autofix?

GitHub Copilot Autofix provides contextual explanations and code suggestions to help developers fix vulnerabilities in code, and is included in GitHub Advanced Security and available to all public repositories.

#### Can users in my organization use Copilot code reviews for their pull requests if they don’t have a Copilot license?

[Organizations can now enable Copilot code review on all pull requests on github.com—including pull requests from users who are not assigned a Copilot license](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agents/code-review).

This allows you to extend the quality and rich analysis of Copilot code review to all pull requests, regardless of its author, giving you complete coverage and confidence that pull requests have been reviewed.

To enable this functionality, an enterprise/org admin must first have Copilot enabled and then enabled two policies.

**Note**: This capability is not supported for Copilot code reviews in VS Code or other IDEs.

#### How does billing work for Copilot code review usage generated by users without a Copilot license?

Usage from non-licensed users is billed directly to your organization as GitHub AI Credits. This flexible model allows you to get full review coverage on every PR without purchasing a full Copilot seat for non-development contributors who may not need Copilot.

Usage from your existing licensed users continues to draw from their included monthly allowance as it does today. Beginning June 1, 2026, code review workflows also consume GitHub Actions minutes.

#### Is Copilot code review usage from users without a Copilot license enabled by default? How do I control the cost?

No. This capability is off by default and gives the enterprise admin control to enable or disable. An admin must explicitly enable two separate policies to activate:

1. **‘GitHub AI Credits paid usage’** must be enabled to allow enterprises to be charged for GitHub AI Credits exceeding their included usage.

2. A new Copilot code review policy ( **‘Allow members without a Copilot license to use Copilot code review in github.com’**) must also be enabled.


We encourage admins to [set up budgets to control spending on our metered products](https://docs.github.com/en/billing/tutorials/set-up-budgets), especially customers who have not enabled the ‘Premium request paid usage’ policy in the past. You can track all premium request usage in your billing dashboard to monitor and control spending.

#### What are GitHub AI Credits?

GitHub AI Credits are how you pay for AI usage in GitHub Copilot. Every plan includes a monthly allowance: 1 AI credit = $0.01 USD.

You use credits when you chat with Copilot, work with agents, or use Copilot CLI, and Spaces. Code completions and next edit suggestions don't use credits. They remain unlimited with every paid plan.

How many credits an interaction uses depends on the model you choose and the complexity of the task. A quick question to a lightweight model costs a fraction of a credit. A longer agent session on a frontier model across many files costs more.

#### What happens when I hit my usage limit?

When you've used your monthly allowance, you have a few options:

- Wait for your next cycle. Your included allowance resets every month.

- Keep working with paid usage. Set a dollar budget for additional usage and Copilot continues without interruption. Credits draw down at $0.01 each, so a $10 budget covers 1,000 credits.

- Switch to a less expensive model. Lightweight models use fewer credits per interaction and stretch your remaining allowance further.


On GitHub Copilot Business and GitHub Copilot Enterprise, admins set usage limits and decide whether additional paid usage is allowed. If it isn't, Copilot pauses until the next cycle.

You can track your usage and reset date in your Copilot settings, with alerts at 75%, 90%, and 100% of any configured budget.

### Privacy

#### What personal data does GitHub Copilot process?

GitHub Copilot processes personal data based on how Copilot is accessed and used: whether via GitHub.com, mobile app, extensions, or one of various IDE extensions, or through features like suggestions for the command line interface (CLI), IDE code completions, or personalized chat on GitHub.com. The types of personal data processed may include:

- **User Engagement Data:** This includes pseudonymous identifiers captured on user interactions with Copilot, such as accepted or dismissed completions, error messages, system logs, and product usage metrics.

- **Prompts:** These are inputs for chat or code, along with context, sent to Copilot's AI to generate suggestions.

- **Suggestions:** These are the AI-generated code lines or chat responses provided to users based on their prompts.

- **Feedback Data:** This comprises real-time user feedback, including reactions (e.g., thumbs up/down) and optional comments, along with feedback from support tickets.


#### Does GitHub use Copilot Business or Enterprise data to train GitHub’s model?

No. GitHub does not use either Copilot Business or Enterprise data to train its models.

#### How does GitHub use the Copilot data from Business and Enterprise Subscribers?

How GitHub uses Copilot data depends on how the user accesses Copilot and for what purpose. Users can access GitHub Copilot through the web, extensions, mobile apps, computer terminal, and various IDEs (Integrated Development Environments). GitHub generally uses personal data to:

- Deliver, maintain, and update the services as per the customer's configuration and usage, to ensure personalized experiences and recommendations

- Troubleshoot, which involves preventing, detecting, resolving, and mitigating issues, including security incidents and product-related problems, by fixing software bugs and maintaining the online services' functionality and up-to-dateness

- Enhance user productivity, reliability, effectiveness, quality, privacy, accessibility, and security by keeping the service current and operational


These practices are outlined in GitHub’s Data Protection Agreement ( [DPA](https://github.com/customer-terms/github-data-protection-agreement?locale=en-US)), which details our data handling commitments to our data controller customers. GitHub also uses certain personal data with customer authorization under the DPA, for the following purposes:

- Billing and account management

- To comply with and resolve legal obligations

- For abuse detection, prevention, and protection, virus scanning, and scanning to detect violations of terms of service

- To generate summary reports for calculating employee commissions and partner incentives

- To produce aggregated reports for internal use and strategic planning, covering areas like forecasting, revenue analysis, capacity planning, and product strategy.


#### How does GitHub use the Copilot data from Individual (Free/Pro/Pro+) Subscribers?

GitHub uses the Copilot data from Individual subscribers for all the operational purposes described above for Business/Enterprise subscribers.

**In addition, for Individual subscribers only:** GitHub may use Copilot interaction data — including prompts (inputs), **s** uggestions (outputs), and code snippets generated during Copilot sessions — to train and improve AI models. This training helps improve code suggestions for all Copilot users.

Individual subscribers can opt out of having their data used for AI model training at any time through [https://github.com/settings/copilot/features](https://github.com/settings/copilot/features?locale=en-US). Opting out does not affect your access to Copilot features.

For details on GitHub's data processing activities as a controller, particularly for Copilot Free, Copilot Pro, and Copilot Pro customers, refer to the [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and the [GitHub Privacy Statement.](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

#### How long does GitHub retain Copilot data for Business and Enterprise customers?

If and for how long GitHub’s retains Copilot data depends on how a Copilot user accesses Copilot and for what purpose. The default settings for Copilot Business and Enterprise Customers are as follows:

**Access through IDE for Chat and Code Completions:**

- Prompts and Suggestions: Not retained

- User Engagement Data: Kept for two years.

- Feedback Data: Stored for as long as needed for its intended purpose.


**All other GitHub Copilot access and use:**

- Prompts and Suggestions: Retained for 28 days.

- User Engagement Data: Kept for two years.

- Feedback Data: Stored for as long as needed for its intended purpose.


#### Why do some Copilot features retain prompts and suggestions?

Retaining prompts and suggestions is necessary for chat on github.com, mobile, and CLI Copilot because those features’ effectiveness depends on using thread history to improve responses. The Copilot model requires access to previous interactions to deliver accurate and relevant suggestions.

#### Does GitHub Copilot support compliance with the GDPR and other data protection laws?

Yes. GitHub and customers can enter a [Data Protection Agreement](https://github.com/customer-terms/github-data-protection-agreement?locale=en-US) that supports compliance with the GDPR and similar legislation.

#### Does GitHub Copilot ever output personal data?

While we've designed GitHub Copilot with privacy in mind, the expansive definition of personal data under legislation like the EU’s General Data Protection Regulation (GDPR) means we can't guarantee it will never output such data. The Large Language Model (LLM) powering GitHub Copilot was trained on public code and there were instances in our tests where the tool made suggestions resembling personal data. These suggestions were typically synthesized and not tied to real individuals.

#### How does Copilot allow users to access, alter or delete personal data?

These actions are available to Copilot users as described in the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement#your-privacy-rights).

### Responsible AI

#### What are the intellectual property considerations when using GitHub Copilot?

The primary IP considerations for GitHub Copilot relate to copyright. The model that powers Copilot is trained on a broad collection of publicly accessible code, which may include copyrighted code, and Copilot’s suggestions (in rare instances) may resemble the code its model was trained on. Here’s some basic information you should know about these considerations:

Copyright law permits the use of copyrighted works to train AI models: Countries around the world have provisions in their copyright laws that enable machines to learn, understand, extract patterns, and facts from copyrighted materials, including software code. For example, the European Union, Japan, and Singapore, have express provisions permitting machine learning to develop AI models. Other countries including Canada, India, and the United States also permit such training under their fair use/fair dealing provisions. GitHub Copilot’s AI model was trained with the use of code from GitHub’s public repositories—which are publicly accessible and within the scope of permissible copyright use.

What about copyright risk in suggestions? In rare instances (less than 1% based on GitHub’s research), suggestions from GitHub may match examples of code used to train GitHub’s AI model. Again, Copilot does not “look up” or “copy and paste” code, but is instead using context from a user’s workspace to synthesize and generate a suggestion.

Our experience shows that matching suggestions are most likely to occur in two situations: (i) when there is little or no context in the code editor for Copilot’s model to synthesize, or (ii) when a matching suggestion represents a common approach or method. If a code suggestion matches existing code, there is risk that using that suggestion could trigger claims of copyright infringement, which would depend on the amount and nature of code used, and the context of how the code is used. In many ways, this is the same risk that arises when using any code that a developer does not originate, such as copying code from an online source, or reusing code from a library. That is why responsible organizations and developers recommend that users employ code scanning policies to identify and evaluate potential matching code.

In Copilot, you can opt whether to allow Copilot to suggest code completions that match publicly available code on GitHub.com. For more information, see " [Configuring GitHub Copilot settings on GitHub.com](https://docs.github.com/enterprise-cloud@latest/copilot/managing-copilot/managing-copilot-as-an-individual-subscriber/managing-copilot-policies-as-an-individual-subscriber#enabling-or-disabling-suggestions-matching-public-code)". If you have allowed suggestions that match public code, GitHub Copilot can provide you with details about the matching code when you accept such suggestions. Matching code does not necessarily mean copyright infringement, so it is ultimately up to the user to determine whether to use the suggestion, and what and who to attribute (along with other license compliance) in appropriate circumstances.

#### Does GitHub Copilot include a filtering mechanism to mitigate risk?

Yes, GitHub Copilot does include an optional code referencing filter to detect and suppress certain suggestions that match public code on GitHub.

- GitHub has created a duplication detection filter to detect and suppress suggestions that contain code segments over a certain length that match public code on GitHub. This filter can be enabled by the administrator for your enterprise and it can apply for all organizations within your enterprise, or the administrator can defer control to individual organizations.

- With the filter enabled, Copilot checks code suggestions for matches or near-matches against public code on GitHub of 65 lexemes or more (on average,150 characters). If there is a match, the suggestion will not be shown to the user.

- In addition to off-topic, harmful, and offensive output filters, GitHub Copilot also scans the outputs for vulnerable code.


#### Does GitHub Copilot include features to make it easier for users to identify potentially relevant open source licenses for matching suggestions?

Yes, GitHub Copilot is previewing a [code referencing feature](https://github.blog/2023-08-03-introducing-code-referencing-for-github-copilot/) as an additional tool to assist users to find and review potentially relevant open source licenses. Code referencing is currently available in Visual Studio Code. This feature searches across public GitHub repositories for code that matches a Copilot suggestion. If there’s a match, users will find its information displayed in the Copilot console log, including where the match occurred, any applicable licenses, and a deep link to learn more. The deep link will take users to a navigable page on GitHub.com to browse examples of the code match and their repository licenses, and see how many repositories—including ones without licenses—that code appears in, as well as links to those repositories. Copilot users can review this information to determine whether the applicable suggestions are suitable for use, and whether additional measures may be necessary to use them.

#### Who owns the suggestions provided by GitHub Copilot?

We don’t determine whether a suggestion is capable of being owned, but we are clear that GitHub does not claim ownership of a suggestion. Whether a suggestion generated by an AI model can be owned depends on many factors (e.g. the intellectual property law in the relevant country, the length of the suggestion, the extent that suggestion is considered ‘functional’ instead of expressive, etc).

- If a suggestion is capable of being owned, our terms are clear: GitHub does not claim ownership.

- GitHub does not claim ownership of any suggestion. In certain cases, it is possible for Copilot to produce similar suggestions to different users. For example, two unrelated users both starting new files to code the quicksort algorithm in Java will likely get the same suggestion. The possibility of providing similar suggestions to multiple users is a common part of generative AI systems.


#### Can GitHub Copilot introduce insecure code in its suggestions?

Public code may contain insecure coding patterns, bugs, or references to outdated APIs or idioms. When GitHub Copilot synthesizes code suggestions based on this data, it can also synthesize code that contains these undesirable patterns. Copilot has filters in place that either block or notify users of insecure code patterns that are detected in Copilot suggestions. These filters target the most common vulnerable coding patterns, including [hardcoded credentials](https://cwe.mitre.org/data/definitions/798.html), [SQL injections](https://cwe.mitre.org/data/definitions/89.html), and [path injections](https://cwe.mitre.org/data/definitions/22.html). Additionally, in recent years we’ve provided tools such as GitHub Advanced Security, GitHub Actions, Dependabot, and CodeQL to open source projects to help improve code quality. Of course, you should always use GitHub Copilot together with good testing and code review practices and security tools, as well as your own judgment.

#### Is GitHub Copilot intended to fully automate code generation and replace developers?

No. Copilot is a tool intended to make developers more efficient. It’s not intended to replace developers, who should continue to apply the same sorts of safeguards and diligence they would apply with regard to any third-party code of unknown origin.

- The product is called “Copilot” not “Autopilot” and it’s not intended to generate code without oversight. You should use exactly the same sorts of safeguards and diligence with Copilot’s suggestions as you would use with any third-party code.

- Identifying best practices for use of third party code is beyond the scope of this section. That said, whatever practices your organization currently uses – rigorous functionality testing, code scanning, security testing, etc. – you should continue these policies with Copilot’s suggestions. Moreover, you should make sure your code editor or editor does not automatically compile or run generated code before you review it.


#### Can GitHub Copilot users simply use suggestions without concern?

Not necessarily. GitHub Copilot users should align their use of Copilot with their respective risk tolerances.

- As noted above, GitHub Copilot is not intended to replace developers, or their individual skill and judgment, and is not intended to fully automate the process of code development. The same risks that apply to the use of any third-party code apply to the use of Copilot’s suggestions.

- Depending on your particular use case, you should consider implementing the protections discussed above. It is your responsibility to assess what is appropriate for the situation and implement appropriate safeguards.

- You’re entitled to IP indemnification from GitHub for the unmodified suggestions when Copilot’s filtering is enabled. If you do elect to enable this feature, the copyright responsibility is ours, not our customers. As part of our ongoing commitment to responsible AI, GitHub and Microsoft extends our IP indemnity and protection support to our customers who are empowering their teams with GitHub Copilot. See [Microsoft's Copilot Copyright Commitment](https://blogs.microsoft.com/on-the-issues/2023/09/07/copilot-copyright-commitment-ai-legal-concerns/) for more details.


#### Does GitHub Copilot support accessibility features?

We are conducting internal testing of GitHub Copilot’s ease of use by developers with disabilities and working to ensure that GitHub Copilot is accessible to all developers. Please feel free to share your feedback on GitHub Copilot accessibility in our [feedback forum](https://github.com/github-community/community/discussions/categories/copilot?locale=en-US).

#### Does GitHub Copilot produce offensive outputs?

GitHub Copilot includes filters to block offensive language in the prompts and to avoid synthesizing suggestions in sensitive contexts. We continue to work on improving the filter system to more intelligently detect and remove offensive outputs. If you see offensive outputs, please report them directly to [copilot-safety@github.com](mailto:copilot-safety@github.com) so that we can improve our safeguards. GitHub takes this challenge very seriously and we are committed to addressing it.

#### Will GitHub Copilot work as well using languages other than English?

Given public sources are predominantly in English, GitHub Copilot will likely work less well in scenarios where natural language prompts provided by the developer are not in English and/or are grammatically incorrect. Therefore, non-English speakers might experience a lower quality of service.

1. Code review will incur Actions usage. [Back to pricing section (footnote 1)](https://github.com/features/copilot#pricing-section)
2. Response times may vary during periods of high usage. Requests may be subject to rate limiting. [Back to pricing section (footnote 2)](https://github.com/features/copilot#pricing-section)
3. Flex allotments will vary over time. [Back to pricing section (footnote 3)](https://github.com/features/copilot#pricing-section)

## Site-wide Links

[Go to GitHub homepage](https://github.com/)

### The developer newsletter

Get tips, technical guides, and best practices. Twice a month. Right in your inbox.

[Subscribe](https://github.com/newsletter)

### Platform

- [Features](https://github.com/features)
- [Enterprise](https://github.com/enterprise)
- [Copilot](https://github.com/features/copilot)
- [AI](https://github.com/features/ai)
- [Security](https://github.com/security)
- [Pricing](https://github.com/pricing)
- [Team](https://github.com/team)
- [Resources](https://github.com/resources)
- [Roadmap](https://github.com/github/roadmap)
- [Compare GitHub](https://github.com/resources/articles/devops-tools-comparison)

### Ecosystem

- [Developer API](https://docs.github.com/integrations/concepts/about-building-integrations)
- [Partners](https://github.com/partners)
- [Education](https://github.com/education)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Desktop](https://github.com/apps/desktop)
- [GitHub Mobile](https://github.com/mobile)
- [GitHub Marketplace](https://github.com/marketplace)
- [MCP Registry](https://github.com/mcp)

### Support

- [Docs](https://docs.github.com/)
- [Community Forum](https://github.community/)
- [Professional Services](https://github.com/services)
- [Premium Support](https://github.com/enterprise/premium-support)
- [Skills](https://skills.github.com/)
- [Status](https://www.githubstatus.com/)
- [Contact GitHub](https://support.github.com/?tags=dotcom-footer)
- [What is Git?](https://github.com/git-guides)
- [Sitemap](https://github.com/sitemap)

### Company

- [About](https://github.com/about)
- [Why GitHub](https://github.com/why-github)
- [Customer Stories](https://github.com/customer-stories?type=enterprise)
- [Blog](https://github.blog/)
- [The ReadME Project](https://github.com/readme)
- [Careers](https://github.careers/)
- [Newsroom](https://github.com/newsroom)
- [Inclusion](https://github.com/about/diversity)
- [Social Impact](https://socialimpact.github.com/)
- [Shop](https://thegithubshop.com/)

- © 2026 GitHub, Inc.
- [Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
- [Privacy](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
- Manage cookies
- Do not share my personal information

- [GitHub on LinkedIn](https://www.linkedin.com/company/github)
- [GitHub on Instagram](https://www.instagram.com/github)
- [GitHub on YouTube](https://www.youtube.com/github)
- [GitHub on X](https://x.com/github)
- [GitHub on TikTok](https://www.tiktok.com/@github)
- [GitHub on Twitch](https://www.twitch.tv/github)
- [GitHub’s organization on GitHub](https://github.com/github)

English

You can’t perform that action at this time.
[Skip to content](https://cursor.com/#main)

[Cursor](https://cursor.com/home)

- Models




  - [Grok](https://cursor.com/grok)
  - [Composer](https://cursor.com/composer)
  - [Evals](https://cursor.com/evals)

- [Product](https://cursor.com/product) ↓




  - [Agents](https://cursor.com/product)
  - [Cloud](https://cursor.com/cloud)
  - [Mobile](https://cursor.com/mobile)
  - [Automations](https://cursor.com/automate)
  - [CLI](https://cursor.com/cli)
  - [Marketplace ↗](https://cursor.com/marketplace)
  - [Review](https://cursor.com/bugbot)

- [Enterprise](https://cursor.com/enterprise)
- [Pricing](https://cursor.com/pricing)
- [Resources](https://cursor.com/changelog) ↓




  - [Changelog](https://cursor.com/changelog)
  - [Blog](https://cursor.com/blog)
  - [Docs](https://cursor.com/docs)
  - [Community](https://cursor.com/community)
  - [Help ↗](https://cursor.com/help)
  - [Workshops](https://cursor.com/workshops)
  - [Forum ↗](https://forum.cursor.com/)
  - [Careers](https://cursor.com/careers)

- Models →
- Product →
- [Enterprise](https://cursor.com/enterprise)

- [Pricing](https://cursor.com/pricing)

- Resources →

[Sign in](https://cursor.com/dashboard) [ContactContact sales](https://cursor.com/contact-sales?source=navbar) [Download](https://cursor.com/download)

# Cursor is your coding agent for building ambitious software.

[Download for Linux\\
⤓](https://api2.cursor.sh/updates/download/golden/linux-x64-deb/cursor/3.16)

[Get started\\
→](https://cursor.com/login)

[Request a demo\\
→](https://cursor.com/contact-sales?source=hero_request_demo)

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fmisc%2Fasset-cc24ca462279ca23250c.jpg&w=3840&q=70)

This element contains an interactive demo for sighted users showing multiple Cursor interfaces: Cursor Desktop interface, Cursor CLI interface. The interface is displayed over a subtle, solid brand background.

Cursor Desktop

Get Cursor

In Progress 1

Plan Mission Control

Generating plan

Ready for Review 4

Build Landing Page

now

Done. Fonts preload in the head, critical CSS is inlined, and I added a color-scheme meta tag so dark mode renders insta

PyTorch MNIST Experiments

10m

PyTorch MNIST Experiments

Set up Cursor Rules for Dashboard

30m

Set up Cursor Rules for Dashboard

Bioinformatics Tools

45m

+135-21·Bioinformatics Tools

http://localhost:3000

Acme Labs

Software creation is changing. We are a group of researchers, engineers, and technologists inventing at the edge of what's useful and possible.

We have much to learn, try, and build.

See projects [Join our team →](https://cursor.com/careers)

|     |     |     |
| --- | --- | --- |
| 2026 | Secure codebase indexing | Published |
| 2026 | Semantic search | Published |
| 2025 | Reinforcement learning | Published |
| 2024 | Shadow workspaces | Published |
| 2024 | Multi-agent collaboration | Published |
| 2023 | Context-aware completions | Published |
| 2023 | Intelligent code navigation | Published |
| 2022 | Fast inference optimization | Published |
| 2022 | Language model fine-tuning | Published |

Tagline · span

Build Landing Page

make a landing page based on attached docs explaining what we do

Readabout-acme.md

Readbrand-guidelines.pdf

Thought6s

I'll create a minimal, serif-based landing page that matches your brand voice.

app/page.tsx+52-0

app/globals.css+18-0

Done. Fonts preload in the head, critical CSS is inlined, and I added a color-scheme meta tag so dark mode renders instantly without flash. 280ms first paint.

AgentGrok 4.6

Cursor CLI

Get CLI

Cursor Agent

~/cursor/cursor-web

Bioinformatics Tools

Add affine gap alignment. We only have basic NW alignment but I need Gotoh's algorithm for better handling of indels. Also fix the FASTA parser.

⬢

Thought5s

⬢

Readbio/sequence\_alignment.py,bio/fasta.py,bio/translate.py

⬢

Searchedfor'gotohalgorithmimplementationpython'

I'll add Gotoh's affine gap algorithm to your alignment module and fix the FASTA parser. Let me start with the alignment code:

bio/sequence\_alignment.py

+GAP\_OPEN-10

Good, I've added the complete Gotoh implementation with proper traceback. Now let me fix the FASTA parser:

bio/fasta.py

-def

Perfect! Now let me also add ORF finding capability to the translate module since that's often needed:

bio/translate.py

+def+3-1

Great! I've added:

1\. **Gotoh's algorithm** with proper affine gap penalties (gap open: -10, extend: -1)
2\. **Fixed FASTA parser** that handles multi-line sequences and cleans up whitespace/numbers
3\. **ORF finder** that searches all three frames for start/stop codons
4\. **Reverse complement** function for searching both strands

The Gotoh implementation uses three matrices (M, X, Y) to track match/mismatch and gap states separately, which gives much better alignments for sequences with indels. Your existing \`nw\_align\` function is unchanged.

Want me to create a quick test to verify everything works?

→

Grok 4.6

/ for commands · @ for files

## Trusted every day by teams that build world-class software

![](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/logos/mercor.svg)![](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/logos/mercor-dark.svg)

[**Agents turn ideas into code** \\
\\
Accelerate development by handing off tasks to Cursor, while you focus on making decisions.\\
\\
Learn about agentic development →](https://cursor.com/product)

This element contains an interactive demo for sighted users. It's a demonstration of Cursor's IDE showing AI-powered coding assistance features. The interface is displayed over a subtle, solid brand background.

Cursor

Get Cursor

feature-prd.md

presence.ts

Plansfeature-prd.md

Grok 4.6Build

## Mission Control Interface

A grid view of all open windows as scaled previews, allowing quick selection to bring any window to front.

## Trigger

Menu item in MenuBar.tsx (View > Mission Control), hotkey F3, or double-tap desktop.

## View Behavior

Overlay existing windows into a grid of live previews with spring-based layout animations and shared element transitions.

3 Tasks

Add multiplayer mode to useAppStore.ts

Create a new MissionControlView.tsx component

Update AppManager.tsx to apply expose modes.

Add a task, ⌘K to generate...

Plan Mission Control

let's build a mission control interface, similar to the expose-style window manager on macOS

Thought4s

ReadAppManager.tsx

Searchedexpose patterns

feature-prd.md+68

Drafted implementation steps in `feature-prd.md`. A few quick questions before I start building:

Questions

How should Mission Control be triggered?

1Gesture (swipe up with 3 fingers)2Keyboard shortcut (e.g., F3 or Cmd+F3)3Both keyboard and button

SkipContinue

PlanGrok 4.6

### Works autonomously, runs in parallel

Agents use their own computers to build, test, and demo features end to end for you to review.

[Learn about cloud agents →](https://cursor.com/docs/cloud-agent)

cursor.com/agent

This Week

Acme Research Dashboard

Live Telemetry Pipeline

Zero-Downtime Deploys

This Month

Binary Protocol Parser

Edge Cache Invalidation

Auth Token Rotation

Acme Research Dashboard

let's build a dashboard to make our research findings interactive

Explored12 files, 4 searches

On it. I'll build the dashboard using your theme config, wire up the research data, and add interactive charts with public access controls.

Worked for 14m 22s

Processedscreen recording

Done! Here's a walkthrough of the dashboard.

![](https://cursor.com/marketing-static/demos/cursor-wallpaper.png)

Acme Labs

Summary

Built the interactive dashboard with realtime charts, data from Snowflake, and shadcn components. Deployed to staging via Vercel.

Add a follow up...

Agent

Opus 5

### In every tool, at every step

Cursor runs in your terminal, collaborates in Slack, and reviews PRs in GitHub.

`curl https://cursor.com/install -fsS | bash`

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fmisc%2Fasset-85923e7fafe00c9c0d1f.jpg&w=3840&q=70)

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fmisc%2Fasset-85923e7fafe00c9c0d1f.jpg&w=3840&q=70)

This element contains an interactive demo for sighted users showing multiple Cursor interfaces: the CLI with command-line assistance, Slack integration for team communication. The interface is displayed over a scenic painted landscape wallpaper, giving the demo an artistic backdrop.

Slack

Get Cursor for Slack

## \#feature-realtime-sync

8 members

![member-1](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Fswhitmore.png&w=48&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)![member-2](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Feric.jpeg&w=48&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)![member-3](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Frikki.jpg&w=48&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)![member-4](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Fryo.png&w=48&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)

![swhitmore avatar](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Fswhitmore.png&w=64&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)

swhitmore5m

i wanna be able to go to cursor.com/changelog#1.0 to see 1.0 changelog

![eric avatar](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Fusers%2Feric.jpeg&w=64&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)

eric4m

checks out

@cursor can you take a stab?

![Cursor avatar](https://cursor.com/marketing-static/_next/image?url=%2Fmarketing-static%2Ficon-192x192.png&w=64&q=70&dpl=dpl_ABsA8VkCVod6bD4oBLWAXh7wUnsE)

CursorAPP2m

I added direct linking for changelog entries and updated the Node.js version constraints across the project for better maintainability.

View PROpen in CursorOpen in Web

cursor-agent

Get CLI

\> agent

Cursor Agent

~/anysphere/research · main

plan mission control interface

⬢Thought3s

⬢Read 3 files, 1 search1s

⬡Planning

→Add a follow-up

esc to stop

◉Plan (shift+tab to cycle)

GPT-5.6 Sol Extra High Fast·4%

/ commands ·@ files ·! shell

### Automate repetitive work

Set up always-on agents that run on schedules or triggers to build, maintain, and fix your software.

[Learn about Automations →](https://cursor.com/automations)

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Finternal-brand%2Finternal-brand-023-3291bb4c.jpg&w=3840&q=70)

![Abstract waves background](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Finternal-brand%2Finternal-brand-023-3291bb4c.jpg&w=3840&q=70)

This element contains an interactive demo for sighted users. It's a demonstration of Cursor's IDE showing AI-powered coding assistance features. The interface is displayed over a scenic painted landscape wallpaper, giving the demo an artistic backdrop.

Cursor

Build an automation

Fix CI failures on main

Inactive

site

main

Triggers

Every hour



New message in#bug-reports

incursor-websiteonmain



Add trigger

Scheduled

Every...

Custom (cron)

GitHub / GitLab

Draft opened

Pull request...

Checks completed

Slack

New message

Linear

Issue...

PagerDuty

Incident...

Any incident event

Webhook

Webhook

Agent Instructions

Enter prompt text... (type @ for tools & MCPs, / for skills and commands)

Your task is to fix CI failures on main. Avoid racing other agents. Root cause by checking logs. Report with /apply-report-format

Enter prompt text... (type @ for tools & MCPs, / for skills and commands)

Grok 4.6

Tools

Add Tool or MCP

## The new way to build software.

> “It was night and day from one batch to another, adoption went from single digits to over 80%. It just spread like wildfire, all the best builders were using Cursor.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fdiana-hu-avatar.png&w=96&q=70)

Diana Hu General Partner, Y Combinator

> “My favorite enterprise AI service is Cursor. Every one of our engineers, some 40,000, are now assisted by AI and our productivity has gone up incredibly.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fmisc%2Fasset-b7d40eac35d910f3448b.png&w=96&q=70)

Jensen Huang President & CEO, NVIDIA

> “The best LLM applications have an autonomy slider: you control how much independence to give the AI. In Cursor, you can do Cmd+K for targeted edits, or let it rip with the full autonomy agentic version.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fandrej-karpathy-avatar.png&w=96&q=70)

Andrej Karpathy CEO, Eureka Labs

> “Cursor quickly grew from hundreds to thousands of extremely enthusiastic Stripe employees. We spend more on R&D and software creation than any other undertaking, and there's significant economic outcomes when making that process more efficient.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fpatrick-collison-avatar.png&w=96&q=70)

Patrick Collison Co‑Founder & CEO, Stripe

> “The most useful AI tool that I currently pay for, hands down, is Cursor. It's fast, autocompletes when and where you need it to, handles brackets properly, sensible keyboard shortcuts, bring-your-own-model... everything is well put together.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fshadcn-avatar.png&w=96&q=70)

shadcn Creator of shadcn/ui

> “It's definitely becoming more fun to be a programmer. We are at the 1% of what's possible, and it's in interactive experiences like Cursor where models like GPT-5 shine brightest.”

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fgreg-brockman-avatar.jpg&w=96&q=70)

Greg Brockman President, OpenAI

## Stay on the frontier

### Use the best model for every task

Choose between every cutting-edge model from OpenAI, Anthropic, Gemini, SpaceXAI, and Cursor.

[Explore models ↗](https://cursor.com/docs/models)

Ask Cursor to plan or build anything

Agent

Grok 4.6

AutoSuggestedGrok 4.6✓GPT-5.6 SolFable 5MaxOpus 5Gemini 3.1 ProComposer 2.5

### Build with autonomous agents

Launch fleets of agents that work in parallel on ambitious tasks for hours or days.

[Learn about cloud agents ↗](https://cursor.com/docs/cloud-agent)

## All Repos

Recents

Fix sign-in redirect on iOSWorking·cursor/mobile

Add rate limits to public routesWorking·cursor/api

Cache repository search resultsWorking·cursor/web

Investigate flaky CI shardWorking·cursor/infra

Retry failed billing webhooksWorking·cursor/backend

Polish usage chart loading stateWorking·cursor/dashboard

### Develop enduring software

Trusted by over half of the Fortune 500 to accelerate development, securely and at scale.

[Explore enterprise →](https://cursor.com/enterprise)

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fhomepage%2Fhomepage-team-photo-1.jpg&w=1920&q=70)

## Changelog

[Aug 13, 2026\\
\\
Cloud Agents Start 3x Faster with Builds](https://cursor.com/changelog/08-13-26)

[Aug 3, 2026\\
\\
Google Workspace Plugins](https://cursor.com/changelog/google-workspace-plugins)

[Jul 29, 2026\\
\\
Cursor, now on iPad](https://cursor.com/changelog/ipad)

[Jul 28, 2026\\
\\
Cursor Start](https://cursor.com/changelog/cursor-start)

[See what's new in Cursor →](https://cursor.com/changelog)

### Cursor is an applied research team focused on building the future of software development.

[Join us\\
→](https://cursor.com/careers)

![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Fhomepage%2Fhomepage-team-photo.jpg&w=1920&q=70)

## Recent highlights

[Mar 27, 2026·Research\\
\\
A technical report on Composer 2\\
\\
![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fsasha-rush.jpeg&w=48&q=70)\\
\\
Sasha Rush · 3 min read](https://cursor.com/blog/composer-2-technical-report)

[Aug 14, 2026·Company\\
\\
Cursor is now a part of SpaceX\\
\\
![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Favatar-circle-2d-dark.png&w=48&q=70)![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Favatar-circle-2d-white.png&w=48&q=70)\\
\\
Cursor Team · 2 min read](https://cursor.com/blog/joining-spacex)

[Aug 12, 2026·Research\\
\\
Introducing Grok 4.6\\
\\
![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Favatar-circle-2d-dark.png&w=48&q=70)![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Favatar-circle-2d-white.png&w=48&q=70)\\
\\
Cursor Team · 3 min read](https://cursor.com/blog/grok-4-6)

[Jul 20, 2026·Research\\
\\
Agent swarms and the new model economics\\
\\
![](https://cursor.com/marketing-static/_next/image?url=https%3A%2F%2Fptht05hbb1ssoooe.public.blob.vercel-storage.com%2Fassets%2Favatars%2Fwilson-lin.jpeg&w=48&q=70)\\
\\
Wilson Lin · 17 min read](https://cursor.com/blog/agent-swarm-model-economics)

[View all blog posts →](https://cursor.com/blog)

## Try Cursor now.

[Download for Linux\\
⤓](https://api2.cursor.sh/updates/download/golden/linux-x64-deb/cursor/3.16)

[Get started\\
→](https://cursor.com/login)

### Product

- [Agents](https://cursor.com/en-US/product)
- [Teams](https://cursor.com/en-US/business/teams)
- [Enterprise](https://cursor.com/en-US/enterprise)
- [Pricing](https://cursor.com/en-US/pricing)
- [Code Review](https://cursor.com/en-US/bugbot)
- [CLI](https://cursor.com/en-US/cli)
- [Cloud Agents](https://cursor.com/agents)
- [Composer](https://cursor.com/en-US/composer)
- [Marketplace ↗](https://cursor.com/marketplace)

### Resources

- [Download](https://cursor.com/en-US/download)
- [Changelog](https://cursor.com/en-US/changelog)
- [Docs](https://cursor.com/docs)
- [Learn ↗](https://cursor.com/learn)
- [Value Calculator](https://cursor.com/en-US/cost-savings)
- [Forum ↗](https://forum.cursor.com/)
- [Help ↗](https://cursor.com/help)
- [Workshops](https://cursor.com/en-US/workshops)
- [Status ↗](https://status.cursor.com/)

### Company

- [Careers](https://cursor.com/en-US/careers)
- [Blog](https://cursor.com/en-US/blog)
- [Community](https://cursor.com/en-US/community)
- [Students](https://cursor.com/en-US/students)
- [Brand](https://cursor.com/en-US/brand)
- [Future](https://cursor.com/en-US/future)
- [Anysphere ↗](https://anysphere.inc/)

### Legal

- [Terms of Service](https://cursor.com/en-US/terms-of-service)
- [Acceptable Use Policy](https://cursor.com/en-US/acceptable-use-policy)
- [Privacy Policy](https://cursor.com/en-US/privacy)
- [Data Use](https://cursor.com/en-US/data-use)
- [Security](https://cursor.com/en-US/security)

### Connect

- [X ↗](https://x.com/cursor_ai)
- [LinkedIn ↗](https://www.linkedin.com/company/cursorai)
- [YouTube ↗](https://www.youtube.com/@cursor_ai)

© 2026 [Anysphere, Inc.](https://anysphere.inc/)🛡 [SOC 2 Certified](https://cursor.com/en-US/security)

🖥☉☾

🌐English↓

- English✓
- 简体中文
- 日本語
- 繁體中文
- Español
- Français
- Português
- 한국어
- Deutsch
- हिन्दी
[Devin home](https://devin.ai/)

- Product
- Solutions
- [Customers](https://devin.ai/customers)
- Resources
- [Pricing](https://devin.ai/pricing)

[Contact sales](https://cognition.com/get-started#company) [Log in](https://app.devin.ai/login) [Download](https://devin.ai/download)

[The home for every agent you run \| Learn more →](https://devin.ai/blog/windsurf-is-now-devin-desktop)

# Devin Desktop

Manage fleets of local and cloud agents from one surface.

Plan, delegate, review, and ship without leaving your editor.

[Download for Linux](https://devin.ai/download)Visit on desktop to download [Sign up](https://app.devin.ai/auth/signup)

[THE HOME FOR EVERY AGENT YOU RUN\\
\\
LEARN MORE →](https://devin.ai/blog/windsurf-is-now-devin-desktop)

Agent

Editor

New session

Sessions

Spaces

Widen the model hidden dimension

Working...

Switch the MLP activation to GELU

![](https://devin.ai/assets/images/desktop/hero/icons/chat-gpt.svg)42m ago•![](https://devin.ai/assets/images/desktop/hero/icons/IconRequestClosed.svg)

Learning rate tuning

![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Increase the Muon matrix learning rate

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)Working...

Add a learning rate warmup phase

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)PR is ready•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Tune the WSD warmdown ratio

Waiting for CI•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Establish the training baseline

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)3h ago•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Add QK-norm and value embeddings

1h ago•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Sessions

![](https://devin.ai/_next/image?url=%2Fassets%2Fimages%2Fdesktop%2Fhero%2Ficons%2Favatar.png&w=48&q=75&dpl=dpl_2SShi8EGyjYKg9JJvwC4EgDB9r3x)![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Board

List

Display![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Status![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Space![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Pull request![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Agent![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Clear filters

![](https://devin.ai/assets/images/desktop/hero/icons/IconPlanning.svg)

Running2

Widen the model hidden dimension

Working...

Learning rate tuning

Increase the Muon matrix learning rate

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)Working...

![](https://devin.ai/assets/images/desktop/hero/icons/IconCheckmark1.svg)

Waiting for review2

Learning rate tuning

Add a learning rate warmup phase

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)PR is ready•

![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Learning rate tuning

Tune the WSD warmdown ratio

Waiting for CI•

![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

![](https://devin.ai/assets/images/desktop/hero/icons/IconCheckmark1.svg)

Done3

Switch the MLP activation to GELU

![](https://devin.ai/assets/images/desktop/hero/icons/chat-gpt.svg)42m ago•

![](https://devin.ai/assets/images/desktop/hero/icons/IconRequestClosed.svg)

Establish the training baseline

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)3h ago•

![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Add QK-norm and value embeddings

1h ago•

![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

![](https://devin.ai/assets/images/desktop/hero/icons/IconMergeBranch.svg)main

Launchpad

0

0

Screen Reader Optimized

Ln 231, Col 29

Spaces: 2

UTF-8

{ } TypeScript JSX

Cognition Platform (Enterprise)

Windsurf - Settings

Agent Command Center

## A team of agents for  every engineer.

Devin Desktop is the home for coding agents to do _your_ best work.

You decide what to build, then your agents write the code, chase the edge cases, and test every detail.

autoresearch

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)Establish the training baseline

Add QK-norm and value embeddings

A world-class IDE

## The power of an IDE,  exactly when you need it.

Read, trace, and debug every change your agents ship.

Devin Desktop includes a full IDE with syntax highlighting, autocomplete, and debugging tools built in for you to stay in flow.

autoresearch

train.py

116

```
        self.mlp = MLP(config)
```

117

```

```

118

```
    def forward(self, x, ve, cos_sin, window_size):
```

119

```
        x = x + self.attn(norm(x), ve, cos_sin, window_size)
```

120

```
        x = x + self.mlp(norm(x))
```

121

```
        return x
```

122

```

```

123

```

```

124

```
class GPT(class) GPT: type[GPT]Go to GPTImplements the full transformer language model defined in train.py .•Builds wte embedding, Block layer list, and output head.•Handles value embeddings, rotary embeddings, and windowed attention patterns.•Provides init_weights , _precompute_rotary_embeddings , and FLOP estimation utilities.(nn.Module):
```

125

```
    def __init__(self, config):
```

126

```
        super().__init__()
```

127

```
        self.config = config
```

128

```
        self.window_sizes = self._compute_window_sizes(config)
```

129

```
        self.transformer = nn.ModuleDict({
```

130

```
            "wte": nn.Embedding(config.vocab_size, config.n_embd),
```

131

```
            "h": nn.ModuleList([Block(config, i) for i in range(config.n_layer)]),
```

132

```
        })
```

133

```
        self.lm_head = nn.Linear(config.n_embd, config.vocab_size, bias=False)
```

134

```
        self.resid_lambdas = nn.Parameter(torch.ones(config.n_layer))
```

135

```
        self.x0_lambdas = nn.Parameter(torch.zeros(config.n_layer))
```

136

```
        # Value embeddings
```

137

```
        head_dim = config.n_embd // config.n_head
```

138

```
        kv_dim = config.n_kv_head * head_dim
```

Agent Client Protocol

## All the models,  All the agents.

Work across models and agents, powered by the Agent Client Protocol (ACP).

micrograd

Implement backprop

implement backprop from scratch — a minimal scalar autograd engine, like micrograd

I'll build a single \`Value\` type that records the computation graph as expressions run, then backpropagates with reverse-mode autodiff. Starting from an empty repo with the node scaffold — the data, its gradient, and the edges to its parents.

engine.py+9

Each forward op returns a new \`Value\` and stashes a local \`\_backward\` closure — the chain rule for that op, pushing the output gradient into its inputs.

engine.py+17

engine.py+13

Now the backward pass itself: topologically order the graph from the output, seed its gradient to 1, and run the stored closures in reverse so each node is fully accumulated before its parents are reached.

engine.py+12

Sanity-checking the gradients against PyTorch on a small expression with a reused variable, so the accumulation is actually exercised.

test\_engine.py+9

python -m pytest test\_engine.py -q

Done — a ~50-line autograd engine, written from scratch. \`backward()\` topo-sorts the graph and applies each op’s local gradient in reverse, accumulating with \`+=\` so reused sub-expressions sum correctly. The gradient check matches PyTorch to 1e-6.

Code

SWE-1.6 Fast

Devin Local

AgentsDevin CloudDevin LocalCodexClaude AgentOpenCodeCascade

Local

micrograd

Spaces

Spaces

Onboarding Flow Redesign

feat/onboarding-flow-design

![](https://devin.ai/assets/images/desktop/hero/icons/IconChevronDownMedium.svg)

Build onboarding UI

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)Working…

Update onboarding API endpoints

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)Working…•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Fix authentication error

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)12m ago•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Improve Unicode normalization

![](https://devin.ai/assets/images/desktop/hero/icons/chat-gpt.svg)Waiting for approval•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

Implement UTF-8 encoding

![](https://devin.ai/assets/images/desktop/hero/icons/IconCloudSimple.svg)2d ago•![](https://devin.ai/assets/images/desktop/hero/icons/IconPullRequest.svg)

### One Space for every agent

Use Spaces to share context and Git worktrees across all your agents.

Supercomplete

autoresearch

train.py

117

```
    def __init__(self, config):
```

118

```
        super().__init__()
```

119

```
        self.config = config
```

120

```
        self.window_sizes = self._compute_window_sizes(config)        self.window_sizes = self._compute_window_sizes(config)
```

121

```

```

122

```
    def _compute_window_sizes(self, config):
```

123

```
        pattern = config.window_pattern.upper()
```

124

```
        long_window = config.sequence_len
```

125

```
        short_window = long_window // 2
```

126

```
        char_to_window = {"L": (long_window, 0), "S": (short_window, 0)}
```

127

```
        window_sizes = []        window_sizes = []Tab ⇥accept
```

128

```
        for i in range(config.n_layer):        for i in range(config.n_layer):
```

129

```
            char = pattern[i % len(pattern)]            char = pattern[i % len(pattern)]
```

130

```
            window_sizes.append(char_to_window[char])            window_sizes.append(char_to_window[char])
```

131

```
        return window_sizes        return window_sizes
```

### Tab, Tab, Ship

Supercomplete predicts your next thought, not just your next edit.

## Agents on ACP

![Devin](https://devin.ai/images/acp-logos/logo-00-devin.svg)![](https://devin.ai/images/acp-logos/logo-01.svg)![](https://devin.ai/images/acp-logos/logo-02.svg)![](https://devin.ai/images/acp-logos/logo-05.svg)![](https://devin.ai/images/acp-logos/logo-06.svg)![](https://devin.ai/images/acp-logos/logo-07.svg)![](https://devin.ai/images/acp-logos/logo-08.svg)![](https://devin.ai/images/acp-logos/logo-10.svg)![](https://devin.ai/images/acp-logos/logo-11.svg)

Fast ContextWhere is reconciliation scheduled?

### Instant codebase context

Fast Context finds the exact files and lines your agent needs—in milliseconds.

1 Bug

setFakeTimerMarker sets clock to false instead of resetting itBugFakeTimers.zig:188

3 Flags

Mark all as read

Test order dependency - first test assumes clean stateInvestigate25869.test.ts:20-23setFakeTimerMarker silently ignores errorsInformationalFakeTimers.zig:179-189Comment at line 185-187 is inconsistent with implementationInformationalFakeTimers.zig:185-187

### Never miss a detail

Rapidly (or deeply) review every agent diff—before you push.

![Leaderboard ranking SWE-1.6 against other coding models](https://devin.ai/images/desktop/free-models-leaderboard.svg)

### Free world-class models

Unlimited access to SWE-1.6, the fastest coding model in the world.

plan.md

To build a dashboard for real-time store sales data, we will stream events from Kafka over websockets and render them onto a three.js globe.

View planImplement in Cloud

### Effortless handoff to the cloud

The only IDE designed for you to close your laptop.

Customers

## Teams building with Devin Desktop

RampHarveyNVIDIAModalIntact Financial

![Ramp logo](https://devin.ai/images/blog/devin-desktop/logos/ramp.svg)

> Devin Desktop makes it easy to dispatch and monitor our array of agents from a single command center. We're excited to partner with Cognition to bring the agents Ramp engineers already use into one shared workspace, making it easier to jump between tasks, preserve context, and get more done.

Shaiyon HaririResearch Engineer

![Harvey logo](https://devin.ai/images/blog/devin-desktop/logos/harvey.svg)

> At Harvey, we built our internal background agent, Spectre, to work across long-running engineering efforts while carrying organizational context for our legal research, engineering, product, and design teams to seamlessly collaborate. With Devin Desktop's support for custom background agents, that context now extends to every engineer's laptop, so humans and agents work from the same shared understanding instead of starting from scratch.

Joey WangEngineering Lead

![NVIDIA logo](https://devin.ai/images/blog/devin-desktop/logos/nvidia.svg)

> NVIDIA is joining Cognition's research preview for multi-agent support in Devin Desktop. Our engineers run multiple agents across complex workflows every day, and we're excited to help define how they share context and coordinate in one place.

Subhash RanjanEngineering Lead - AI Tools

![Modal logo](https://devin.ai/images/blog/devin-desktop/logos/modal.svg)

> We've been working closely with Cognition as a design partner on multi-agent support in Devin Desktop. Our engineers run multiple agents every day and Devin Desktop is the first tool that lets them manage all of them together, with shared context, from one place.

Rahul ChalamalaMember of Technical Staff

![Intact Financial logo](https://devin.ai/images/blog/devin-desktop/logos/intact.svg)

> Devin Desktop gives our teams the same intelligent agent experience, but with the full permissions and flexibility of their local machines. For development work that benefits from a faster, more hands-on environment, it's a natural fit. It's snappier, it's accessible, and it fits the way a lot of our developers are working today.

Ciprian NechitaSenior IT Architect

## Make Devin Desktop your own

Extend Devin with the tools, skills, and plugins your team already uses.

![Slack logo](https://devin.ai/images/integrations/slack.svg)

Slack

MCP Server

Search channels and messages, send and read messages, and access user profiles.

![ESLint logo](https://devin.ai/images/integrations/eslint.svg)

ESLint

Extension

Find and fix problems in your JavaScript and TypeScript code.

![Linear logo](https://devin.ai/images/integrations/linear.svg)

Linear

MCP Server

List, create, update, and query issues, projects, initiatives, cycles, and comments.

![rust-analyzer logo](https://devin.ai/images/integrations/rust-analyzer.svg)

rust-analyzer

Language Server

Code completion, go-to-definition, and inline diagnostics for Rust.

![Notion logo](https://devin.ai/images/integrations/notion.svg)

Notion

MCP Server

Retrieve and manage pages, databases, and comments; search across your workspace.

![Prettier logo](https://devin.ai/images/integrations/prettier.svg)

Prettier

Extension

Opinionated code formatter that enforces a consistent style across your codebase.

![Figma logo](https://devin.ai/images/integrations/figma.svg)

Figma

MCP Server

Get files, nodes, and images; manage comments, components, styles, and webhooks.

![clangd logo](https://devin.ai/images/integrations/clangd.svg)

clangd

Language Server

C and C++ language server with completion, navigation, and diagnostics.

![Sentry logo](https://devin.ai/images/integrations/sentry.svg)

Sentry

MCP Server

Retrieve issue data and stack traces; search, filter, and update issue status.

![Windsurf Pyright logo](https://devin.ai/images/integrations/pyright.svg)

Windsurf Pyright

Extension

Fast type checking, IntelliSense, and diagnostics for Python.

![Stripe logo](https://devin.ai/images/integrations/stripe.svg)

Stripe

MCP Server

Create and manage customers, products, subscriptions, invoices, payouts, and refunds.

![gopls logo](https://devin.ai/images/integrations/gopls.svg)

gopls

Language Server

The official Go language server for completion, navigation, and refactoring.

![Vercel logo](https://devin.ai/images/integrations/vercel.svg)

Vercel

MCP Server

Manage projects and deployments, analyze logs, and search Vercel documentation.

![Datadog logo](https://devin.ai/images/integrations/datadog.svg)

Datadog

MCP Server

Retrieve telemetry insights and manage incidents, monitors, logs, dashboards, and traces.

![Atlassian logo](https://devin.ai/images/integrations/atlassian.svg)

Atlassian

MCP Server

Access Jira and Confluence — manage issues and create enterprise documentation.

Show more +

## So good you can't work without it

[Download for Linux](https://devin.ai/download)Visit on desktop to download [Sign up](https://app.devin.ai/auth/signup) [Request a demo →](https://cognition.com/contact)

PRICING OVERVIEW

## Learn about our plans

Free

$0

[Download](https://devin.ai/download)

ProPOPULAR

$20per month

[Select plan](https://app.devin.ai/auth/signup)

MaxNEW

$200per month

[Select plan](https://app.devin.ai/signup)

Teams

$80/mo + $40/mo per full seat

[Select plan](https://app.devin.ai/signup)

Enterprise

Let's talk

[Contact us](https://cognition.com/get-started#company)

STATS

## Trusted by developers.

1M+

UsersTrusted by over a million developers worldwide

4000+

Enterprise CustomersStartups, agencies, and enterprises

## Frequently Asked Questions

What is Devin Desktop?

Devin Desktop is the new name for Windsurf. We’re building on the IDE foundation of Windsurf to introduce the command center for managing all your agents in one place. The Agent Command Center (Spaces, Kanban view, and multi-agent management) is front and center, while the full IDE experience you know remains fully accessible.

[Read the announcement →](https://devin.ai/blog/windsurf-is-now-devin-desktop)

How do I upgrade to Devin Desktop from Windsurf?

Devin Desktop arrives as a standard over-the-air update, so your plan, pricing, extensions, and settings all carry over automatically. You can also download the latest Devin Desktop version from the [download page](https://devin.ai/download).

Will I lose anything if I update?

The IDE, your extensions, workflows, settings, and in-progress work will all remain intact and will be fully migrated when you update. Only the name and branding are changing.

[Learn more in the docs →](https://docs.devin.ai/desktop/devin-desktop-faq)

Does my plan or pricing change?

No. Your current plan and pricing stay exactly the same, including legacy Windsurf Enterprise plans.

[Learn more in the docs →](https://docs.devin.ai/desktop/devin-desktop-faq)

What is happening to JetBrains support?

Windsurf for JetBrains (IntelliJ IDEA, PyCharm, WebStorm, and more) continues to be available for download.

[Get Windsurf for JetBrains →](https://devin.ai/jetbrains)

[Privacy Policy](https://cognition.com/pages/privacy-policy) [Terms of Service](https://cognition.com/pages/terms-of-service) [Your Privacy Choices](https://devin.ai/privacy-choices)

[LinkedIn](https://www.linkedin.com/company/cognition-ai-labs/) [X (Twitter)](https://x.com/cognition)
