# Sysmon-Alert-Validation
## Overview
### 1. What Is Alert Validation?

Alert validation is the process of examining an alert or suspicious endpoint activity to determine what actually happened and whether the activity represents a security concern.

Security tools generate alerts based on rules, behaviours and observed events. However, an alert does not automatically confirm an incident.

An analyst must examine the underlying evidence, understand the execution context and correlate related activity before reaching a conclusion.

### 2. Why Is Alert Validation Important?

An endpoint generates activity continuously.

Applications launch processes, Windows services communicate with other components, files are created and modified, and applications perform DNS queries and network connections.

Some of this activity may look unusual without being malicious.

Alert validation helps an analyst:

- Understand what triggered an alert.
- Identify the process responsible for the activity.
- Examine the parent-child process relationship.
- Review associated file and network activity.
- Distinguish legitimate activity from suspicious behaviour.
- Avoid unnecessary incident escalation.

### 3. Understanding Sysmon Telemetry

Sysmon is a Windows system monitoring tool that records detailed information about selected system activities.

Its events are available through:

`Microsoft-Windows-Sysmon/Operational`

The following event IDs are useful during endpoint investigations.

| Event ID | Description | What an Analyst Investigates |
|---|---|---|
| 1 | Process Creation | Executable, command line, user and parent process |
| 3 | Network Connection | Source process, destination IP and port |
| 11 | File Create | Created file, path and responsible process |
| 13 | Registry Value Set | Registry value and modifying process |
| 22 | DNS Query | Queried domain, process and query results |

These events provide different pieces of evidence. Their presence does not automatically establish malicious behaviour.

### 4. Process Investigation

Process creation is one of the most useful sources of endpoint investigation data.

Sysmon Event ID 1 records details such as:

- Executable path.
- Command line.
- User account.
- Process ID.
- Process GUID.
- Parent executable.
- Parent process ID.
- Parent process GUID.

For example, PowerShell launched by a Windows service may be legitimate administration activity or may require further investigation.

The parent process, command line, execution context and associated activity help determine what happened.

### 5. File and Network Investigation

File creation and network activity provide additional context.

An analyst may investigate:

- Whether a process created an unexpected file.
- Whether the file was created in an unusual directory.
- Which process initiated a network connection.
- Whether a DNS query was related to the investigated process.
- Whether the observed activity matches the expected application behaviour.

A DNS query and a network connection are separate events. A DNS query alone does not prove that a connection was established.

### 6. Hashes and Digital Signatures

A file hash provides a value calculated from the file's contents.

SHA256 can be used to identify a particular file version and compare it with other copies or trusted reference data.

A digital signature helps verify the file's publisher and integrity.

However:

- A matching hash does not establish that a file is safe.
- A valid signature does not prove that the process is being used legitimately.
- An unsigned file is not automatically malicious.

These checks are supporting evidence, not standalone verdicts.

### 7. Evidence Correlation

A reliable investigation connects related events using available evidence.

Useful correlation fields include:

- Timestamp.
- Process ID.
- Process GUID.
- Parent process GUID.
- Executable path.
- Command line.
- User account.
- File path.
- Destination IP and port.

For example, if a process creation event is followed by a file creation event, the analyst should check whether the process identifiers and other event details support the relationship.

Events occurring close together in time should not automatically be treated as related.

### 8. Alert Classification

After reviewing the available evidence, an analyst can classify a detection.

| Classification | Explanation |
|---|---|
| True positive | The detection correctly identified suspicious activity. |
| Benign true positive | The detection correctly identified the activity, but the activity was legitimate. |
| False positive | The detection incorrectly identified activity as matching the behaviour it was intended to detect. |
| Inconclusive | Available evidence is insufficient to reach a reliable conclusion. |

The classification must be supported by the detection's intended behaviour and the evidence collected.

### 9. Key Investigation Principle

The most important principle is to separate observations from conclusions.

- **Confirmed observation:** Directly supported by collected evidence.
- **Suspicious indicator:** Activity that requires further examination.
- **Assumption:** An explanation that has not yet been verified.
- **Unknown:** Information that is not available from the collected evidence.

An effective endpoint investigation does not force a conclusion. It explains what the evidence establishes, what remains uncertain and what should be investigated next.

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

### 1. Primary Objective

The objective of this lab is to develop practical endpoint investigation skills by generating controlled activity on a Windows system, collecting Sysmon telemetry and examining the resulting evidence using PowerShell.

The exercise focuses on understanding how endpoint events can be used to validate observed activity and support an investigation.

### 2. Specific Objectives

By completing this lab, the learner should be able to:

1. **Verify endpoint monitoring**
   - Check the Sysmon service and Operational event channel.
   - Verify the Wazuh agent service status.

2. **Generate controlled endpoint activity**
   - Create a harmless test file.
   - Execute Windows identity commands.
   - Perform a DNS lookup.

3. **Collect endpoint telemetry**
   - Retrieve process creation events.
   - Examine file creation events.
   - Review network connection events.
   - Investigate DNS query events.

4. **Investigate process execution**
   - Identify executable paths and command lines.
   - Examine parent-child process relationships.
   - Understand process IDs and process GUIDs.

5. **Examine executable properties**
   - Collect file metadata.
   - Calculate a SHA256 hash.
   - Verify the Authenticode signature.

6. **Analyse and correlate evidence**
   - Compare events within a defined time window.
   - Distinguish controlled activity from background system activity.
   - Avoid attributing events without sufficient supporting evidence.

7. **Document investigation findings**
   - Record confirmed observations and suspicious indicators.
   - Identify assumptions and unknowns.
   - Document collection limitations and investigation conclusions.

### 3. Expected Learning Outcomes

After completing the exercise, the learner should be able to explain how Sysmon supports endpoint investigations, how process and supporting telemetry can be correlated, and why individual events should not be treated as proof of malicious activity.

The learner should also understand the distinction between validating endpoint telemetry and confirming an actual security alert.

## Lab Scenario

### Scenario

An endpoint security analyst is reviewing activity on a Windows 11 workstation. Before investigating more complex endpoint behaviour, the analyst wants to understand how normal user activity is recorded and how the resulting telemetry can be examined during an investigation.

The workstation has Sysmon installed and a Wazuh agent running. The analyst decides to perform a few harmless activities and use PowerShell to collect the corresponding endpoint events.

The controlled activities include creating a test text file, executing Windows identity commands and performing a DNS lookup for `example.com`.

After generating the activity, the analyst retrieves Sysmon events and examines process creation, file creation, network connection and DNS query records.

### Investigation Tasks

The analyst must:

- Verify that Sysmon and the Wazuh agent are running.
- Record the endpoint and investigation details.
- Generate the controlled test activity.
- Collect relevant Sysmon events.
- Identify the processes and commands involved.
- Examine the parent-child process relationships.
- Check the executable's metadata, hash and digital signature.
- Review whether the collected events support the expected test activity.
- Separate controlled activity from unrelated background processes.

### Investigation Challenge

The collected event logs contain more than just the test activity. Windows services, installed applications and background processes also generate events during the investigation window.

The analyst must avoid assuming that every event is connected to the controlled tests.

The file creation query also needs careful validation: the test file exists, but the displayed filtered Sysmon Event ID 11 output does not show a matching event.

The analyst must document this limitation rather than claim that the file creation was confirmed by Sysmon.

### Expected Outcome

At the end of the lab, the analyst should have a collection of Sysmon event records, a process investigation CSV, executable hash and signature information, an event summary and written investigation notes.

The final report should explain what was successfully observed, what could not be confirmed and which additional checks would be needed.

The exercise demonstrates an important endpoint investigation principle: collect evidence first, correlate it carefully and make conclusions only when the available evidence supports them.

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

