## Steps 1-2-3

1. **Install**  SQL Nexus and RML Utilities
2. **Collect**  perf data from your SQL Server 2005/2008/2008R2/2012/2014 instance using  [pssdiag](https://github.com/microsoft/diagmanager).
3. **Import**  and analyze the data using SQL Nexus

## Installation

1. Use this  [SQL Nexus Introductory Video](https://www.youtube.com/watch?v=qaQurLqrBJU) to install

## Collecting data

In order to use SQL Nexus, first you will need data collected. You need to use   [pssdiag/sqldiag manager](https://github.com/microsoft/diagmanager) on codeplex to collect data for SQL Nexus to consume

## Analyzing data

1. Launch sqlnexus.exe and log on to the non-production SQL Server instance where you installed SQL Nexus.
2. Click on &quot;Import&quot; in the left pane of the main SQL Nexus window.
3. Provide the file directory where you stored the data collected by  [SQLDiag](https://github.com/microsoft/diagmanager). Note: you should provide a directory path, not a file name.
4. Once the import is finished, you can click on various reports from the left pane of SQL Nexus tool. Start with the &quot;Bottleneck Analysis&quot; report to determine where most query execution time was spent

## Tutorials

Look at the training section of  [pssdiag](https://github.com/microsoft/diagmanager/wiki).