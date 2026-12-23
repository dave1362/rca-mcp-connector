# RCA-MCP Connector

<!-- mcp-name: io.github.dave1362/rca-mcp-connector -->

![Python](https://img.shields.io/badge/python-3.12+-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![PulseMCP](https://img.shields.io/badge/PulseMCP-listed-orange)

An MCP server for causal root-cause analysis. It gives Claude, Cursor, Ollama,
OpenAI Agents, LangChain and any other MCP client **76 tools** for building causal
graphs, running RCA models, generating reports, and investigating manufacturing,
construction-safety and schedule-delay problems.

This package is a thin connector: every tool forwards its call to the hosted RCA-MCP
API, which does the analysis, checks your plan and stores your data. You need an
API key to use it.

---

## What it does

- **Causal graphs:** build, edit, score, version, merge and auto-discover cause-and-effect graphs.
- **10 RCA model families:** Bayesian network, DoWhy causal inference, Granger causality,
  fault tree, fishbone (Ishikawa), FMEA, Bayesian structural time series, change-point
  detection, random-forest importance and counterfactual analysis.
- **PyRCA algorithms:** epsilon-diagnosis, random walk and hypothesis-testing diagnosis,
  adapted from Salesforce PyRCA.
- **Multi-model consensus:** run several models on one problem and compare or combine the results.
- **Reports:** PDF, HTML, Excel or Markdown.
- **Manufacturing quality:** Pareto, SPC control charts, process capability (Cp/Cpk),
  the 8D case workflow, and OEE with six-big-losses RCA.
- **AEC investigations:** structural failure, defect origin and workplace safety incidents.
- **Schedule delay analysis:** Primavera P6 (XER), MS Project (XML) or CSV schedule
  import, as-planned vs as-built, SCL Protocol Time Impact Analysis and Windows Analysis.
- **Equipment manuals and decision trees:** ingest manuals (including PDFs), search them,
  and walk guided diagnostic decision trees.

---

## Quick start

`rca-mcp-connector` is published on PyPI, so there is nothing to clone. Run it with
`uvx`:

```bash
uvx rca-mcp-connector
```

Or install it yourself:

```bash
pip install rca-mcp-connector
rca-mcp-connector
```

Requires Python 3.12 or newer.

Get a free API key at [rcamcp.datalizedglb.cloud](https://rcamcp.datalizedglb.cloud)
(no credit card needed), then set `RCA_MCP_API_KEY` in your MCP client's config as
shown below.

---

## Configuration

| Variable | Required | Default | What it does |
|---|---|---|---|
| `RCA_MCP_API_KEY` | Yes | none | Your RCA-MCP API key. The server starts without it, but every tool call returns an error until it is set. |
| `RCA_MCP_API_URL` | No | `https://rcamcp-production.up.railway.app` | The RCA-MCP backend the connector forwards calls to. |

The connector always runs over stdio. You can also put these variables in a `.env`
file; see `.env.example`.

---

## Setup by client

### Claude Code

Add this to `.mcp.json` in your workspace root:

```json
{
  "mcpServers": {
    "rca-mcp": {
      "command": "uvx",
      "args": ["rca-mcp-connector"],
      "env": {
        "RCA_MCP_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Claude Desktop

Use the same block in `claude_desktop_config.json`. A ready-made copy is in
`providers/claude_desktop_config.json`.

### Cursor

Add the same block to your Cursor MCP settings.

### Ollama (via mcphost)

```bash
go install github.com/mark3labs/mcphost@latest
mcphost -m ollama:qwen3:14b --config providers/mcp-servers.json
```

For Groq, Gemini and OpenRouter setups, call the `rca_provider_list_configs` tool from any connected client.

### OpenAI Agents SDK

```python
from agents import Agent, MCPServerStdio
import asyncio

async def main():
    async with MCPServerStdio(
        params={
            "command": "uvx",
            "args": ["rca-mcp-connector"],
            "env": {"RCA_MCP_API_KEY": "your_api_key_here"},
        }
    ) as rca_server:
        agent = Agent(name="RCA Agent", model="gpt-4o", mcp_servers=[rca_server])
        result = await agent.run("Find the root cause of the API latency spike.")
        print(result.final_output)

asyncio.run(main())
```

### LangChain / LangGraph

```python
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_anthropic import ChatAnthropic
from langgraph.prebuilt import create_react_agent
import asyncio

async def main():
    async with MultiServerMCPClient({
        "rca-mcp": {
            "command": "uvx", "args": ["rca-mcp-connector"],
            "env": {"RCA_MCP_API_KEY": "your_api_key_here"},
            "transport": "stdio",
        }
    }) as client:
        tools = await client.get_tools()
        agent = create_react_agent(ChatAnthropic(model="claude-sonnet-4-6"), tools)
        result = await agent.ainvoke({"messages": [{"role": "user", "content": "Run an FMEA analysis"}]})
        print(result["messages"][-1].content)

asyncio.run(main())
```

Full examples are in `providers/` (`openai_agents_example.py`, `langchain_example.py`).
Inside any client, the `rca_provider_list_configs` tool returns setup for all 10
supported providers: Claude Desktop, Claude Code, Cursor, Ollama, Groq, OpenAI Agents,
Gemini, LangChain/LangGraph, OpenRouter and remote HTTP.

---

## Tools (76)

| Group | Count | Tools | Plan |
|---|---|---|---|
| Auth | 4 | `rca_auth_generate_token`, `rca_auth_list_keys`, `rca_auth_rotate_key`, `rca_auth_revoke_token` | All (multi-key on Pro+) |
| Admin | 4 | `rca_admin_health`, `rca_admin_read_audit_log`, `rca_admin_purge_namespace`, `rca_admin_show_plan_info` | All (audit log on Pro+) |
| Causal graphs | 14 | `rca_graph_create`, `_get`, `_score`, `_discover`, `_delete`, `_list_versions`, `_restore_version`, `_merge`, `_add_node`, `_remove_node`, `_add_edge`, `_remove_edge`, `_score_paths`, `_markov_blanket` | All |
| Models | 5 | `rca_model_create`, `_list`, `_update_status`, `_validate`, `_delete` | All |
| Analysis | 10 | `rca_analysis_run`, `_run_async`, `_poll_task`, `_get_result`, `_list_results`, `_query_results`, `_compare`, `_explain`, `_batch`, `_ensemble` | All (ensemble on Starter+) |
| PyRCA | 4 | `rca_pyrca_epsilon_diagnosis`, `_random_walk`, `_ht_diagnosis`, `_validate_setup` | Starter+ |
| Reports | 2 | `rca_report_generate`, `rca_report_compare` | All |
| Providers | 1 | `rca_provider_list_configs` | All |
| Equipment guides | 8 | `rca_guide_ingest`, `_ingest_pdf`, `_pdf_preview`, `_search`, `_get`, `_list`, `_delete`, `_generate_report` | Starter+ for PDFs |
| Decision trees | 5 | `rca_dtree_start`, `_answer`, `_list_sessions`, `_delete_session`, `_generate_from_fmea` | All |
| 8D and Pareto | 6 | `rca_8d_case_start`, `_root_cause_analyze`, `_corrective_action_track`, `_case_list`, `_case_delete`, `rca_8d_pareto_analyze` | Pro+ |
| SPC | 2 | `rca_spc_control_chart`, `rca_spc_capability` | Pro+ |
| OEE | 2 | `rca_oee_calculate`, `rca_oee_loss_rca` | Pro+ |
| AEC investigation | 3 | `rca_structural_investigate`, `rca_defect_classify`, `rca_safety_incident_investigate` | Pro+ |
| Schedule delay | 6 | `rca_delay_schedule_ingest`, `_as_planned_vs_as_built`, `_time_impact_analysis`, `_windows_analysis`, `_schedule_list`, `_schedule_delete` | Enterprise |

Plan limits are enforced by the RCA-MCP API. Use `rca_admin_show_plan_info` to see
what your key allows. Delete tools need `confirm: true` and only remove your own data.

---

## Usage examples

Ask your agent in plain English, for example:

- "Build a causal graph of our checkout latency metrics and find the most likely root cause."
- "Run an FMEA on the pump failure data and generate a PDF report."
- "Compare a Bayesian network and a fault tree on this incident and tell me where they agree."
- "Plot an X-bar/R control chart for these subgroup measurements and give me Cp and Cpk."
- "Open an 8D case for the cracked housing defect and track the corrective actions."
- "Run a Time Impact Analysis on this XER schedule for the March design-change event."

---

## Third-party licences

**PyRCA (Salesforce):** BSD-3-Clause
Copyright (c) 2022, salesforce.com, inc.
https://github.com/salesforce/PyRCA

The algorithms behind the `rca_pyrca_*` tools are independently written adaptations of
PyRCA's published methods (Zheng et al. 2023, arXiv:2306.11417), not copies of PyRCA
source code.

## Licence

MIT. See [LICENSE](LICENSE).

---

## Citing RCA-MCP

```bibtex
@software{rcamcp2026,
  title  = {RCA-MCP: An MCP Server for Causal Root Cause Analysis},
  author = {dave1362},
  year   = {2026},
  url    = {https://github.com/dave1362/rca-mcp-connector},
  note   = {v4.5.0}
}
```
