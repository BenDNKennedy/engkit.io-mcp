# EngKit.io MCP Server

Remote MCP server giving AI assistants access to **1,261 unit-checked engineering solvers**, **1,126 NIST/CODATA constants**, and a **dimensional SI / US unit converter**.

Outputs include standard citations (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`), inline plots/schematics, and a pre-filled `engkit.io` link to inspect the math or export a 1-page PDF calc sheet.

[![Add to Cursor](https://img.shields.io/badge/Cursor-Add_EngKit.io_MCP-334155?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_EngKit.io_MCP-2563EB?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522EngKit.io%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.engkit.io%252Fv1%2522%257D)
[![Gemini CLI Extension](https://img.shields.io/badge/Gemini_CLI-Install_Extension-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://geminicli.com/extensions/?name=BenDNKennedyengkitio-mcp)

- **Endpoint (Streamable HTTP):** `https://mcp.engkit.io/v1`
- **API Keys & Docs:** [engkit.io/mcp](https://engkit.io/mcp)

## Registries & Directories

| Directory | Details |
| :--- | :--- |
| <a href="https://registry.modelcontextprotocol.io/v0.1/servers/io.engkit%2Fmcp/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-io.engkit%2Fmcp-0284C7?style=flat" alt="Official MCP Registry" /></a> | Verified domain namespace [`io.engkit/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/io.engkit%2Fmcp/versions/latest) |
| <a href="https://glama.ai/mcp/connectors/io.engkit/mcp"><img src="https://glama.ai/mcp/connectors/io.engkit/mcp/badges/score.svg" alt="EngKit.io Engineering Solvers MCP connector – tool definition quality and endpoint health on Glama" /></a> | Schema quality and endpoint health on [Glama](https://glama.ai/mcp/connectors/io.engkit/mcp) |
| <a href="https://mcptry.com/servers/io.engkit/mcp"><img src="https://img.shields.io/badge/mcptry-Live_Playground-0D9488?style=flat" alt="mcptry Playground" /></a> | Browser playground for zero-auth tools on [mcptry](https://mcptry.com/servers/io.engkit/mcp) |
| <a href="https://mcpservers.org/servers/engkit-io-mcp"><img src="https://img.shields.io/badge/MCP_Servers-Directory-1E293B?style=flat" alt="MCP Servers Directory" /></a> | Server listing on [mcpservers.org](https://mcpservers.org/servers/engkit-io-mcp) |
| <a href="https://geminicli.com/extensions/?name=BenDNKennedyengkitio-mcp"><img src="https://img.shields.io/badge/Gemini_CLI-Extension-4285F4?style=flat&logo=googlegemini&logoColor=white" alt="Gemini CLI Extension" /></a> | Official extension listing on [geminicli.com](https://geminicli.com/extensions/?name=BenDNKennedyengkitio-mcp) |
| <a href="https://grok-build.directory/plugins/engkitio-engineering-solvers"><img src="https://img.shields.io/badge/Grok_Build-Plugin_Directory-4F46E5?style=flat" alt="Grok Build Directory" /></a> | 1-click plugin install on [Grok Build (Cursor) Directory](https://grok-build.directory/plugins/engkitio-engineering-solvers) |
| <a href="https://www.claudeai.directory/launches/engkit-io" target="_blank" rel="noopener"><img src="https://www.claudeai.directory/badge/engkit-io?theme=dark" alt="EngKit.io - Listed on Claude AI Directory" height="36" /></a> | Listing on [Claude AI Directory](https://www.claudeai.directory/launches/engkit-io) |


## Install

Remote HTTP only — no local Node.js, Docker, or repo clone needed.

```bash
# Claude Code (auto-discovers OAuth 2.1 on first solver run)
claude mcp add --transport http engkit https://mcp.engkit.io/v1

# Claude Code (headless / static API key)
claude mcp add --transport http engkit https://mcp.engkit.io/v1 \
  --header "Authorization: Bearer ek_live_YOUR_API_KEY"

# Cursor CLI
cursor --add-mcp '{"name":"engkit","url":"https://mcp.engkit.io/v1"}'

# VS Code CLI
code --add-mcp '{"name":"EngKit.io","type":"http","url":"https://mcp.engkit.io/v1"}'

# Gemini CLI
gemini extensions install https://github.com/BenDNKennedy/engkit.io-mcp
```

## Tools

| Tool | Auth | What it does |
| :--- | :--- | :--- |
| `search_tools` | Free (no auth) | Search all 1,261 solvers by keyword, domain, or standard |
| `get_tool_schema` | Free (no auth) | Get required inputs, units, bounds, and outputs for a `tool_id` |
| `run_tool` | OAuth / API key | Run a solver at one operating point; returns results, plots, and verification URL |
| `run_parameter_sweep` | OAuth / API key | Sweep one numeric input across multiple points (`<= 5` Free, `<= 25` Pro) |
| `search_constants` | Free (no auth) | Look up 1,126 NIST/CODATA, material, fluid, and thermodynamic constants |
| `convert_units` | Free (no auth) | Convert simple or compound SI/US units (e.g. `psi <-> MPa`, `BTU/(hr*ft*degF) <-> W/(m*K)`) |

Validation runs before metering — invalid inputs or unit mismatches cost `0` quota.

## Coverage

- **Mechanical & Aerospace (`me_ae`):** Mechanics of materials, thermo, fluids, heat transfer, vibrations, machine design (AGMA/ASME), aerodynamics, propulsion, orbital mechanics
- **Electrical & Computer (`ece`):** Circuits, op-amps, power electronics, IPC-2221A PCB traces, 3-phase power, RF/antennas, DSP, controls, embedded/RTOS, robotics
- **Civil & Structural (`civil`):** Structural analysis, ACI 318 concrete, AISC 360 steel, ASCE 7 loads, geotech/foundations, hydraulics, transportation/AASHTO
- **Chemical & Process (`chem`):** Material/energy balances, VLE, distillation, CSTR/PFR reactors, process control, API 520 relief sizing
- **Math & Physics (`math_physics`):** Calculus, ODEs, linear algebra, numerical methods, stats/uncertainty, statics, dynamics, optics, quantum, E&M

## Auth & Limits

- **No auth needed** for `search_tools`, `get_tool_schema`, `search_constants`, and `convert_units`.
- **OAuth 2.1 (PKCE)** is auto-discovered by Claude, ChatGPT, Cursor, and VS Code on the first `run_tool` call.
- **API keys (`ek_live_...`)** can be generated at [engkit.io/mcp](https://engkit.io/mcp). Free accounts include **150 solver calls/month** (`Pro`: 5,000/mo, `Builder`: 25,000/mo).

## License

This repo holds the public MCP manifests and skills for EngKit.io under the [MIT License](./LICENSE).
