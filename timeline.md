# Investigation Timeline – Sysmon Alert Validation

## 1. Investigation Details

| Item | Value |
|---|---|
| Date | 15-12-2026 |
| Endpoint | DESKTOP-9MMM37V |
| Username | Dell |
| Operating System | Windows 11 Pro |
| PowerShell | 7.7.0 |
| Sysmon | 15.21 |
| Investigation start | 09:23:45 |
| Investigation end | 10:29:13 |
| Approximate duration | 65 minutes, 28 seconds |

The timeline below separates controlled test activity from background endpoint activity and later analysis.

## 2. Chronological Timeline

| Time | Activity | Source | Observation |
|---|---|---|---|
| 09:18:21 | System information collected | PowerShell | Hostname, username, OS and PowerShell version recorded |
| 09:19:23 | Sysmon log status checked | PowerShell | Sysmon Operational channel enabled; 51,596 records |
| 09:19:33 | Monitoring services checked | PowerShell | Sysmon64 and WazuhSvc running |
| 09:23:45 | Investigation start recorded | PowerShell | Start timestamp captured |
| 09:23:48 | Adobe process creation | Sysmon EID 1 | Background application activity |
| 09:23:50 | Controlled test file created | PowerShell | 50-byte text file created |
| 09:23:56 | whoami.exe executed | Sysmon EID 1 | Process creation observed |
| 09:24–09:26 | Repeated PowerShell executions | Sysmon EID 1 | Multiple process executions visible at approximately five-second intervals |
| 10:20:30 | DNS event activity | Sysmon EID 22 | Background DNS activity |
| 10:25:08 | McAfee DNS query | Sysmon EID 22 | mcafee.com query by McAfee process running as SYSTEM |
| 10:28:18 | example.com DNS query | Sysmon EID 22 | Query from PowerShell 7.7.0; status 0 |
| 10:28:18 | visualstudio.com DNS query | Sysmon EID 22 | Query from PowerShell 7.7.0 |
| 10:29:13 | Investigation end recorded | PowerShell | End timestamp captured |
| 10:34:34 | Process event XML saved | File timestamp | Process event export present |
| 10:35:35 | File event XML saved | File timestamp | File event export present |
| 10:38:16 | Process investigation CSV saved | File timestamp | Process details extracted |
| 10:40:34 | Executable hash saved | File timestamp | whoami.exe SHA256 recorded |
| 10:41:19 | Event summary saved | File timestamp | Event counts exported |
| 10:42:12 | Investigation notes file updated | File timestamp | Notes file present |
| 10:43:02 | Evidence inventory updated | File timestamp | Inventory file present; reported size was zero bytes |

**Timeline note:** File timestamps for analysis outputs are included as recorded in the evidence inventory. They indicate when those files were last written, not necessarily the exact time when every command began or completed.

## 3. Event Collection Summary

| Event ID | Event Type | Count |
|---|---|---:|
| 1 | Process Creation | 537 |
| 3 | Network Connection | 110 |
| 11 | File Creation | 396 |
| 22 | DNS Query | 77 |
| | **Total** | **1,120** |

These are collection counts for the selected time window, not counts of events exclusively caused by the controlled tests.

## 4. Controlled Activity Summary

| Activity | Result |
|---|---|
| Test file creation | Successful |
| whoami.exe execution | Successful |
| whoami /all execution | Successful |
| example.com DNS lookup | Successful |
| Sysmon process event collection | Events collected |
| Sysmon file event collection | Events collected; test file match not confirmed in displayed output |
| DNS event collection | Events collected |

## 5. Investigation Notes

- The collection window was longer than the actual controlled test sequence.
- Several background Windows and application processes appeared in the collected telemetry.
- Repeated PowerShell executions were observed and remain an investigation lead.
- The available WMI-related process excerpt is insufficient to establish malicious activity.
- The example.com DNS query was recorded successfully.
- The filtered Event ID 11 query did not confirm the controlled test file creation.

## 6. Conclusion

The timeline demonstrates how controlled endpoint activity can be compared with Sysmon records.

It also highlights why accurate timestamps and process-level correlation are important. A broad collection window includes unrelated activity, and temporal proximity alone does not prove that two events are connected.
