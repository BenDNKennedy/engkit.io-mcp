---
name: electronics-power-signal
description: Delegate PCB trace sizing (IPC-2221A), analog/op-amp circuits, power electronics, three-phase power, RF/optical link budgets, DSP/control loops, and embedded timing calculations to EngKit.io MCP solvers.
---

# Electronics, Power & Signal Integrity (`engkit` MCP)

Use the `engkit` MCP server for hardware, PCB, analog/mixed-signal, power conversion, RF/communications, control-system, and embedded architecture calculations instead of performing mental circuit or decibel math.

## Rules
1. **Discover & Verify Contract (`search_tools` -> `get_tool_schema`)**:
   - Call `search_tools` with `domain: "ece"` (and `standard: "IPC-2221"` when sizing PCB traces/clearances).
   - Call `get_tool_schema` to confirm exact engineering units (`Ω` vs `kΩ`, `F` vs `uF`/`nF`/`pF`, `mm` vs `mil`, `Hz` vs `rad/s`) and topology enum options (`external`/`internal`, `inverting`/`non_inverting`, etc.).
2. **Single-Point & Trade-Study Sweeps (`run_tool` / `run_parameter_sweep`)**:
   - Use `run_tool` for operating-point verification (gain, rail headroom, cutoff frequency, ripple, phase margin, link margin, or voltage drop).
   - Use `run_parameter_sweep` to sweep load current, copper weight, switching frequency, or component values across a single array call rather than looping `run_tool`.
3. **Constants & Unit Conversions (`search_constants` / `convert_units`)**:
   - Use `search_constants` for physical/semiconductor constants (`k_B`, `q`, `ε_0`, `μ_0`, copper resistivity, silicon bandgap) and `convert_units` for dimensional conversions (`mil <-> mm`, `AWG`/area, power/thermal units).
   - Always cite the returned `standard_basis` and include the pre-filled **EngKit.io** `interactive_url`.
