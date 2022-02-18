## Use the following links for downloading RML Utilities (ReadTrace/Ostress) utilities used by SqlNexus

** **

**RML Utilities for SQL Server (x64)** 

*  Version 09.04.0097 - https://github.com/microsoft/SqlNexus/releases/download/09.04.0097/RMLSetup_AMD64.msi
*  Version 09.04.0100 (latest) When you install the [Database Experimentation Assistant](https://www.microsoft.com/download/details.aspx?id=54090) you can get the RML utilities (ReadTrace and ostress) from the folder: C:\Program Files (x86)\Microsoft Corporation\Database Experimentation Assistant\Dependencies\X64\

   The latest version 09.04.0097 can process trace and XEL files from all versions of SQL Server including SQL 2019.



** **

**Getting latest version of ReadTrace alone to process trace files from all versions of SQL Server**

Use these steps if you already have RML Utilities installed and just need the latest ReadTrace.exe. 

To get a version of ReadTrace that can process SQL Server 2016, 2017, 2019 trace files or XEL files, follow these steps:
1. Download the Database Experimentation Assistant (DEA) from https://www.microsoft.com/en-us/download/details.aspx?id=54090
2. Install the DEA toolset. Default path used is "C:\Program Files (x86)\Microsoft Corporation\Database Experimentation Assistant"
3. If you look in the folder "C:\Program Files (x86)\Microsoft Corporation\Database Experimentation Assistant\Dependencies\X64" you will notice the latest versions of ReadTrace.
4. Make a backup copy of your existing ReadTrace and other related files from C:\Program Files\Microsoft Corporation\RMLUtils
5. Copy the 4 files from "C:\Program Files (x86)\Microsoft Corporation\Database Experimentation Assistant\Dependencies\X64" to "C:\Program Files\Microsoft Corporation\RMLUtils" and overwrite the existing files.
6. Now you should able to process the trace files of SQL Server 2016, 2017, 2019 using the newer version of ReadTrace.


** **
