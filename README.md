<!-- mcp-name: io.github.HorizunGroup/naviscoord-mcp -->

# NavisCoord: an MCP server that turns Autodesk Navisworks clashes into coordination decisions

**NavisCoord** is an open-source Model Context Protocol (MCP) server for **Autodesk Navisworks Manage**. It lets an AI agent in Claude, ChatGPT or Codex read the clash tests of the open model and return prioritized issues, root causes and a work plan by trade. Made for BIM and VDC coordinators by Horizun Group (Miami, USA). MIT licence. This free edition is 1.1.2, for Navisworks Manage 2024–2026; the current edition is NavisCoord Pro.

![NavisCoord turns raw Navisworks clashes into coordination decisions in five steps](docs/assets/naviscoord-flow.svg)

**v1.1.2** · 53 tools · Windows · Navisworks Manage 2024, 2025 and 2026 · Claude Desktop, Claude Code, ChatGPT Desktop Work and Codex · December 2026 · [Español](README.es.md)

**[Download 1.1.2](https://github.com/HorizunGroup/naviscoord-mcp/releases/tag/v1.1.2)** · [Get started](docs/INSTALL.md) · [Tool guide](docs/TOOLS.md) · [NavisCoord Pro](https://horizunhub.com/en/apps/naviscoord-pro/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp)

[![CI](https://github.com/HorizunGroup/naviscoord-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/HorizunGroup/naviscoord-mcp/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/HorizunGroup/naviscoord-mcp)](https://github.com/HorizunGroup/naviscoord-mcp/releases/latest)
[![MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Navisworks](https://img.shields.io/badge/Navisworks%20Manage-2024–2026-0696d7)](docs/INSTALL.md)
[![HorizunGroup/naviscoord-mcp MCP server](https://glama.ai/mcp/servers/HorizunGroup/naviscoord-mcp/badges/score.svg)](https://glama.ai/mcp/servers/HorizunGroup/naviscoord-mcp)

## Which edition to use: NavisCoord 1.1.2 (free) or NavisCoord Pro (current)

| | NavisCoord 1.1.2 (this repository) | NavisCoord Pro |
|---|---|---|
| Status, December 2026 | Available and free. Frozen: no new features or Navisworks versions | Current edition, in active development |
| Licence | MIT, open source | Included in the Horizun Pro plan |
| Navisworks Manage | 2024, 2025, 2026 | 2024, 2025, 2026, 2027 |
| Tools | 53 | 96 |
| Where to get it | [Release 1.1.2](https://github.com/HorizunGroup/naviscoord-mcp/releases/tag/v1.1.2) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.HorizunGroup%2Fnaviscoord-mcp/versions/latest) | [horizunhub.com/en/apps/naviscoord-pro](https://horizunhub.com/en/apps/naviscoord-pro/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp), installed with [Horizun Suite](https://horizunhub.com/en/apps/horizun-suite/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp) |

## What you can ask an AI agent to do in Navisworks

> "Analyze the open model. Show the most important coordination issues, explain their priority, and prepare the work plan. Show me the proposed changes before applying them."

| Ask for | Get back |
|---|---|
| "What needs attention first?" | Ranked issues with deterministic scores and the reasons behind them |
| "Are these really separate problems?" | Spatially bounded groups, duplicate collapse and traceable original clashes |
| "Could one change address several occurrences?" | Root-cause hypotheses, measured evidence and every affected occurrence |
| "What changed since the last delivery?" | Persistent issue identities, saved snapshots and a comparison of changes |
| "Prepare the coordination meeting." | Work packages, trade ownership, narrative reports and PDF images |
| "Connect this to Revit and Power BI." | Authoring element IDs, structured handoff files and tables for downstream tools |
| "Apply the reviewed plan." | Targeted writes with document and revision checks, read back afterwards |

## Install NavisCoord in three steps

1. **Navisworks add-in:** close Navisworks and run [`Install-NavisCoord.ps1`](Install-NavisCoord.ps1). It detects your installed version, verifies the release checksums and backs up managed files.
2. **Your AI client:** install the desktop package or `.mcpb` from [Releases](https://github.com/HorizunGroup/naviscoord-mcp/releases/latest), following the [client instructions](docs/INSTALL.md).
3. Open Navisworks Manage, load your federation and ask: **"Check NavisCoord, identify the active document and analyze its clashes."**

| Client | Install |
|---|---|
| **ChatGPT Desktop (Work)** | Run the desktop-plugin installer, then open **Plugins → Personal → NavisCoord → Install** |
| **Codex** | Use the same personal plugin, or register the executable with `codex mcp add` |
| **Claude Desktop** | Install the release `.mcpb`, which includes the standalone server |
| **Claude Code** | Install `naviscoord-mcp@horizun-navis`, or register the executable with `claude mcp add` |

The desktop runtime includes its Python dependencies: no Python installation, API key or build tools are needed. ChatGPT Desktop uses a local plugin; OpenAI Platform, a tunnel and a runtime API key are not part of this installation ([OpenAI's desktop-plugin documentation](https://learn.chatgpt.com/docs/enterprise/plugin-management)).

## Compatibility: Navisworks versions and AI clients

As of December 2026, for NavisCoord 1.1.2:

| | |
|---|---|
| Operating system | Windows |
| Navisworks | A licensed Autodesk Navisworks Manage 2024, 2025 or 2026. Navisworks 2027 is supported in NavisCoord Pro |
| Not supported | Navisworks Freedom (a viewer with no add-in API and no Clash Detective; the installer refuses it) and Navisworks Simulate (no Clash Detective) |
| Without Navisworks | The standalone analysis engine can process saved exports |
| AI clients | ChatGPT Desktop (Work), Codex, Claude Desktop and Claude Code |

## How NavisCoord keeps the evidence inspectable

- **Conservative filtering:** a category name alone does not prove that a door, sleeve or slab overlap is intentional. Hosting and contact rules require relationship evidence.
- **Freshness checks:** changes to geometry, properties, saved selections or clash results invalidate the analysis used for derived writes.
- **Complete execution:** a folded decision retains its individual occurrences in write-back and Revit handoffs.
- **Measured proposals:** movement alternatives use element bounds. They are proposals to check against surrounding geometry and design constraints.
- **Delivery comparisons:** an issue missing from a later analysis is not automatically labelled "resolved". Coverage, exclusions and source changes remain visible.
- **Your coordination standard:** load a company profile to control disciplines, category and file mappings, tolerances, priorities and rules. [Start with the example profile](profiles/example-profile.json).

NavisCoord produces evidence and proposed coordination actions. Engineering approval and edits in the authoring application remain with the project team.

## Navisworks next to Revit, Civil 3D, MS Project and Power BI

Horizun makes one MCP server per application, and the agent carries files from one to the next. NavisCoord's handoff files carry the element IDs needed to continue in [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp) and the tables for [Horizun PBI MCP](https://github.com/HorizunGroup/horizun-pbi-mcp). In the Pro editions, the clash round trip between Navisworks and Revit is tested live: [Horizun ecosystem](https://horizunhub.com/en/ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp).

## Security and privacy

- **No telemetry.** No analytics, no account, no licence server. NavisCoord does not upload the model to a Horizun service.
- **Loopback only.** The server reaches the add-in at `127.0.0.1` on ports 8781–8788 with a per-session token; the add-in rejects any request that does not arrive on loopback.
- **Writes are rehearsed.** Tools that change the document check its fingerprint and, where they offer `dry_run`, show the preview first.
- **Signed binaries** from 1.1.2 onwards, with HORIZUN GROUP S.A.S.'s code-signing certificate.

Tool outputs can include model names, element properties, coordinates and images; your AI client receives them and passes them to its model provider under that provider's policy. [Privacy policy](docs/PRIVACY.md) · [Security model](docs/SECURITY-MODEL.md) · [Report a vulnerability](SECURITY.md)

## FAQ

### What is NavisCoord?

NavisCoord is an MCP server and a Navisworks add-in that connect an AI assistant to Autodesk Navisworks Manage. The assistant reads the clash tests of the open model, groups duplicates, ranks the issues with deterministic scores, proposes root causes and prepares work packages and reports. It is made by Horizun Group and published under the MIT licence.

### Is there an MCP server for Navisworks?

Yes. NavisCoord is an MCP server for Autodesk Navisworks Manage. The open-source edition, 1.1.2, has 53 tools and supports Navisworks Manage 2024 to 2026. NavisCoord Pro, the current edition, has 96 tools and adds Navisworks Manage 2027 (December 2026). Both run on the coordinator's Windows workstation.

### Is NavisCoord still free?

Yes. NavisCoord 1.1.2 remains available in this repository under the MIT licence, with its installer, signed binaries and source code. It is frozen: it receives no new features and no new Navisworks versions. Development continues in NavisCoord Pro, which comes with the Horizun Pro plan and installs with Horizun Suite.

### Can Claude or ChatGPT analyze Navisworks clashes?

Yes, with NavisCoord installed. Claude Desktop, Claude Code, ChatGPT Desktop (Work) and Codex call its tools to read Clash Detective results from the open model, collapse duplicates, rank issues and explain why each one matters. The analysis is deterministic and runs locally; the assistant presents and explains it.

### Which Navisworks versions and products does it support?

NavisCoord 1.1.2 supports Autodesk Navisworks Manage 2024, 2025 and 2026 on Windows. Navisworks Manage 2027 is supported in NavisCoord Pro. Navisworks Freedom and Navisworks Simulate are not supported because they have no Clash Detective, and Freedom has no add-in API.

### Does my model leave my computer?

NavisCoord does not upload the model anywhere and has no telemetry. The server talks to the add-in on the loopback address only. What a tool returns, such as element names, properties, coordinates and images, goes to the AI client you connected and to its model provider under that provider's policy.

### Does it change my Navisworks file?

Only when you ask. Analysis tools read. Tools that write, such as renaming, grouping or setting clash status, target the document that was analyzed, check that it has not changed since, show a preview where they offer `dry_run`, and read the result back.

### Who makes NavisCoord?

Horizun Group, a digital engineering firm for construction based in Miami, USA, operating since 2018. It also makes MCP servers for Autodesk Revit, Civil 3D, Microsoft Project and Power BI, all at [horizunhub.com](https://horizunhub.com/en/?utm_source=github&utm_medium=readme&utm_campaign=naviscoord-mcp).

## Documentation

| Document | What it covers |
|---|---|
| [Quick start](docs/QUICKSTART.md) · [Installation](docs/INSTALL.md) | First use and each client |
| [Tool guide](docs/TOOLS.md) | The 53 tools |
| [Profiles](docs/PROFILES.md) | Adapting disciplines, tolerances and rules to your standard |
| [Architecture](docs/ARCHITECTURE.md) · [Security model](docs/SECURITY-MODEL.md) · [Privacy](docs/PRIVACY.md) | How it is built and what it protects |
| [Release verification record](docs/RELEASE-1.0-VERIFICATION.md) · [Testing](docs/TESTING.md) | Automated checks, Navisworks acceptance tests and client verification |
| [Contributing](CONTRIBUTING.md) · [Releasing](docs/RELEASING.md) | `python -m pytest server/tests -q` and `dotnet run --project addin/NavisCoord.Tests -c Release` |

Try it on [Glama](https://glama.ai/mcp/servers/HorizunGroup/naviscoord-mcp) with the [MCP Inspector](https://glama.ai/mcp/inspector). [Report a problem](https://github.com/HorizunGroup/naviscoord-mcp/issues) with sensitive project information removed.

## Licence and trademarks

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Autodesk and Navisworks are registered trademarks of Autodesk, Inc. NavisCoord is not affiliated with or endorsed by Autodesk, OpenAI or Anthropic.
