<p align="center"><img src="assets/banner.png" alt="FluxonLab skill" width="100%"></p>

# FluxonLab skill

This skill teaches an AI app how to work in your [FluxonLab](https://fluxonlab.com) account: which tool fits which job, how to
get a price, when to wait for your yes, and how to deliver the files. It follows the [Agent Skills](https://agentskills.io)
format and works with the FluxonLab MCP server.

Version 0.3.0.

## Get the skill

**With the MCP connection.** Apps that load skills from MCP servers receive this skill when you connect FluxonLab, and you
install nothing here. Claude and Claude Code do this on Pro, Max and Ultra plans. In Team and Enterprise organizations an
administrator turns it on.

**With the skills CLI.** For other apps that support Agent Skills:

```bash
npx skills add Fluxonlab-Digital-Studio/fluxonlab-skills
```

**By hand.** Copy the [fluxonlab folder](fluxonlab/) into the skills folder of your app.

## Connect your account

The skill needs the FluxonLab MCP server. Its address is `https://app.fluxonlab.com/mcp`. In Claude Code:

```bash
claude mcp add --transport http fluxonlab https://app.fluxonlab.com/mcp
```

Then open `/mcp`, choose `fluxonlab` and sign in. Sign-in happens in your browser and you copy no key. The
[connection guide](fluxonlab/references/connect.md) covers Codex, Cursor and other apps.

## Things to ask

- "Make a square product photo of a ceramic mug on an oak table. Tell me the price first."
- "Translate this page into German and keep the tone."
- "Find a FlowHub workflow that files the invoices from my mail."
- "Search for a calm instrumental track and show its license."
- "Put today's files into the Café launch project."

A Free account can do all of this. FlowHub runs, page building in Design Studio, Motion downloads and full prompt texts need
a Creator, Pro or Scale membership. The [tool reference](fluxonlab/references/tools.md) marks what Free includes.

## How spending works

Paid work costs Flux Credits (FC). Your assistant asks FluxonLab for the price, tells you the amount and waits for your yes.
For a FlowHub run it shows the highest amount the run can cost, and what the run does outside FluxonLab. If a call times out,
the assistant repeats it with the same request ID, so FluxonLab sees one job and you pay once. Details are in the
[credits guide](fluxonlab/references/credits.md).

## What is in this repository

| Path | What it holds |
|---|---|
| [fluxonlab/SKILL.md](fluxonlab/SKILL.md) | The rules, and the steps for a media job |
| [references/recipes.md](fluxonlab/references/recipes.md) | Labs text, prompts, libraries, FlowHub, Design Studio, Motion and projects |
| [references/credits.md](fluxonlab/references/credits.md) | Prices, approvals and retries |
| [references/safety.md](fluxonlab/references/safety.md) | Outside effects, people in pictures, private links |
| [references/connect.md](fluxonlab/references/connect.md) | Connecting an app and fixing permissions |
| [references/tools.md](fluxonlab/references/tools.md) | Every tool with its plan and permission |
| [fluxonlab-skill.manifest.json](fluxonlab-skill.manifest.json) | Size and SHA-256 of each file |

FluxonLab generates these files from the source of its MCP server. Found a mistake? Open an issue or write to
[support@fluxonlab.com](mailto:support@fluxonlab.com).

[Website](https://fluxonlab.com) · [MCP page](https://fluxonlab.com/mcp/) · [Pricing](https://fluxonlab.com/pricing/)

## License

See [LICENSE](LICENSE) for the MIT license.
