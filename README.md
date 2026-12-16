# Kalman filters for agents

Your agent knows its training data and whatever ranks in a search. It doesn't
know what the people at the edge of a field are arguing about this week.

A [Kalman](https://kalman.sh) filter is a maintained record of where practitioners in one
field stand now: positions with who argues them, who pushes back and how
settled they are, hundreds of dated, sourced notes underneath, and a changelog.
Each one is rebuilt from the field's own sources every day. This repo packages
every filter as an Agent Skill, so your agent reads the right one when a task
falls in its field.

## Install

Claude Code:

    /plugin marketplace add jasonnovack/kalman-filters
    /plugin install kalman@kalman

Any agent that supports Agent Skills:

    npx skills add jasonnovack/kalman-filters

No install at all: add the line from any filter page's "Use this filter" box to
your AGENTS.md or CLAUDE.md, or point your agent at https://kalman.sh/filters.md once per
session.

## Filters

| Filter | Use when | Skill |
| --- | --- | --- |
| [Software Factories](https://kalman.sh/f/software-factories/) | planning or reviewing agentic software work | `kalman-software-factories` |
| [Macro Market Analysis](https://kalman.sh/f/macro-market-analysis/) | forming or reviewing a view on the economy or markets: rates, inflation, credit, the dollar or the AI investment cycle | `kalman-macro-market-analysis` |
| [Cryptography at Risk](https://kalman.sh/f/cryptography-at-risk/) | choosing, reviewing or migrating cryptography, or judging how exposed a system is to AI or quantum attacks | `kalman-cryptography-at-risk` |
| [AI Regulation and Compliance](https://kalman.sh/f/ai-regulation-and-compliance/) | scoping, building or launching an AI feature, or reviewing an AI compliance program | `kalman-ai-regulation-and-compliance` |
| [AI Coding Tools Market](https://kalman.sh/f/ai-coding-tools-market/) | judging a claim, deal or pricing decision in the AI coding tools market | `kalman-ai-coding-tools-market` |
| [Coding Agents](https://kalman.sh/f/coding-agents/) | choosing, configuring or troubleshooting a coding agent for day-to-day development | `kalman-coding-agents` |
| [Growth Marketing](https://kalman.sh/f/growth-marketing/) | planning or reviewing how an online product gets its first users and revenue, especially with AI agents | `kalman-growth-marketing` |
| [LLM Models and API Pricing](https://kalman.sh/f/llm-models-and-api-pricing/) | choosing, switching or budgeting an LLM or API model for a product or agent | `kalman-llm-models-and-api-pricing` |
| [MCP, Skills and Agent Context](https://kalman.sh/f/mcp-skills-and-agent-context/) | choosing how to give an agent tools, skills, instructions or context, or vetting what it installs | `kalman-mcp-skills-and-agent-context` |
| [New York Giants](https://kalman.sh/f/giants-football/) | forming or reviewing a view on the Giants' quarterback, coaching, roster, cap or draft decisions | `kalman-giants-football` |
| [Paid media on Google, Meta and LinkedIn](https://kalman.sh/f/paid-media-on-google-meta-and-linkedin/) | planning, auditing or explaining paid media spend on Google Ads, Meta or LinkedIn | `kalman-paid-media-on-google-meta-and-linkedin` |
| [Peptides and Metabolic Medicine](https://kalman.sh/f/peptides-and-metabolic-medicine/) | advising on, researching or writing about GLP-1 drugs, research peptides or compounding | `kalman-peptides-and-metabolic-medicine` |

## Does it help?

Each filter is tested blind: the same agent answers held-out questions with and
without the filter, and a judge on a different model scores both answers in
both orders without knowing which is which. Results, losses included, are on
each filter page.

## Want one for your field?

Request it at https://kalman.sh/create/. Requests are reviewed, and accepted ones are
drafted, published and then maintained daily.

---

Generated from https://kalman.sh/filters.md. The filters themselves live at https://kalman.sh.
