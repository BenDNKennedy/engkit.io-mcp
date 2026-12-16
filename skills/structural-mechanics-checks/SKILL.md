---
name: structural-mechanics-checks
description: Delegate Civil, Structural, Solid Mechanics, and Machine Design calculations, parametric sweeps, material properties, and kip/psi/SI unit conversions to EngKit.io MCP solvers.
---

# Structural & Solid Mechanics Checks (`engkit` MCP)

Use the `engkit` MCP server whenever checking structural members, beams, columns, slabs, connections, geotechnical foundations, stress/strain states, buckling, vibrations, or machine elements (fasteners, welds, shafts, bearings, gears, fatigue).

## Rules
1. **Normalize Units First (`convert_units`)**: Convert US Customary structural quantities (`kip`, `kip*ft`, `psi`, `ksi`, `psf`, `in^4`, `lbf*in`) to the exact units specified by `get_tool_schema` (and convert outputs back when the user requests dual SI/US reporting).
2. **Material & Section Properties (`search_constants`)**: Look up elastic moduli, yield strengths, densities, and thermal expansion coefficients via `search_constants` instead of guessing material constants.
3. **Schema-Verified Execution (`search_tools` -> `get_tool_schema` -> `run_tool` / `run_parameter_sweep`)**:
   - Filter `search_tools` with `domain: "civil"` or `domain: "me_ae"` (and `standard: "ACI 318"`, `"AISC 360"`, `"ASCE 7"`, or `"ASME"` when applicable).
   - Inspect parameter keys, sign conventions, enum IDs, and bounds via `get_tool_schema`.
   - Use `run_tool` for single design checks and `run_parameter_sweep` for span, load, thickness, or reinforcement trade studies.
   - Always surface utilization ratios, governing `standard_basis`, solver `warnings`, and the pre-filled **EngKit.io** `interactive_url`.
