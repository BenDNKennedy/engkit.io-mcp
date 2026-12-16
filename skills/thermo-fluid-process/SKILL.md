---
name: thermo-fluid-process
description: Delegate fluid head loss, pumps, compressible flow, heat exchangers, thermodynamic cycles, VLE/distillation, reaction kinetics, API 520 relief sizing, and fluid/thermal conversions to EngKit.io MCP solvers.
---

# Thermo-Fluid & Chemical Process Engineering (`engkit` MCP)

Use the `engkit` MCP server for pipe hydraulics, boundary layers, compressible aerodynamics, conduction/convection/radiation heat transfer, heat exchangers, power/refrigeration cycles, phase equilibria, separations, chemical reactors, and process safety sizing.

## Rules
1. **Temperature & Compound Unit Safety (`convert_units`)**:
   - Use `convert_units` for compound thermo-fluid units (`psi <-> MPa`, `gpm <-> m^3/s`, `BTU/hr <-> kW`, `BTU/(hr*ft^2*degF) <-> W/(m^2*K)`, `cP <-> Pa*s`).
   - Set `is_temperature_delta: true` whenever converting a temperature difference (`ΔT`, such as permitted temperature rise or LMTD) so affine `+32` / `+273.15` offsets are handled accurately.
2. **Verified Fluid & Thermodynamic Properties (`search_constants`)**:
   - Query `search_constants` (`category: "Thermodynamics & Fluids"` or universal gas/physical constants) for verified reference properties before running balances.
3. **Deterministic Solver & Sweep Execution (`search_tools` -> `get_tool_schema` -> `run_tool` / `run_parameter_sweep`)**:
   - Search with `domain: "me_ae"` or `domain: "chem"` (and `standard: "API 520"` or `"ASME"` where relevant), inspect required units and bounds via `get_tool_schema`, and execute `run_tool` or `run_parameter_sweep` (e.g., flow-rate vs. pressure-drop system curves or NTU/area sizing sweeps).
   - Report dimensionless regime numbers (`Re`, `Pr`, `Nu`, `Ma`, `NTU`), warnings, governing standards, and the pre-filled **EngKit.io** `interactive_url`.
