# 🛡️ Windows Endpoint Analysis & Incident Response Lab

![Status](https://img.shields.io/badge/Status-Completed-success)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20DFIR-blue)
![OS](https://img.shields.io/badge/OS-Windows-lightgrey)
![Tools](https://img.shields.io/badge/Tools-Metasploit%20%7C%20Wireshark%20%7C%20PowerShell-orange)

## 📌 Project Overview
This repository documents a comprehensive defensive analysis of a controlled endpoint compromise within an isolated lab environment. The project simulates the full lifecycle of a cyberattack—from payload generation (Red Team) to network traffic analysis, artifact identification, and the development of a custom PowerShell automation tool for rapid incident response (Blue Team).

## 🎯 Key Objectives & Skills Demonstrated
*   Adversary Simulation: Generated and executed a windows/x64/meterpreter/reverse_tcp payload using Metasploit against an isolated Windows VM.
*   Network Forensics: Captured and analyzed C2 (Command and Control) traffic using Wireshark. Filtered background noise to isolate the reverse shell connection on port 4444.
*   Endpoint Triage: Utilized native Windows tools (Netstat, Tasklist) to identify malicious processes (shell.exe) and their parent-child relationships.
*   Persistence & Artifact Hunting: Inspected common persistence locations (Registry Run keys, Scheduled Tasks) and checked for signs of process injection (LOLBins).
*   Tool Development (PowerShell): Authored EndpointAnalysis.ps1, a custom incident response script that automates the first 5 minutes of a SOC triage, exporting system processes and network connections to structured CSV files.
*   Threat Mapping: Mapped the entire attack chain to the MITRE ATT&CK framework.

## 📂 Repository Structure
*   📁 /report: Contains the full detailed Incident Response Report (PDF).
*   📁 /scripts: Contains the custom PowerShell automation script (EndpointAnalysis.ps1).
*   📁 /screenshots: Visual evidence of the attack, network capture, process tree, and script execution.

## 💻 The PowerShell Module: EndpointAnalysis.ps1
As a SOC Analyst, the first 5 minutes of an incident are critical. I designed this script to gather high-fidelity forensic artifacts rapidly. 
What the script does:
1.  Dumps active network connections with associated PIDs and process names.
2.  Lists running processes with their full executable paths and start times.
3.  Outputs a clean, centralized CSV report for further analysis by the Incident Response team.

*(View the full script [here](./scripts/EndpointAnalysis.ps1))*

## 🗺️ MITRE ATT&CK Mapping
Based on the lab simulation, the following techniques were observed and mapped:

| Tactic | Technique ID | Technique Name |
| :--- | :--- | :--- |
| Execution | T1204.002 | User Execution: Malicious File |
| Execution | T1059.001 | Command and Scripting Interpreter: PowerShell |
| Command and Control | T1071.001 | Application Layer Protocol: Web Protocols |
| Discovery | T1057 | Process Discovery |
| Discovery | T1049 | System Network Connections Discovery |

## 🛡️ Defensive Recommendations
Based on the analysis, the following detection and mitigation controls are recommended:
1.  Application Control: Implement AppLocker or Windows Defender Application Control (WDAC) to prevent the execution of untrusted binaries (like shell.exe).
2.  Process Monitoring: Enable Windows Event ID 4688 (Process Creation) and monitor for suspicious parent-child relationships (e.g., a web browser or Office document spawning cmd.exe or powershell.exe).
3.  Network Detection: Configure EDR/Firewall rules to alert on sustained outbound connections to non-standard ports (e.g., port 4444) with regular beaconing intervals.
5.  PowerShell Logging: Enable Script Block Logging (Event ID 4104) to capture malicious or obfuscated PowerShell commands.

---
*Disclaimer: All activities were performed in an isolated, controlled lab environment for educational and defensive research purposes. Never execute payloads on production systems.*
4.  Network Detection: Configure EDR/Firewall rules to alert on sustained outbound connections to non-standard ports (e.g., port 4444) with regular beaconing intervals.
5.  PowerShell Logging: Enable Script Block Logging (Event ID 4104) to capture malicious or obfuscated PowerShell commands.
