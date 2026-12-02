# Project 3 – Network Traffic and DNS Monitoring

## Objective
The objective of this project was to monitor network connections and DNS activity, identify potentially suspicious network behavior, and investigate alerts using Splunk, Sysmon, and Wireshark.

## Tools Used
- Splunk Enterprise
- Splunk Universal Forwarder
- Microsoft Sysmon
- Wireshark
- Windows PowerShell
- Ubuntu Server
- VirtualBox

## Project Activities
- Configured Sysmon to capture network connections and DNS queries.
- Created SPL searches to analyze Event IDs 1, 3, and 22.
- Correlated process execution, DNS queries, and network connections using Process GUIDs.
- Investigated network traffic and destination ports.
- Created and validated an unusual network port alert.
- Captured and analyzed TCP and HTTP traffic using Wireshark.
- Correlated Wireshark packet captures with Splunk events.
- Updated the SOC monitoring dashboard with network and DNS counters.

## Investigation Results
Successfully detected PowerShell communicating over TCP port 8080 in a controlled lab environment. Wireshark confirmed the TCP handshake, HTTP GET request, and HTTP 200 OK response.

The activity was classified as authorized lab activity rather than a malicious connection.

## Lessons Learned
This project helped me understand how to correlate endpoint logs with network packet captures, troubleshoot Sysmon configurations, investigate unusual ports, and validate security alerts.

An unusual port alone does not indicate malicious activity. Additional investigation is necessary to determine the nature of the connection.
