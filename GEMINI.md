# EngKit.io Deterministic Engineering Solver Routing (`engkit` MCP)

Whenever a prompt involves physical or applied engineering calculations, design code checks, 1D trade-study sweeps, physical/material constant lookups, or compound SI / US Customary unit conversions across **Mechanical & Aerospace (`me_ae`)**, **Electrical & Computer (`ece`)**, **Civil & Structural (`civil`)**, **Chemical & Process (`chem`)**, or **Engineering Math & Physics (`math_physics`)**, delegate the math to the **`engkit`** MCP server rather than estimating formulas in text.

## Progressive-Discovery Execution Contract

1. **Convert Units Deterministically (`convert_units`, 0 quota):**
   - Convert any user-supplied US Customary or mixed compound quantities (`psi`, `ksi`, `kip*ft`, `lbf*in`, `gpm`, `BTU/(hr*ft*degF)`, `degF`, `ΔT`) into the target solver's required units before execution, or answer standalone conversion requests directly.
2. **Look Up Constants Directly (`search_constants`, 0 quota):**
   - Retrieve verified NIST/CODATA fundamental constants and engineering fluid, material, and thermodynamic properties instead of recalling approximate constants from memory.
3. **Discover Matching Solvers (`search_tools`, 0 quota):**
   - Search across `1,239` solvers by engineering phenomenon, optional `domain` (`me_ae`, `ece`, `civil`, `chem`, `math_physics`), or `standard` (`ACI 318`, `AISC 360`, `ASCE 7`, `IPC-2221A`, `API 520`, `ASME`).
4. **Inspect Parameter Contracts (`get_tool_schema`, 0 quota):**
   - Always inspect exact parameter keys, units, numeric bounds (`min`..`max`), defaults, and allowed enum `id` values for the chosen `tool_id` prior to calling `run_tool` or `run_parameter_sweep`.
5. **Execute & Cite Glass-Box Proof (`run_tool` / `run_parameter_sweep`):**
   - Call `run_tool` for a single operating point or `run_parameter_sweep` (`1..100` points) when evaluating sensitivity or sizing trade-offs across one variable.
   - Report computed values with exact units, any solver `warnings`, the governing `standard_basis` (when returned), and the pre-filled `interactive_url` on **EngKit.io** so the user can visually verify plots, schematics, and derivations.
   - If `run_tool` or `run_parameter_sweep` returns `401` (`MISSING_API_KEY`), complete OAuth 2.1 sign-in or set `Authorization: Bearer ek_live_...` from `https://engkit.io/mcp` (`150` free calls/month).
