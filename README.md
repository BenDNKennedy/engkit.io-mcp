# EngKit.io — Deterministic Physical & Applied Engineering MCP Server

[![Add to Cursor](https://img.shields.io/badge/Cursor-Add_EngKit.io_MCP-334155?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_EngKit.io_MCP-2563EB?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522engkit%2522%252C%2522type%2522%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.engkit.io%252Fv1%2522%257D)

## Registries & Directories
<p>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/io.engkit%2Fmcp/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-io.engkit%2Fmcp-0284C7?style=flat" alt="Official MCP Registry" /></a>
  <a href="https://glama.ai/mcp/connectors/io.engkit/mcp"><img src="https://glama.ai/mcp/connectors/io.engkit/mcp/badges/score.svg" alt="EngKit.io Engineering Solvers MCP connector – tool definition quality and endpoint health on Glama" /></a>
  <a href="[https://mcptry.com/servers/io.engkit/mcp](https://mcptry.com/servers/io.engkit/mcp)"><img src="https://img.shields.io/badge/mcptry-Live_Playground-0D9488?style=flat" alt="mcptry Playground" /></a>
  <a href="https://grok-build.directory/plugins/engkitio-engineering-solvers"><img src="https://img.shields.io/badge/Grok_Build-Plugin_Directory-4F46E5?style=flat" alt="Grok Build Directory" /></a>
</p>

<p>
  <a href="https://www.claudeai.directory/launches/engkit-io" target="_blank" rel="noopener"><img src="https://www.claudeai.directory/badge/engkit-io?theme=dark" alt="EngKit.io - Listed on Claude AI Directory" height="44" /></a>
</p>

- **Official MCP Registry:** [`io.engkit/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/io.engkit%2Fmcp/versions/latest)
- **Glama MCP Directory:** [`glama.ai/mcp/connectors/io.engkit/mcp`](https://glama.ai/mcp/connectors/io.engkit/mcp)
- **Grok Build (Cursor) Directory:** [`grok-build.directory/plugins/engkitio-engineering-solvers`](https://grok-build.directory/plugins/engkitio-engineering-solvers)
- **mcptry Playground:** [`[mcptry.com](https://mcptry.com/servers/io.engkit/mcp)`]([https://mcptry.com/servers/io.engkit/mcp](https://mcptry.com/servers/io.engkit/mcp))
- **Claude AI Directory:** [`claudeai.directory/launches/engkit-io`](https://www.claudeai.directory/launches/engkit-io)

**Live Streamable HTTP Endpoint:** [`https://mcp.engkit.io/v1`](https://mcp.engkit.io/v1)  

**Developer Portal & API Keys:** [https://engkit.io/mcp](https://engkit.io/mcp)

**EngKit.io** connects AI coding environments and engineering assistants to **1,261 deterministic, unit-checked physical & applied engineering solvers**, **1,126 verified NIST/CODATA physical, material, fluid, and thermodynamic constants**, and a **dimensional SI / US Customary unit conversion engine**. Every calculation returns exact numeric outputs, governing standard citations (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`), inline interactive MCP App plots and schematics (`ui://engkit/solver-view`), and a pre-filled **Glass-Box verification URL** on `https://engkit.io` so engineers can audit equations and export 1-page PDF calculation sheets or LaTeX/Markdown/CSV reports in one click.


---

## 1-Click & CLI Installation

EngKit.io is a **stateless remote Streamable HTTP MCP server**. No local `Node.js` runtime, Docker container, or repository clone is required.

### 1-Click IDE Links
- **Add to Cursor:** [Install EngKit.io in Cursor](https://cursor.com/en/install-mcp?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ%3D%3D)
- **Install in VS Code:** [Install EngKit.io in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522engkit%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.engkit.io%252Fv1%2522%257D)

### CLI Fallbacks

**Claude Code (OAuth 2.1 auto-discovered on first solver run):**
```bash
claude mcp add --transport http engkit https://mcp.engkit.io/v1
```

**Claude Code (with static `ek_live_...` API key for headless / CI scripts):**
```bash
claude mcp add --transport http engkit https://mcp.engkit.io/v1 \
  --header "Authorization: Bearer ek_live_YOUR_API_KEY"
```

**Cursor CLI:**
```bash
cursor --add-mcp '{"name":"engkit","url":"https://mcp.engkit.io/v1"}'
```

**VS Code CLI:**
```bash
code --add-mcp '{"name":"engkit","type":"http","url":"https://mcp.engkit.io/v1"}'
```

**Gemini CLI Extension:**
```bash
gemini extensions install https://github.com/BenDNKennedy/engkit.io-mcp
```

---

## 5 Engineering & Applied Science Disciplines (`1,261` Solvers)

| Discipline (`domain`) | Solvers | Core Specialties & Governing Standards |
| --- | ---: | --- |
| **Mechanical & Aerospace Engineering** (`me_ae`) | `320` | Mechanics of materials, thermodynamics, fluid mechanics, heat transfer, mechanical vibrations, machine design (AGMA, ASME), manufacturing/metrology, aerodynamics & propulsion, flight & orbital mechanics, nuclear/energy systems, biomechanics, and reliability/operations research. |
| **Electrical & Computer Engineering** (`ece`) | `298` | Circuit analysis, op-amp & analog microelectronics, power electronics, IPC-2221A PCB trace sizing, three-phase power systems, RF/antennas & optical/5G PHY links, DSP, control systems, embedded/RTOS/computer architecture, IEEE-754 precision, and robotics kinematics. |
| **Civil & Structural Engineering** (`civil`) | `110` | Structural analysis, ACI 318 reinforced concrete, AISC 360 structural steel, ASCE 7 wind/seismic/snow loads, geotechnical engineering & foundations, open-channel & pipe hydraulics, transportation/AASHTO pavements, and water/air treatment (plus cross-searchable rigid-body statics). |
| **Chemical & Process Engineering** (`chem`) | `77` | Material & energy balances, chemical thermodynamics & VLE, McCabe-Thiele distillation & separation processes, CSTR/PFR chemical reaction engineering, process control (IMC/Cohen-Coon), and API 520 pressure-relief safety sizing. |
| **Engineering Math & Physics** (`math_physics`) | `434` | Multivariable calculus, ODEs & Laplace transforms, numerical methods, linear algebra, discrete optimization, probability/statistics & uncertainty propagation, rigid-body statics, kinematics/dynamics, thermal physics, waves/acoustics, optics/photonics, quantum physics, and electromagnetism. |

---

## 6-Tool `verb_noun` MCP Gateway Contract

All 6 tools declare orthogonal single responsibilities with strict read-only, deterministic annotations (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`).

| Tool | Auth & Quota | Single Responsibility | Arguments |
| --- | --- | --- | --- |
| `search_tools` | Free, unauthenticated (`0` quota) | **Catalog discovery:** find matching `tool_id` entries across `1,261` physical & applied engineering solvers by keyword, discipline (`me_ae`, `ece`, `civil`, `chem`, `math_physics`), or standard (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`). | `query`, `domain?`, `standard?`, `limit?` (`1..20`) |
| `get_tool_schema` | Free, unauthenticated (`0` quota) | **Parameter contract inspection:** retrieve exact input keys, required SI/US units, numeric bounds, defaults, enum options, output keys, and standard edition basis for one `tool_id`. | `tool_id` |
| `run_tool` | OAuth 2.1 or API key (`1` call) | **Single-point solver execution:** evaluate one deterministic solver at a single operating point; returns unit-checked outputs, standard basis, inline plots/schematics (`ui://engkit/solver-view`), and a pre-filled Glass-Box verification link. | `tool_id`, `inputs` |
| `run_parameter_sweep` | OAuth 2.1 or API key (`1` call) | **1D parametric trade study:** sweep one numeric input parameter across multiple operating points (`<= 5` points on Free, `<= 25` on Pro) while holding remaining baseline inputs constant. | `tool_id`, `base_inputs`, `sweep_param`, `values` |
| `search_constants` | Free, unauthenticated (`0` quota) | **Reference constant lookup:** look up `1,104` verified NIST/CODATA fundamental constants and engineering material, fluid, and thermodynamic properties. | `query`, `category?`, `limit?` (`1..25`) |
| `convert_units` | Free, unauthenticated (`0` quota) | **Dimensional unit conversion:** convert between dimensionally compatible simple or compound SI and US Customary engineering units (`psi <-> MPa`, `kip*ft <-> kN*m`, `gpm <-> m^3/s`, `BTU/(hr*ft*degF) <-> W/(m*K)`, affine & `ΔT` temperatures). | `value`, `from_unit`, `to_unit`, `is_temperature_delta?` |

*Note:* Parameter and dimensional validation run **before** metering. Out-of-bounds, unknown-parameter, or dimension-mismatch errors return correction hints and deduct **0** user quota.

---

## Authentication & Free Tier

- **Zero-Auth Discovery & Unit Conversion:** `search_tools`, `get_tool_schema`, `search_constants`, and `convert_units` work immediately with zero configuration.
- **1-Click OAuth 2.1 (PKCE `S256`):** Claude Connectors, ChatGPT, Cursor, and VS Code automatically discover `[https://mcp.engkit.io/.well-known/oauth-protected-resource/v1](https://mcp.engkit.io/.well-known/oauth-protected-resource/v1)` and prompt for 1-click sign-in on first `run_tool` or `run_parameter_sweep` execution.
- **Static API Keys (`ek_live_...`):** Generate or revoke keys at [https://engkit.io/mcp](https://engkit.io/mcp). Free verified accounts include **150 billable solver calls/month** (`Pro`: `5,000/mo`, `Builder`: `25,000/mo`).

---

## License & Companion Repository

This companion repository contains the public MCP distribution manifests (`server.json`, `plugin.json`, `mcp.json`, `gemini-extension.json`, `GEMINI.md`, `llms-install.md`, `glama.json`, and `skills/`) for **EngKit.io** under the [MIT License](./LICENSE).
