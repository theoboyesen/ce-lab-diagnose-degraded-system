# Root Cause Analysis: High Latency Incident

## Executive Summary

A performance degradation occurred where API latency increased from approximately 300ms (P95) to 5000ms (P95).  
Users experienced slow responses and an increased error rate of around 5%.

The investigation identified **database connection pool exhaustion** as the root cause.

## Timeline

| Time | Event |
|-----|------|
| 14:00 | CloudWatch alert triggered due to high latency |
| 14:05 | On-call engineer notified |
| 14:10 | RED method analysis started |
| 14:15 | Confirmed increased traffic, latency, and error rate |
| 14:20 | USE method investigation started |
| 14:25 | Database connection pool observed at 100% utilization |
| 14:30 | Root cause identified |
| 14:35 | Connection pool size increased |
| 14:40 | System performance began recovering |

## Root Cause

The database connection pool was configured with a maximum of **20 connections**.

Due to a sudden **3x increase in incoming traffic**, all connections became occupied, causing requests to queue and eventually timeout.

## Evidence

- Increased request rate observed in CloudWatch
- Latency increased significantly during the traffic spike
- Error rate increased to ~5%
- CPU and memory remained within normal limits
- Database connection pool usage reached 100%

## Impact

- Users experienced slow application responses
- Approximately 5% of requests failed
- Service performance degraded for approximately one hour

## Resolution

The connection pool size was increased from **20 to 50 connections**, allowing more concurrent database queries.

After the change:

- Latency returned to normal levels
- Error rates decreased
- Database pool utilization dropped to safe levels
