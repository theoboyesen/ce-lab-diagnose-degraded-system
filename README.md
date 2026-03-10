# Lab M6.04 - Diagnose Degraded System and Write Root Cause Note

## Investigation Summary

This investigation used the RED and USE troubleshooting frameworks to systematically diagnose a degraded web application.

The RED method was used to analyze request rate, error rate, and latency.  
The USE method was then applied to evaluate infrastructure resources including CPU, memory, and database connections.

By combining these approaches, the root cause of the incident was identified.

## Key Findings

- Root cause: Database connection pool exhaustion
- Traffic increased 3x compared to normal levels
- CPU and memory remained within normal ranges
- Requests queued due to limited database connections

## Timeline of Discovery

| Time | Action |
|-----|------|
| T+0 min | Alert triggered for high latency |
| T+10 min | RED method confirmed traffic spike and latency increase |
| T+20 min | USE method identified database connection pool exhaustion |
| T+30 min | Connection pool size increased |
| T+40 min | System performance recovered |

## Repository Contents

- `rca/root-cause-analysis.md` — Full RCA document
- `analysis/red-method-analysis.md` — RED method investigation
- `analysis/use-method-analysis.md` — USE method investigation
- `proposals/immediate-fix.md` — Short-term mitigation
- `proposals/long-term-fix.md` — Long-term solution


# Submission
