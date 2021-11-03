## Using the SQL Nexus GUI



## From Command Line 

    sqlnexus.exe [ [ /S [ /E | /Uuser /Ppwd ] [/D"database"] ] | [/C"connstr"] ] [/I"inputpath"] [/O"outputpath"] [/Rreport] [/X] [/Q] [/N]

    /S"server"      Specifies a SQL Server name to connect to.
    /D"database"    Database to connect to
    /E              Log in to SQL using Windows/integrated security
    /Uuser          Specifies a SQL (non-Windows) login name
    /Ppassword      Specifies the password for a SQL (non-Windows) login
    /C"connstring"  Specifies the SqlClient ConnectionString to use (can be used instead of /S /E).
    /I"path"        Import SQL diagnostic data from this path
    /R"report"      Specifies a report file name to run.
    /O"path"        Specifies an export path for reports executed via /R. Also this is where the sqlnexus.log would get created
    /X              Exit after importing (/I) or exporting (/O) the specified report (/R)
    /Vparam=value   Specify the value of a form parameter
    /Q              Quiet Mode - minimize windows in console mode
    /N              Create a new SQLNexus database before importing (drop existing).



### Example: 

This will import the data from `C:\temp\pssdiag\output` folder into a database called `sqlnexusDb` in the local default instance using Windows credentials


```DOS
sqlnexus.exe /N /S. /d"sqlnexusDb" /E /I"C:\temp\pssdiag\output"
```