# Tuyan scientific figure Skill v2

Plan, draw and review a series of scientific figures in your paper workspace. The Skill uses your agent's local tools and includes the complete **1.3.0** knowledge snapshot. The helpers run offline with Node.js 24+ and need no dependency installation.

## Install in your project

Back up an existing Skill before using the noninteractive installer. The Codex and Claude Code commands also register the public MCP. For the other clients, see the [setup guide](tuyan-scientific-figure/references/client-installation.md) for remote MCP configuration, manual installation, OpenClaw and Hermes.

| Client | One-line setup |
| --- | --- |
| Codex | `npx skills add yrjmdqmmx/Tuyan-Skill --skill tuyan-scientific-figure -y && codex mcp add tuyan --url https://tuyansci.cn/mcp` |
| Claude Code | `npx skills add yrjmdqmmx/Tuyan-Skill --skill tuyan-scientific-figure -y && claude mcp add --transport http tuyan https://tuyansci.cn/mcp` |
| OpenCode | `npx skills add yrjmdqmmx/Tuyan-Skill --skill tuyan-scientific-figure -y` |
| Antigravity | `npx skills add yrjmdqmmx/Tuyan-Skill --skill tuyan-scientific-figure -y` |
| DeepSeek Harness | `npx skills add yrjmdqmmx/Tuyan-Skill --skill tuyan-scientific-figure -y` |

## From Fig 1 to Fig 3

- **Choose a venue.** Check [v14 rules for 60 venues](tuyan-scientific-figure/references/journal-rules.md). Explore 12 journal style cards with official guideline links, original specimen designs and a DOI index. The cards contain no reproduced paper figures.
- **Keep colors consistent.** [Lock five palette roles](tuyan-scientific-figure/references/semantic-palettes.md), including a zero midpoint and cyclic phase. Select CVD-safe series colors, then reuse the same line styles and markers in every figure.
- **Check the text.** [Draft Chinese and English captions](tuyan-scientific-figure/references/pptx-and-captions.md) and flag conflicting panels, numbers, symbols or units against an SVG and a manuscript excerpt. Unverified details stay marked for the author.
- **Prepare slides.** Follow the editable PPTX guidance to preserve native shapes and text. Keep plots reproducible with source data, code and true SVG. Bind each review to the file you actually inspected.

## Privacy and verification

The local helpers upload nothing. The optional anonymous endpoint at https://tuyansci.cn/mcp serves public resources and one workflow tool with five enum fields. Never send research inputs or project settings. Check your own renderer's permissions and costs separately.

Run **npm test** for offline checks. The [public index](https://tuyansci.cn/.well-known/skills/index.json) lists published files and hashes. The monorepo exporter records source revision and file hashes in distribution.json. Update the whole directory together. See [runtime and palette notices](tuyan-scientific-figure/references/runtime-licenses.txt).

## Acceptance boundary

Codex was the first release's end-to-end acceptance client. The v2 tests cover local helpers and knowledge parity. The setup commands describe compatible interfaces. Confirm native Skill discovery and an MCP resource read in your client before reporting success. No model quality or publisher acceptance is certified.

## Need a visual workbench?

[Open Tuyan](https://tuyansci.cn) for Vector Studio, AntV Infographic Studio, Paper Projects, the live Top-Journal Style Gallery, one-click editable PPTX export and the Scientific Figure Benchmark Arena.
