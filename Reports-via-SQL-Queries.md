## Purpose

This page provides queries that you can run directly against the SQL Nexus database to get useful information from your performance data. These queries mimic some of the GUI reports but mostly expand on them or provide more advanced analysis scenarios.

## Queries

Below are the most common troubleshooting queries you can use in analyzing the SQL Nexus data:

### Top 50 queries by duration (aggregate stats)

```sql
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
```
### Stats for a specific query (based on HashID pulled form above)

```sql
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
```

### What is the overall Pssdiag/SQLLogScout data collection time - in traces

```sql
SELECT Min(tb.StartTime) AS CollectionStartTime, 
       max(tb.EndTime)   AS  CollectionEndTime, 
       DATEDIFF(MINUTE, min(tb.starttime), max(tb.EndTime)) AS CollectionDuration_min
FROM ReadTrace.tblBatches tb
```

### Get the overall waits on server
```sql
IF OBJECT_ID ('DataSet_WaitStats_WaitStatsTop5Categories') IS NOT NULL AND OBJECT_ID ('tbl_OS_WAIT_STATS') IS NOT NULL
   EXEC DataSet_WaitStats_WaitStatsTop5Categories 
```

### Find any waits for a particular query (using the HashID of query)

```sql
select runtime,ecid,blocking_session_id, task_state, wait_type, 
	wait_duration_ms, wait_resource, tran_name, command, request_status 
from tbl_REQUESTS r join ReadTrace.tblBatches b
	on r.session_id = b.Session
	and dateadd(hh, -2, r.runtime) between b.starttime and b.endtime  --have to modify datediff to account for Xevents times vs. server times
where HashID = <hash_id>  -- change this value as per your query returning
	and task_state != 'running' and task_state != 'runnable' 
```

### Find any waits for a particular query (using top 20 waits for a particular query)

```sql
select runtime,ecid,blocking_session_id, task_state, wait_type, 
	wait_duration_ms, wait_resource, tran_name, command, request_status 
from tbl_REQUESTS r 
	where session_id in (
	select distinct top 20 t.session from ReadTrace.tblBatches t
	where HashID = <hash_id> -- change this value as per your query returning
	and r.runtime between t.starttime and t.endtime)
order by runtime asc
```

### Aggregate waits and the waiting queries from table tbl_batches (To get an idea where is the issue)

```sql
select count(*) occurrences, sum(r.wait_duration_ms) WaitDensity_ms, r.wait_type, 
     q.procname, q.stmt_text 
from tbl_REQUESTS r
     join tbl_NOTABLEACTIVEQUERIES q
     on r.session_id = q.session_id
     and r.runtime = q.runtime
where wait_type is not null 
     and wait_type not in ('SP_SERVER_DIAGNOSTICS_SLEEP', 'backupio', 'BROKER_RECEIVE_WAITFOR')
group by r.wait_type, q.procname, q.stmt_text
order by WaitDensity_ms desc
```   

### Waits aggregated by wait resource and wait type

```sql
select COUNT(*) occurrences, wait_resource, wait_type, 
	max(wait_duration_ms) maxWaitMs
from tbl_REQUESTS 
where wait_type is not null
group by wait_resource, wait_type
order by occurrences desc
```

### Counts per wait type
```sql
select count(*) occurrences, wait_type 
from tbl_REQUESTS r
where wait_type is not null
group by wait_type
order by occurrences Desc
```
### Find head blockers and their queries
```sql
select runtime, head_blocker_session_id, head_blocker_proc_name,stmt_text as head_blocker_stmt, 
        blocked_task_count, tot_wait_duration_ms as blocked_total_wait_dur_ms, 
	avg_wait_duration_ms as blocked_avg_wait_dur_ms 
from tbl_HEADBLOCKERSUMMARY
order by runtime 
```

### Find all blocked spids throughout entire PSSDIAG/SQLLogScout collection and the queries they are running
```sql
select * from tbl_REQUESTS r join tbl_NOTABLEACTIVEQUERIES q
	on r.session_id = q.session_id
	and r.runtime = q.runtime
where blocking_session_id <> 0
order by r.rownum
```

### If statement events were collected, find all the statements that belong to a single batch
```sql
select sum(cpu) CPU, sum(Duration/1000.0) Duration , count(*) Occurrences, ub.NormText
from ReadTrace.tblStatements b join ReadTrace.tblUniqueStatements ub
	on b.HashID = ub.HashID
where b.BatchSeq = <BatchSeq ID> -- Please put here Batch Sequence ID
group by NormText
order by Duration Desc
```

### Find all the batches executed by a particular application
```sql
select * from ReadTrace.tblBatches b 
			  join ReadTrace.tblConnections c
			  on b.ConnSeq = c.ConnSeq and b.session = c.session 
where c.ApplicationName = 'sqlcmd'
```

### Find Application Names 
/* 
This script finds the top 100 long running queries for which the CPU time is less than 80% of Duration , 
meaning there was a wait. 
Then it finds what wait types are responsible for this wait and summarizes the total wait_time by wait type for that query.
Feel free to chagne something else or change the 80% to a smaller percent as these are arbitrary choices. The latter would mean that if say 50% was chosen, then out of the total duration the query ran on the CPU only 50% of the time, and the rest it waited for something. 
*/

```sql
with BatchesData (Session, starttime, endtime, hashid, cpu,duration, CpuPercentOfDuration, NormText)
as 
(
	select Session, starttime, endtime, b.hashid, cpu,duration, (CPU/Duration)/1000 CpuPercentOfDuration, NormText
	from ReadTrace.tblBatches b join ReadTrace.tblUniqueBatches ub
	           on b.HashID = ub.HashID
	where duration !=0
)
select top 100 max(wait_duration_ms) MaxWaitDuration, r.wait_type, t.NormText--aggreate the duration per wait_type
from tbl_REQUESTS r
       join BatchesData t
       on r.runtime between t.starttime and t.endtime
       and r.session_id = t.Session
where t.cpupercentofduration < 0.80               -- where CPU is less than 80% of duration
and task_state != 'running' and task_state != 'runnable' 
group by wait_type, NormText
order by MaxWaitDuration desc
```