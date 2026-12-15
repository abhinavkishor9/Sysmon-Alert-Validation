# Sysmon Alert Validation

Hands-on endpoint investigation using PowerShell and Sysmon on Windows 11.

## Overview

This lab focuses on validating endpoint activity by collecting and examining Sysmon telemetry. Instead of relying on a security dashboard, the investigation uses PowerShell to retrieve Windows endpoint events and inspect the underlying process, file, network and DNS activity.

The objective is to understand what happened on the endpoint, identify the evidence available and avoid treating every recorded event as suspicious.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 Pro |
| Hostname | DESKTOP-9MMM37V |
| PowerShell | 7.7.0 |
| Sysmon | 15.21 |
| Wazuh Agent | Running |
| Event Log | Microsoft-Windows-Sysmon/Operational |

## Lab Objectives

- Verify Sysmon and Wazuh agent availability.
- Generate harmless endpoint activity.
- Collect Sysmon process, file, network and DNS events.
- Extract process details into CSV format.
- Examine executable metadata, SHA256 hash and digital signature.
- Review collected telemetry and distinguish controlled activity from background activity.
- Document findings, limitations and investigation conclusions.

## Activities Performed

1. Created a controlled test directory and text file.
2. Executed `whoami.exe` and `whoami /all`.
3. Performed a DNS lookup for `example.com`.
4. Collected Sysmon Event IDs 1, 3, 11 and 22.
5. Exported event records in XML format.
6. Extracted process details into a CSV file.
7. Examined the `whoami.exe` executable.
8. Calculated its SHA256 hash and checked its Authenticode signature.
9. Generated an event summary and evidence inventory.

## Sysmon Event IDs

| Event ID | Event | Investigation purpose |
|---|---|---|
| 1 | Process Creation | Identify process execution and parent-child relationships |
| 3 | Network Connection | Review recorded network connections |
| 11 | File Create | Investigate file creation |
| 22 | DNS Query | Review DNS requests and query results |

## Observed Results

The following event counts were collected during the recorded investigation window.

| Event Type | Event ID | Count |
|---|---:|---:|
| Process Creation | 1 | 537 |
| Network Connection | 3 | 110 |
| File Creation | 11 | 396 |
| DNS Query | 22 | 77 |

These counts represent all matching events in the collection window. They are not counts of events generated exclusively by the controlled tests.

### Process investigation

The process investigation included `whoami.exe` and multiple PowerShell executions.

The `whoami.exe` executable was found at:

`C:\Windows\System32\whoami.exe`

SHA256:

`23240EF9F8B80A9A324110B1C2331DE31DC1B0E08F5359CB707E51A939AF56CD3`

Authenticode signature: `Valid`

Signer: Microsoft Windows.

### DNS investigation

The `example.com` lookup returned successfully.

A Sysmon Event ID 22 record showed:

- Query name: `example.com`
- Query status: `0`
- Process: PowerShell 7.7.0
- User: `DESKTOP-9MMM37V\Dell`

The recorded DNS results included:

- `172.66.147.243`
- `104.20.23.154`
- IPv6 results were also present.

## Important Investigation Observations

- Sysmon and the Wazuh agent were running during the initial environment checks.
- The controlled test file was created successfully.
- The displayed filtered Event ID 11 query did not return a matching record for the test file.
- The collected process events included repeated PowerShell executions and other normal application and Windows activity.
- The collection window was approximately 65 minutes, so background events were included.
- Event counts alone do not establish suspicious behaviour.
- The presence of a valid digital signature does not prove that every execution of a signed executable is legitimate.

## Limitations

- No specific Wazuh alert or detection rule was reviewed.
- The Wazuh dashboard was not used.
- The Event ID 11 filtered output did not confirm the controlled test file creation.
- The collection window was longer than the controlled test sequence.
- Background activity could not be attributed to the controlled tests without additional correlation.

## Conclusion

This lab demonstrated how to collect and examine endpoint telemetry using PowerShell and Sysmon without relying on a dashboard.

It provided practical experience with process investigation, file metadata, hashes, digital signatures, network events and DNS queries.

The main lesson is that endpoint events provide evidence, but their meaning depends on context and correlation. An event should not be classified as malicious merely because it appears in a security log.

## Disclaimer

All activities in this lab were performed on a controlled Windows endpoint for learning and defensive security investigation. No malware was used, and no security protections were intentionally disabled.
