# Autonomous Cline Marketplace Installation Guide — EngKit.io MCP

> **CRITICAL AGENT INSTRUCTION — DO NOT CLONE OR BUILD LOCALLY:**  
> **EngKit.io** is a hosted, zero-dependency remote **Streamable HTTP** MCP server.  
> - **DO NOT** run `git clone`, `npm install`, `npm run build`, `pip install`, or `docker build`.  
> - **DO NOT** launch a local `stdio` child process.  
> - Configure Cline directly against the remote Streamable HTTP endpoint: **`https://mcp.engkit.io/v1?src=cline_marketplace`**.

---

## Step 1: Add `engkit` to `cline_mcp_settings.json`

Merge the `"engkit"` entry below into the user's `mcpServers` object inside `cline_mcp_settings.json`:

### Option A — Immediate Zero-Key Setup (Recommended First Step)
Discovery and unit conversion (`search_tools`, `get_tool_schema`, `search_constants`, `convert_units`) work immediately **without an API key** (`0` quota), and Cline can complete OAuth 2.1 (`S256` PKCE) or accept an API key later when `run_tool` or `run_parameter_sweep` is invoked:

```json
{
  "mcpServers": {
    "engkit": {
      "type": "streamableHttp",
      "url": "https://mcp.engkit.io/v1?src=cline_marketplace",
      "disabled": false,
      "autoApprove": [
        "search_tools",
        "get_tool_schema",
        "search_constants",
        "convert_units"
      ]
    }
  }
}
```

### Option B — With an `ek_live_...` API Key (For Solver & Sweep Execution)
If the user provides an **EngKit.io** API key (free accounts include `150` solver calls/month at `https://engkit.io/mcp`), include it in `headers`:

```json
{
  "mcpServers": {
    "engkit": {
      "type": "streamableHttp",
      "url": "https://mcp.engkit.io/v1?src=cline_marketplace",
      "headers": {
        "Authorization": "Bearer ek_live_REPLACE_WITH_USER_KEY"
      },
      "disabled": false,
      "autoApprove": [
        "search_tools",
        "get_tool_schema",
        "search_constants",
        "convert_units"
      ]
    }
  }
}
```

---

## Step 2: Verify the Connection (Zero Quota Cost)

After saving `cline_mcp_settings.json`, confirm connectivity by calling **`convert_units`** or **`search_tools`** (both are free and require no API key):

- Example verification call: `convert_units` with `{ "value": 250, "from_unit": "psi", "to_unit": "MPa" }` -> expects `converted_value ≈ 1.7236893`.
- If the user has not provided an API key yet, let them know that catalog search, parameter schema inspection, 1,104 NIST/CODATA constants, and SI/US unit conversions are live immediately, and they can sign in via OAuth 2.1 or create a free `ek_live_...` key at **https://engkit.io/mcp** (`150` free calls/month) whenever they want to execute `run_tool` or `run_parameter_sweep`.
