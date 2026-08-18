Starting with this release, SQL Nexus ships with a **Model Context Protocol (MCP) server**
(`SqlNexus.McpServer.exe`) and a **SQL Nexus Diagnostic Agent** for GitHub Copilot. Together they
let you ask questions about an imported SQL Nexus database in plain English and get data-driven
answers, instead of manually clicking through reports or writing T-SQL.

Example questions:

- *"Is there high CPU on this system, and which queries are causing it?"*
- *"Is I/O slow, and is SQL Server the contributing factor?"*
- *"Who are the head blockers during the collection window?"*
- *"Compare the slow run and the fast run and tell me what changed."*

> **⚠️ AI-generated content notice**
> The analysis produced by the agent is AI-assisted and **may be incomplete or inaccurate**.
> Treat every finding as a starting point, validate it against the underlying SQL Nexus tables,
> and review any generated report before sharing it. See the
> [Transparency Note](https://github.com/microsoft/SqlNexus/blob/master/TRANSPARENCY_NOTE.md).

## How it works

```
GitHub Copilot (VS Code or Copilot CLI)
        │  JSON-RPC over stdio
        ▼
SQL Nexus MCP Server (.NET Framework 4.8)
        │  Microsoft.Data.SqlClient (read-only)
        ▼
Your imported SQL Nexus database
```

The MCP server connects **only** to the SQL Nexus database you already imported into a
non-production instance. It never touches a production or live SQL Server.

## Safety and privacy

- **Read-only.** Only `SELECT`, `WITH` (CTE), `DECLARE` and `IF` are permitted. All DDL/DML
  (`DROP`, `DELETE`, `UPDATE`, `INSERT`, …) is blocked.
- **Offline data only.** The server reads a database of already-collected diagnostic data.
- **PII scrubbing.** Tool output is passed through a scrubber that redacts GUIDs, IP addresses,
  computer/UNC paths, Windows user paths, NT domain tokens, e-mail addresses, phone numbers and
  SQL login fields before it is returned to the AI model.
- **Query timeout** of 120 seconds protects the analysis instance.
- Its activity is logged to `%TEMP%\sqlnexus_mcpserver.log` (see [[App log]]).

## Prerequisites

- .NET Framework 4.8 (already required by SQL Nexus)
- A SQL Nexus database with imported SQL LogScout data
- **VS Code** with the GitHub Copilot extension, **or** the **GitHub Copilot CLI**

---

# End-to-end walkthrough

## Step 1 — Import your data

Import a SQL LogScout collection into a SQL Nexus database (UI or command line — see
[[How to use SQL Nexus]]). Note the SQL Server instance name and the database name.

## Step 2 — Configure the MCP server

`SqlNexus.McpServer.exe` ships pre-built with SQL Nexus — no build step is required. Note the full
path to the executable in your SQL Nexus installation folder and use it in the configuration below.

### Option A — VS Code

Press `Ctrl+Shift+P` → **MCP: Open User Configuration**, then add:

```json
{
  "mcpServers": {
    "sqlnexus_MCP": {
      "command": "C:\\path\\to\\SqlNexus\\SqlNexus.McpServer.exe",
      "args": ["--server", "localhost", "--database", "SqlNexus", "--trusted-connection", "true"]
    }
  }
}
```

### Option B — GitHub Copilot CLI

1. Start Copilot CLI interactively: `copilot`
2. Type `/mcp` and press Enter — the bottom of the output shows the config file path, e.g.
   `Config: C:\path\to\.copilot\mcp-config.json`
3. Open that file and add the same entry, but **include `"type": "stdio"`** (required by the CLI,
   not by VS Code):

```json
{
  "mcpServers": {
    "sqlnexus_MCP": {
      "type": "stdio",
      "command": "C:\\path\\to\\SqlNexus\\SqlNexus.McpServer.exe",
      "args": ["--server", "localhost", "--database", "SqlNexus", "--trusted-connection", "true"]
    }
  }
}
```

### Command-line arguments

| Argument | Description | Default |
|---|---|---|
| `--server` | SQL Server instance hosting the SQL Nexus database | `localhost` |
| `--database` | SQL Nexus database name | `SqlNexus` |
| `--database2` | Second SQL Nexus database used by `compare_nexus_databases` (aliases: `--database-for-comparison`, `--database_for_comparison`) | *(none)* |
| `--trusted-connection` | `true` = Windows Authentication, `false` = SQL Authentication | `true` |

**SQL Authentication** — keep the password out of `args` and put credentials in `env`:

```json
"args": ["--server", "localhost", "--database", "SqlNexus", "--trusted-connection", "false"],
"env": {
  "SqlNexus__UserId": "sa",
  "SqlNexus__Password": "YourPassword"
}
```

**Remote instance:**

```json
"args": ["--server", "SERVERNAME\\INSTANCE", "--database", "SqlNexus_Production", "--trusted-connection", "true"]
```

**Comparing two collections** (e.g. a slow run vs a fast run imported into two databases):

```json
"args": ["--server", "localhost", "--database", "sqlnexus_slow", "--database2", "sqlnexus_fast", "--trusted-connection", "true"]
```

## Step 3 — Start the MCP server

In **VS Code**, open the `mcp.json` file and click the **Start** action shown above the
`sqlnexus_MCP` entry (you can also run `MCP: List Servers` from the Command Palette and start it
from there). The status should change to *Running*.

In **Copilot CLI**, run `/mcp` and confirm `sqlnexus_MCP` is listed as connected. If you changed
the configuration while the CLI was open, restart the CLI so it picks up the new entry.

## Step 4 — Open GitHub Copilot Chat

Press `Ctrl+Shift+I` in VS Code to open Copilot Chat (or just type your question in Copilot CLI).

## Step 5 — Switch to the SQL Nexus Diagnostic Agent

In the Copilot Chat agent/mode picker, select **SQL Nexus Diagnostic Agent (sql-diagnostic-agent)** defined in `.github/agents/sql-nexus-diagnostic.agent.md`.

The agent:

- Enables every SQL Nexus MCP tool automatically
- Follows a senior-DBA investigation flow: orient on the collection time range → form a hypothesis
  → call tools → drill down → synthesize a root cause
- Cross-checks its findings against the scenario **skill files** in `AI/Skills/`
  (CPU, memory, I/O, blocking, HADR, setup, index optimization, application analysis,
  query deep-dive, comparative analysis, …)
- Always closes with a **"Validate this analysis"** section telling you which SQL Nexus tables
  the conclusion came from so you can verify it yourself

> If you do not switch to the agent, the default Copilot agent can still call the MCP tools,
> but you lose the guided diagnostic workflow and the skill-file cross-checks.

## Step 6 — Ask a question

Example prompt:

```
Analyze the SQL Nexus database and tell me what the dominant bottleneck was during
the collection window. If it is CPU, show me the top queries responsible and whether
any of them look like parameter-sensitive plan problems.
```

Other prompts that work well:

```
Is I/O slow on this system? Break it down by database file and tell me whether
SQL Server itself or the storage subsystem is the contributing factor.
```

```
Show me the blocking chains, identify the head blockers, and tell me what those
sessions were doing.
```

```
Compare sqlnexus_slow and sqlnexus_fast: what changed in server properties,
database options, database scoped configurations, and query performance?
```

```
Give me a full performance summary and a prioritized list of recommended actions.
```

## Step 7 — Validate the findings

Follow the agent's "Validate this analysis" section. Use `list_nexus_tables` to discover related
tables and `query_nexus_database` to inspect the raw data, for example:

```
Run: SELECT TOP 100 * FROM tbl_OS_WAIT_STATS ORDER BY runtime
```

You can also cross-check the same data using the built-in reports (see [[Reports]]) and the
queries on the [[Reports via SQL Queries]] page.

---

# Comparing two collections (slow run vs fast run)

A very common troubleshooting task is *"it was fast yesterday and slow today — what changed?"*.
The `compare_nexus_databases` tool answers this by diffing **two** SQL Nexus databases side by side.

## 1. Import each collection into its own database

```
:: The "good" / fast baseline collection
sqlnexus.exe /S"." /E /D"sqlnexus_fast" /I"C:\collections\fast_run" /N /X /Q

:: The "bad" / slow collection
sqlnexus.exe /S"." /E /D"sqlnexus_slow" /I"C:\collections\slow_run" /N /X /Q
```

## 2. Configure the MCP server with both databases

Supply the second database with `--database2` (aliases: `--database-for-comparison`,
`--database_for_comparison`). Both databases must live on the same SQL Server instance.

### VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "sqlnexus_MCP": {
      "command": "C:\\path\\to\\SqlNexus\\SqlNexus.McpServer.exe",
      "args": [
        "--server", "localhost",
        "--database", "sqlnexus_slow",
        "--database2", "sqlnexus_fast",
        "--trusted-connection", "true"
      ]
    }
  }
}
```

### GitHub Copilot CLI (`mcp-config.json`)

```json
{
  "mcpServers": {
    "sqlnexus_MCP": {
      "type": "stdio",
      "command": "C:\\path\\to\\SqlNexus\\SqlNexus.McpServer.exe",
      "args": [
        "--server", "localhost",
        "--database", "sqlnexus_slow",
        "--database2", "sqlnexus_fast",
        "--trusted-connection", "true"
      ]
    }
  }
}
```

> `--database` is the **primary** database (typically the slow/problem run) and `--database2` is
> the **comparison** database (typically the healthy baseline). All other tools continue to run
> against the primary database only.

## 3. Start the server and switch to the SQL Nexus Diagnostic Agent

Same as Steps 3–5 above.

## 4. Ask for the comparison

Example prompt:

```
Compare the two SQL Nexus databases I configured (sqlnexus_slow and sqlnexus_fast).
Tell me every difference in server properties, sp_configure settings, database options,
and database scoped configurations, then compare query performance between the two runs.
For each difference, tell me whether it could plausibly explain the slowdown and rank
them by likelihood. Cite the specific values you compared.
```

Other comparison prompts:

```
Which queries regressed the most between the fast run and the slow run?
Show duration, CPU and reads per execution for both runs, side by side.
```

```
Did anything change in the SQL Server configuration between these two collections?
Ignore differences that are expected to vary (uptime, process IDs, timestamps).
```

```
The slow run has higher CPU. Compare CPU consumption and compilation rates between
the two databases and tell me whether the extra CPU comes from more executions,
more expensive plans, or more compilations.
```

## What the comparison covers

| Section | Source tables |
|---|---|
| Server properties | `tbl_ServerProperties` |
| `sp_configure` settings | `tbl_Sys_Configurations` |
| Database options | `tbl_database_options` |
| Database scoped configurations | `tbl_database_scoped_configurations` |
| Query performance (only when trace/XEL data exists in **both** databases) | `ReadTrace.tblBatches`, `ReadTrace.tblUniqueBatches` |

If `--database2` was not supplied, the tool returns a clear error asking you to configure it.
If either database name does not exist on the server, the tool reports which one is missing.

> Any request to compare, diff or contrast two databases, servers, captures or runs is answered
> by `compare_nexus_databases` — the agent will not hand-write cross-database SQL for it.

You can achieve a similar comparison manually with the cross-database query on the
[[Reports via SQL Queries]] page.

---

# Available MCP tools

The MCP server exposes 38 read-only diagnostic tools. Highlights:

| Area | Tools |
|---|---|
| **Orientation** | `get_collection_time_range`, `get_performance_summary`, `list_nexus_tables` |
| **CPU** | `analyze_cpu_usage`, `get_top_cpu_queries`, `get_sql_cpu_usage_over_time`, `get_cpu_by_database`, `get_compilation_stats` |
| **I/O** | `analyze_io_performance`, `analyze_io_waits`, `get_sql_file_io_stats`, `get_top_queries_by_reads`, `get_top_queries_by_writes` |
| **Waits** | `analyze_wait_stats`, `get_wait_type_distribution`, `get_wait_resource_hotspots`, `get_wait_heavy_queries`, `get_aggregate_waits_and_queries`, `get_waits_for_query` |
| **Blocking / locking** | `analyze_blocking`, `get_blocked_sessions`, `get_blocking_chain_tree`, `get_lock_summary_by_object` |
| **Queries** | `get_top_queries_by_duration`, `get_query_execution_details`, `get_statements_in_batch`, `get_queries_by_application`, `get_performance_by_application` |
| **Memory / plans / indexes** | `get_memory_clerk_distribution`, `get_plan_cache_analysis`, `get_missing_indexes`, `get_table_statistics_health` |
| **Other** | `analyze_spinlocks`, `analyze_tracing_overhead`, `analyze_hadr_health`, `analyze_setup_health`, `compare_nexus_databases`, `query_nexus_database` |

# Troubleshooting

| Symptom | What to check |
|---|---|
| `sqlnexus_MCP` shows ✗ in Copilot CLI `/mcp` | Confirm `"type": "stdio"` is present in the CLI config; verify the `command` path points at `SqlNexus.McpServer.exe`; restart Copilot CLI |
| **MCP: Open User Configuration** not found | Update VS Code and make sure the GitHub Copilot extension is installed and active |
| Copilot never calls the tools | Confirm the server is started (`MCP: List Servers`), that `mcp.json` points at the correct `SqlNexus.McpServer.exe` path, and that you selected the SQL Nexus Diagnostic Agent |
| Cannot connect to the database | Verify the instance is reachable, the database name matches, and the auth mode (`--trusted-connection`) is correct — test in SSMS first |
| Empty results / missing tables | Import the data first. `ReadTrace.*` tables only exist once trace/XEL data has been imported; Perfmon tools require `.blg` data |
| Configuration change not picked up | Stop and start the server again from `MCP: List Servers` (or restart Copilot CLI) |
| Need more detail | Check `%TEMP%\sqlnexus_mcpserver.log` |
