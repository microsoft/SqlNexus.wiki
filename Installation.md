## Requirements

### For **SQL Nexus version 7.26.08.31** and later, the following must be installed:
* [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)
* An instance of SQL Server 2016 or later to import data into. It does not need to be on the same machine where you run SQL Nexus
* [RML Utilities](https://github.com/Microsoft/SqlNexus/wiki/RML-Utility) — **optional**, see below

> ℹ️ **RML Utilities is no longer required for Extended Events (`.xel`) files.**
> Starting with this release, SQL Nexus ships with a built-in **Trace Event Importer (Managed)** that reads
> `.xel` files directly using the managed TraceEvent (XeLite) library. It is enabled by default and populates
> the same `ReadTrace.*` tables, so all ReadTrace-based reports keep working.
>
> You still need RML Utilities if you want to:
> * Import legacy SQL Trace `.trc` files, or
> * Explicitly use the **ReadTrace** importer (for example via `/MReadTrace`), or
> * Produce `.rml` replay files or per-SPID `.trc` output.

### For SQL Nexus version 7.24.02.18 through 7.25.04.25, the following must be installed:
* [RML Utilities](https://github.com/Microsoft/SqlNexus/wiki/RML-Utility)
* [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)
* An instance of SQL Server 2016 or later to import data into. It does not need to be on the same machine where you run SQL Nexus

### For SQL Nexus version 7.23.06.06 or earlier, the following must be installed:
* [CLR Types](https://download.microsoft.com/download/B/1/7/B1783FE9-717B-4F78-A39A-A2E27E3D679D/ENU/x64/SQLSysClrTypes.msi)
* [Report Viewer](https://download.microsoft.com/download/B/1/7/B1783FE9-717B-4F78-A39A-A2E27E3D679D/ENU/x86/ReportViewer.msi)
* [RML Utilities](https://github.com/Microsoft/SqlNexus/wiki/RML-Utility)
* [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)
* An instance of SQL Server 2016 or later to import data into. It does not need to be on the same machine where you run SQL Nexus

## Data Collection Tool (Recommended)

SQL Nexus analyzes diagnostic data collected from your SQL Server. You will also need one of the following data collection tools:

* **[SQL LogScout](https://github.com/microsoft/sql_logscout)** *(recommended)* — modern, lightweight collection tool for SQL Server on Windows and Linux
* **[PSSDIAG/DiagManager](https://github.com/microsoft/diagmanager)** — legacy SQLDiag-based collection tool

## Automated Installation of Prerequisites

You can use the following **[PowerShell script](https://github.com/microsoft/SqlNexus/blob/master/Setup-Related/SetupSQLNexusPrereq.ps1)** to install all prerequisites automatically:

1. Copy the file (or its contents to a new file with a **.ps1** extension) onto the target system
2. Run using the following command:

   `powershell -File SetupSQLNexusPrereq.ps1`

## Installation Steps

1. Download the latest binary files from [Releases](https://github.com/microsoft/SqlNexus/releases/)
2. Unzip the file to a local directory
3. Run **sqlnexus.exe** to start SQL Nexus

> ⚠️ **Important:** Do not point SQL Nexus at a production SQL Server instance. Use a dedicated non-production instance for importing and analyzing data.