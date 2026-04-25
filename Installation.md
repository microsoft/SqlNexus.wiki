## Requirements
### For **SQL Nexus version 7.24.02.18** and later, the following must be installed for SQL Nexus to function properly:  
* [RML Utilities](https://github.com/Microsoft/SqlNexus/wiki/RML-Utility)
* [.NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework) (version 4.8 is required)
* An instance of SQL Server 2016 or above to import data. It does not need to be on the same machine where you run SQL Nexus


### For SQL Nexus version 7.23.06.06 or earlier to function properly, the following must be installed:
* [CLR Types](https://download.microsoft.com/download/B/1/7/B1783FE9-717B-4F78-A39A-A2E27E3D679D/ENU/x64/SQLSysClrTypes.msi)
* [Report Viewer](https://download.microsoft.com/download/B/1/7/B1783FE9-717B-4F78-A39A-A2E27E3D679D/ENU/x86/ReportViewer.msi)
* [RML Utilities](https://github.com/Microsoft/SqlNexus/wiki/RML-Utility)
* [.NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework) (version 4.8 is required)
* An instance of SQL Server 2016 or above to import data. It does not need to be on the same machine where you run SQL Nexus

## Automated installation of Prerequisites (Requirements)
You can use the following **[PowerShell script](https://github.com/microsoft/SqlNexus/blob/master/Setup-Related/SetupSQLNexusPrereq.ps1)** to install all the prerequisites for you automatically:

1. Copy the file (or its contents to a new file named with **.ps1** extension) on the system
2. Run using the following command 

   `powershell -File SetupSQLNexusPrereq.ps1`

## Installation Steps ##
1. Download the latest binary files from [Releases](https://github.com/microsoft/SqlNexus/releases/)
2. Unzip the file to a local directory
3. Run **sqlnexus.exe** to start SQL Nexus

**Note:** We don't recommend this tool to point to your production SQL Server.