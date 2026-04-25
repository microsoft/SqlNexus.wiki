## Steps 1-2-3

1. **Install** SQL Nexus and RML Utilities
2. **Collect** perf data from your SQL Server instance using [SQL LogScout](https://github.com/microsoft/sql_logscout).
3. **Import** and analyze the data using SQL Nexus

## Installation

1. Use this [SQL Nexus Introductory Video](https://www.youtube.com/watch?v=qaQurLqrBJU) to install

## Collecting data

In order to use SQL Nexus, you will first need to collect diagnostic data. You can use either of the following tools:

- [SQL LogScout](https://github.com/microsoft/sql_logscout) *(recommended)* – a modern, lightweight data collection tool for SQL Server on Windows and Linux

SQL Nexus supports importing data from **SQL Server 2012 and later**, including SQL Server on Linux.

## Importing data and Analyzing

[[/Images/SQLNexusImport.png]]

1. Launch **sqlnexus.exe** and log on to a non-production SQL Server instance where you have SQL Nexus installed.
1. Click on **Import** in the left pane of the main SQL Nexus window.
1. Provide the folder path where you stored the collected data. **Note:** provide a directory path, not a file name.
1. SQL Nexus will automatically detect and list the files to import, including:
   - **Rowset output files** (`.out` text files from SQLDiag/SQL LogScout)
   - **SQL Trace files** (`.trc`) processed via RML Utilities/ReadTrace
   - **Extended Events files** (`.xel`) — including SQLDiag, Always On health, and System Health sessions
   - **Performance Monitor logs** (`.blg`) via Perfmon Importer
   - **Linux performance data** (IO stats, CPU, memory, networking, process stats)
1. Press the **Import** button.
1. Once the import is finished, click on the reports in the left pane. Start with the **Bottleneck Analysis** report to determine where most query execution time was spent.

## Using SQL Nexus from Command Prompt to Analyze data

You can use SQLNexus as a command line utility. You can get the following help menu via `sqlnexus.exe /?` or `sqlnexus --help`

    sqlnexus.exe [ [ /S [ /E | /Uuser /Ppwd ] [/D"database"] ] | [/C"connstr"] ] [/Iinputpath] [/Ooutputpath] [/Rreport] [/X] [/Q] [/N]

    /S"server"      Specifies a SQL Server name to connect to.
    /D"database"    Database to connect to
    /E              Log in to SQL using Windows/integrated security
    /Uuser          Specifies a SQL (non-Windows) login name
    /Ppassword      Specifies the password for a SQL (non-Windows) login
    /C"connstring"  Specifies the SqlClient ConnectionString to use (can be used instead of /S /E).
    /I"path"        Import SQL diagnostic data from this path
    /R"report"      Specifies a report file name to run.
    /O"path"        Specifies an export path for reports executed via /R. Also this is where the sqlnexus.000.log would get created
    /X              Exit after importing (/I) or exporting (/O) the specified report (/R)
    /Vparam=value   Specify the value of a form parameter
    /Q              Quiet Mode - minimize windows in console mode
    /N              Create a new SQLNexus database before importing (drop existing).

## Examples

**A.** Import data using the local instance and Windows authentication. The default log location is `%temp%`.

    sqlnexus.exe /S"." /E /D"sqlnexus" /I"C:\data_collection\output"

**B.** Import data using a named SQL Server instance, drop the existing `sqlnexus` database, write the log to a custom folder, and run quietly without interaction.

    sqlnexus.exe /S"sqlmachine\sql2017" /E /D"sqlnexus" /I"C:\data_collection\output" /N /O"c:\temp\" /Q

## Tutorials

Look at [SQL LogScout](https://github.com/microsoft/sql_logscout).