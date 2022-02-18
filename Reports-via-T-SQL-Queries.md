# Purpose

This page provides queries that you can run directly against the SQL Nexus database to get useful information from your performance data. These queries mimic some of the GUI reports but mostly expand on them or provide more advanced analysis scenarios.

# Queries

Below are the most common troubleshooting queries you can use in analyzing the SQL Nexus data:

### Top 50 queries by duration (aggregate stats)
        select top 50 sum(b.Duration)/1000 Duration_ms, SUM(b.    CPU) CPU_ms, 
	        sum(b.Duration)/1000 - sum(b.CPU) WaitTime_ms, convert(decimal(8,2),
	        (((sum(b.duration)/1000.00) - sum(b.cpu))/(SUM(b.duration)/1000))*100) waitpercentage, 
	        sum(b.Reads) Reads, COUNT(*) Executions, (sum(b.Duration)/1000)/COUNT(*) AvgDuration, 
	        sum(b.CPU)/count(*) AvgCPU, substring(ub.NormText, 1, 100) NormText , b.HashID
        from ReadTrace.tblBatches b 
	        join ReadTrace.tblUniqueBatches ub
	        on b.HashID = ub.HashID
            group by ub.NormText, b.HashID
            order by Duration_ms desc

### Stats for a specific query (based on HashID pulled form above)

        select top 20000 b.Session, b.Duration/1000 Duration, 
            (b.CPU) CPU, (b.Reads) Reads, b.attnseq, b.starttime, 
            b.endtime,   substring(u.OrigText, 1, 1000) OrigText, batchseq 
        from ReadTrace.tblBatches b
	        join ReadTrace.tblUniqueBatches u
	        on b.HashID = u.HashID
            join ReadTrace.tblConnections c
            on b.ConnSeq = c.ConnSeq and b.session = c.session 
            where b.HashID = 5155459154697299715
            order by duration desc

### What is the overall Pssdiag/SQLLogScout data collection time - in traces

        select Min(tb.StartTime) CollectionStartTime, max(tb.EndTime)     CollectionEndTime, 
	        DATEDIFF(MINUTE, min(tb.starttime), max(tb.EndTime)) CollectionDuration_min
        from ReadTrace.tblBatches tb


### Get the overall waits on server

        IF OBJECT_ID ('DataSet_WaitStats_WaitStatsTop5Categories') IS 
        NOT NULL AND OBJECT_ID ('tbl_OS_WAIT_STATS') IS NOT NULL
        
        EXEC DataSet_WaitStats_WaitStatsTop5Categories 

### Find any waits for a particular query (using the HashID of query)
    
        select runtime,ecid,blocking_session_id, task_state, wait_type, 
        	wait_duration_ms, wait_resource, tran_name, command, request_status 
        from tbl_REQUESTS r join ReadTrace.tblBatches b
        	on r.session_id = b.Session
        	and dateadd(hh, -2, r.runtime) between b.starttime and b.endtime  --have to modify datediff to account for Xevents times vs. server times
        where HashID = 5155459154697299715  -- change this value as per your query returning
        	and task_state != 'running' and task_state != 'runnable' 


### Find any waits for a particular query
    Taking here top 20 waits for a particular query

        select runtime,ecid,blocking_session_id, task_state, wait_type, 
    	    wait_duration_ms, wait_resource, tran_name, command, request_status 
        from tbl_REQUESTS r 
            where session_id in (
            select distinct top 20 t.session from ReadTrace.tblBatches t
            where HashID = -6705165089339531372 -- change this value as per your query returning
            and r.runtime between t.starttime and t.endtime)
        order by runtime asc
    