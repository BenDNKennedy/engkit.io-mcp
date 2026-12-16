# EngKit.io — Deterministic Physical & Applied Engineering MCP Server

<a href="https://glama.ai/mcp/servers/BenDNKennedy/engkit.io-mcp">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/BenDNKennedy/engkit.io-mcp/badge" alt="EngKit.io Engineering Solvers MCP server" />
</a>

[![Add to Cursor](https://img.shields.io/badge/Cursor-Add_EngKit.io_MCP-09090B?style=for-the-badge&logo=cursor&logoColor=white)](cursor://anysphere.cursor-deeplink/mcp/install?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ==)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_EngKit.io_MCP-2563EB?style=for-the-badge&logo=visualstudiocode&logoColor=white)](vscode:mcp/install?%7B%22name%22%3A%22engkit%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.engkit.io%2Fv1%22%7D)

**Live Streamable HTTP Endpoint:** `https://mcp.engkit.io/v1`  
**Developer Portal & API Keys:** [https://engkit.io/mcp](https://engkit.io/mcp)

**EngKit.io** connects AI coding environments and engineering assistants to **1,239 deterministic, unit-checked physical & applied engineering solvers**, **1,104 verified NIST/CODATA physical, material, fluid, and thermodynamic constants**, and a **dimensional SI / US Customary unit conversion engine**. Every calculation returns exact numeric outputs, governing standard citations (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`), inline interactive MCP App plots and schematics (`ui://engkit/solver-view`), and a pre-filled **Glass-Box verification URL** (`https://engkit.io/tools/<slug>?s=...&utm_source=mcp`) so engineers can audit equations and export LaTeX/Markdown/CSV reports in one click.

---

## 1-Click & CLI Installation

EngKit.io is a **stateless remote Streamable HTTP MCP server**—no local `Node.js` runtime, Docker container, or repository clone is required.

### 1-Click IDE Links
- **Add to Cursor:** [`cursor://anysphere.cursor-deeplink/mcp/install?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ==`](cursor://anysphere.cursor-deeplink/mcp/install?name=engkit&config=eyJ1cmwiOiJodHRwczovL21jcC5lbmdraXQuaW8vdjEifQ==)
- **Install in VS Code:** [`vscode:mcp/install?%7B%22name%22%3A%22engkit%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.engkit.io%2Fv1%22%7D`](vscode:mcp/install?%7B%22name%22%3A%22engkit%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.engkit.io%2Fv1%22%7D)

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

## 5 Engineering & Applied Science Disciplines (`1,239` Solvers)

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
| `search_tools` | Free, unauthenticated (`0` quota) | **Catalog discovery:** find matching `tool_id` entries across `1,239` physical & applied engineering solvers by keyword, discipline (`me_ae`, `ece`, `civil`, `chem`, `math_physics`), or standard (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`). | `query`, `domain?`, `standard?`, `limit?` (`1..20`) |
| `get_tool_schema` | Free, unauthenticated (`0` quota) | **Parameter contract inspection:** retrieve exact input keys, required SI/US units, numeric bounds, defaults, enum options, output keys, and standard edition basis for one `tool_id`. | `tool_id` |
| `run_tool` | OAuth 2.1 or API key (`1` call) | **Single-point solver execution:** evaluate one deterministic solver at a single operating point; returns unit-checked outputs, standard basis, inline plots/schematics (`ui://engkit/solver-view`), and a pre-filled `interactive_url`. | `tool_id`, `inputs` |
| `run_parameter_sweep` | OAuth 2.1 or API key (`ceil(n/10)` calls) | **1D parametric trade study:** sweep one numeric input parameter across `1..100` values while holding remaining baseline inputs constant. | `tool_id`, `base_inputs`, `sweep_param`, `values` |
| `search_constants` | Free, unauthenticated (`0` quota) | **Reference constant lookup:** look up `1,104` verified NIST/CODATA fundamental constants and engineering material, fluid, and thermodynamic properties. | `query`, `category?`, `limit?` (`1..25`) |
| `convert_units` | Free, unauthenticated (`0` quota) | **Dimensional unit conversion:** convert between dimensionally compatible simple or compound SI and US Customary engineering units (`psi <-> MPa`, `kip*ft <-> kN*m`, `gpm <-> m^3/s`, `BTU/(hr*ft*degF) <-> W/(m*K)`, affine & `ΔT` temperatures). | `value`, `from_unit`, `to_unit`, `is_temperature_delta?` |

*Note:* Parameter and dimensional validation always run **before** metering—out-of-bounds, unknown-parameter, or dimension-mismatch errors return actionable correction hints and deduct **0** user quota.

---

## Authentication & Free Tier

- **Zero-Auth Discovery & Unit Conversion:** `search_tools`, `get_tool_schema`, `search_constants`, and `convert_units` work immediately with zero configuration.
- **1-Click OAuth 2.1 (PKCE `S256`):** Claude Connectors, ChatGPT, Cursor, and VS Code automatically discover `https://mcp.engkit.io/.well-known/oauth-protected-resource/v1` and prompt for 1-click sign-in on first `run_tool` or `run_parameter_sweep` execution.
- **Static API Keys (`ek_live_...`):** Generate or revoke keys at [https://engkit.io/mcp](https://engkit.io/mcp). Free verified accounts include **150 billable solver calls/month** (`Pro`: `5,000/mo`, `Builder`: `25,000/mo`).

---

## License & Companion Repository

This companion repository contains the public MCP distribution manifests (`server.json`, `plugin.json`, `mcp.json`, `gemini-extension.json`, `GEMINI.md`, `llms-install.md`, `glama.json`, and `skills/`) for **EngKit.io** under the [MIT License](./LICENSE).
