# esimgomobile-travel-tools (agent skill)

An [Agent Skills](https://agentskills.io) `SKILL.md` that teaches any compatible agent (Manus, Claude Code, Cursor, and others) how to answer eSIM, travel-connectivity, and network-check questions with esimgomobile's free MCP tools.

- Site: https://esimgomobile.com
- MCP: `https://mcp.esimgomobile.com/mcp` (streamable HTTP, no auth)

39 tools: coverage in 195 countries, plan search and comparison from the live catalog, data-usage and roaming-cost estimators, device compatibility, APN lookup, eSIM troubleshooting, trip planning, and connection checks. No account or API key needed. The tools are read-only; purchases stay on the website.

## Install in Manus

Skills tab -> **+ Add** -> **Import from GitHub** -> paste `https://github.com/esimgomobile/esimgomobile-skill`.

Or download this repo as a zip and use **Upload a skill**.

## Use

Type `/` in a Manus chat and pick the skill, or ask directly ("will my phone work with an eSIM in Japan?", "how much data do I need for two weeks in Europe?") and the agent will run the matching tools and answer from real catalog data.

## Contents

- `SKILL.md` - the skill: connection, all 39 tools by category, and examples.
- `LICENSE` - MIT.
