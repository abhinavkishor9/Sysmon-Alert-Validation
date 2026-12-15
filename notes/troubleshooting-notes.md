# Troubleshooting Notes – Sysmon Alert Validation

This document records issues, observations and troubleshooting considerations encountered while collecting and analysing Sysmon events.

## 1. Sysmon Service Verification

### Observation

The Sysmon service was running.

```powershell
Get-Service -Name "Sysmon*"
```

Observed status:

- Service: Sysmon64
- Status: Running

The Sysmon Operational channel was also enabled.

### Troubleshooting

If the service is not returned, discover the available service names:

```powershell
Get-Service |
    Where-Object {
        $_.Name -match "Sysmon" -or
        $_.DisplayName -match "Sysmon"
    }
```

Check the event channel:

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-Sysmon/Operational"
```

Do not assume that a missing event means Sysmon is stopped. Check the service, channel status, event time range and configuration.

## 2. Wazuh Agent Verification

### Observation

The Wazuh agent service was running.

```powershell
Get-Service -Name "WazuhSvc"
```

Observed status:

- Service: WazuhSvc
- Display name: Wazuh
- Status: Running

### Troubleshooting

If the service is not found, search for it:

```powershell
Get-Service |
    Where-Object {
        $_.Name -match "Wazuh" -or
        $_.DisplayName -match "Wazuh"
    }
```

This lab did not use the Wazuh dashboard or verify a specific Wazuh alert.

## 3. Controlled File Creation Not Found in Filtered Output

### Observation

The test file was created successfully:

`C:\EPP-EDR-Labs\Step02-Lab03\evidence\controlled-test\alert-validation-test.txt`

However, the displayed Sysmon Event ID 11 filter returned no matching event.

### Troubleshooting

First, verify that the file exists:

```powershell
Test-Path "$BasePath\evidence\controlled-test\alert-validation-test.txt"
```

Search the Sysmon Event ID 11 records over a wider time range:

```powershell
$FileEvents = Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 11
    StartTime = (Get-Date "2026-12-15 09:20:00")
    EndTime = (Get-Date "2026-12-15 09:30:00")
} -ErrorAction SilentlyContinue

$FileEvents |
    Where-Object {
        $_.Message -like "*alert-validation-test.txt*"
    } |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

If no event appears:

- Confirm the correct time range.
- Check the full event message.
- Confirm that Sysmon is recording Event ID 11.
- Review the active Sysmon configuration if necessary.
- Do not claim that Sysmon recorded the test file unless a matching event is found.

The file's existence and the presence of a corresponding Sysmon event are two separate findings.

## 4. Large Number of Process Events

### Observation

The process collection returned 537 Event ID 1 records.

The investigation window was approximately 65 minutes long.

The process listing included Windows services, PowerShell, Firefox, Intel Graphics Software, Adobe Acrobat and other applications.

### Explanation

Sysmon records normal system and application activity as well as activity initiated by the user.

A broad collection window can therefore produce many unrelated events.

### Troubleshooting

For future controlled tests, use a shorter time window:

```powershell
$StartTime = Get-Date

# Perform the controlled activity here.

$EndTime = Get-Date
```

Then query events between these two timestamps.

A shorter time window reduces unrelated activity and makes correlation easier.

## 5. Repeated PowerShell Executions

### Observation

The process listing contained repeated PowerShell executions at approximately five-second intervals.

A process event excerpt also showed:

- Parent image: WmiPrvSE.exe
- Parent user: NT AUTHORITY\SYSTEM

### Investigation guidance

This is an investigation lead, not a confirmed security incident.

To investigate further, examine:

- The complete child process image.
- The full command line.
- Parent and child process GUIDs.
- The user and integrity level.
- Related file and network events.
- Any referenced script and its contents.

Do not label the activity malicious based only on the parent process or execution frequency.

## 6. DNS Query Interpretation

### Observation

A Sysmon Event ID 22 record showed:

- Query name: example.com
- Query status: 0
- Process: PowerShell 7.7.0

The DNS lookup also returned IPv4 and IPv6 results through Resolve-DnsName.

### Explanation

Event ID 22 records DNS query activity. Event ID 3 records network connections.

A DNS query does not prove that a subsequent network connection occurred.

Correlate the events using timestamps, process IDs and process GUIDs before associating a connection with a DNS request.

## 7. PowerShell NoTypeInformation Warning

### Observation

PowerShell 7.7.0 displayed:

`Parameter 'NoTypeInformation' is obsolete and has no effect.`

This occurred when exporting CSV files with:

```powershell
Export-Csv -NoTypeInformation
```

### Explanation

In current PowerShell versions, omitting `-NoTypeInformation` is sufficient because type information is not included by default.

### Updated command

```powershell
$ProcessDetails |
    Export-Csv "$BasePath\analysis\process-investigation.csv"
```

The warning does not by itself indicate that the CSV export failed.

## 8. Evidence Inventory Was Empty

### Observation

The evidence inventory showed a file size of zero bytes:

`analysis\evidence-inventory.csv`

The displayed inventory included the inventory file itself.

### Troubleshooting

Generate the file list first, then export it:

```powershell
$Inventory = Get-ChildItem -Path $BasePath -File -Recurse |
    Where-Object {
        $_.Name -ne "evidence-inventory.csv"
    } |
    Select-Object FullName, Length, LastWriteTime

$Inventory |
    Export-Csv "$BasePath\analysis\evidence-inventory.csv"
```

Verify the output:

```powershell
Get-Item "$BasePath\analysis\evidence-inventory.csv" |
    Select-Object FullName, Length
```

Then inspect it:

```powershell
Import-Csv "$BasePath\analysis\evidence-inventory.csv" |
    Format-Table -AutoSize
```

## 9. Evidence Collection and Attribution

### Important lesson

The event counts represent all events returned during the selected time window.

They do not prove that every event was generated by the controlled test.

For reliable attribution:

- Record the start and end timestamps immediately around each test.
- Search for the specific executable or file name.
- Compare process IDs and process GUIDs.
- Check the parent process and command line.
- Keep unrelated background activity separate from confirmed test activity.

## 10. General Investigation Rule

Do not treat an event as malicious simply because it appears unusual.

Record what is confirmed, what is suspicious, what is assumed and what remains unknown.

Preserve the original evidence before making changes to the endpoint or its configuration.
