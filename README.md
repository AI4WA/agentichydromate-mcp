# AgenticHydroMate MCP server

<img src="assets/icon-180.png" width="72" align="right" alt="AgenticHydroMate">

Hydrology for agents. [AgenticHydroMate](https://hydro.ai4wa.com) is a hydrology research platform by
[AI4WA](https://ai4wa.com); its remote MCP server gives an agent the platform's data and models as tools.

```
https://hydro.ai4wa.com/api/mcp
```

Streamable HTTP. Sign-in is OAuth with dynamic client registration: the first time, the client opens a page of the
site where you sign in with your email. There is no client id to copy. Clients without OAuth can send an API token
from your account page as `Authorization: Bearer ahm_…`.

## What the tools do

92 tools; 85 only read. The full list, with each tool's arguments, is on
[hydro.ai4wa.com/developers](https://hydro.ai4wa.com/developers).

- **Basins worldwide**: search thousands of gauged basins in nine datasets (CAMELS-US, LamaH-CE, Caravan: GB, US/Canada,
  Brazil, Chile, Australia, …), their attributes, timeseries summaries and flow duration curves.
- **Model results**: per-basin metrics (NSE, KGE, …) of published streamflow model runs, comparisons between models,
  failure patterns, and verifiable diagnostic reports.
- **Ungauged rivers**: the Field estimate of daily streamflow at any river point in China, the US and Australia, and
  site hydrology reports for Australian points.
- **Australian water now**: live state gauges, reservoir inflow outlooks, and a data map of bores, water quality sites,
  flux towers, waterbodies, recharge and evapotranspiration, with tools that run at a place or over an area.
- **Experiments**: check and register HydroCast experiment configs and queue compute tasks for your own workers (the
  platform never runs them).

Tools that write (upload results, push configs, queue tasks, save or delete your own reports and runs) are marked
`readOnlyHint: false`; the two delete tools are marked `destructiveHint: true`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http agentichydromate https://hydro.ai4wa.com/api/mcp
```

or as a plugin from this repository:

```
/plugin marketplace add AI4WA/agentichydromate-mcp
/plugin install agentichydromate@ai4wa
```

**claude.ai and Claude Desktop**: Settings → Connectors → Add custom connector, with the address above.

**ChatGPT** (developer mode), **Cursor**, **VS Code**, **Windsurf** and other clients: add an MCP server of type
HTTP / streamable HTTP at the address above. For example, in Cursor's `mcp.json`:

```json
{ "mcpServers": { "agentichydromate": { "url": "https://hydro.ai4wa.com/api/mcp" } } }
```

## Try

- "Find gauged basins in Western Australia with an aridity index above 2 and show them on a map."
- "Estimate daily streamflow for the river at -31.95, 116.05 for the last year."
- "Which reservoirs in Queensland may need attention this week?"
- "Compare the NSE of the two most recent model runs on CAMELS-US and show where they differ most."

## 中文

AgenticHydroMate（[hydro.ai4wa.com](https://hydro.ai4wa.com)）是 AI4WA 的水文研究平台。它的远程 MCP 服务地址是
`https://hydro.ai4wa.com/api/mcp`（Streamable HTTP，OAuth 登录，支持动态注册客户端）。92 个工具，其中 85 个只读，覆盖：
全球九个数据集的流域、属性与序列；流量模型结果与比较；中国、美国、澳大利亚任意河流点的无资料流量估算（Field estimate）；
澳大利亚实时水文站、水库来水展望，以及地下水井、水质站、通量塔等数据图层。在 Claude Code 中：
`claude mcp add --transport http agentichydromate https://hydro.ai4wa.com/api/mcp`。

## Data, privacy and terms

The data come from public sources, each under its own licence; the platform serves research-licence data, and each
dataset's page names its licence. [Privacy](https://hydro.ai4wa.com/privacy) · [Terms](https://hydro.ai4wa.com/terms) ·
Support: [hydro.ai4wa.com/contact](https://hydro.ai4wa.com/contact).

The files in this repository (listing, plugin and registry metadata) are MIT licensed. The service itself is
operated under its terms above.
