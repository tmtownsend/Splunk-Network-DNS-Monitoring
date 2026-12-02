# Network Security Investigation Report

**Project:** SOC Home Lab – Project 3  
**Analyst:** Teshedra Townsend  
**Investigation Date:** November 29, 2026  
**Severity:** Medium  
**Classification:** Benign True Positive  
**Status:** Closed

## 1. Executive Summary

A network security alert was generated after PowerShell established a TCP connection using destination port 8080. An investigation was conducted using Splunk, Sysmon, and Wireshark to determine the source, purpose, and potential security impact of the network activity.

## 2. Investigation Tools

- Splunk Enterprise – SIEM monitoring and alert detection
- Sysmon – Endpoint process, network, and DNS logging
- Wireshark – Network packet capture and analysis
- PowerShell – Controlled network activity simulation
- Ubuntu Server – Local HTTP test server

## 3. Investigation Findings

| Evidence | Findings |
|---|---|
| Process | powershell.exe |
| Source IP | 127.0.0.1 |
| Source Port | 51288 |
| Destination IP | 127.0.0.1 |
| Destination Port | 8080 |
| Protocol | TCP/HTTP |
| Sysmon Event ID | 3 |
| Event Record ID | 82848 |
| HTTP Response | 200 OK |

## 4. Investigation Process

1. Established a baseline of observed network connections and destination ports.
2. Monitored DNS queries using Sysmon Event ID 22.
3. Correlated process creation, DNS queries, and network connections using Process GUID values.
4. Created a Splunk detection rule for selected processes communicating over TCP ports other than 80 and 443.
5. Generated authorized network traffic using PowerShell and a local HTTP server.
6. Validated the Splunk alert.
7. Captured and analyzed network traffic using Wireshark.
8. Correlated packet capture evidence with Sysmon records in Splunk.

## 5. Root Cause and Classification

The investigated network activity resulted from an authorized home lab simulation. Wireshark confirmed a successful TCP handshake, HTTP request, HTTP 200 response, and connection termination.

The detection correctly identified activity matching the configured rule. The activity was classified as a benign true positive. No malicious activity was identified in the investigated connection.

## 6. Recommendations

- Continue monitoring unusual destination ports.
- Establish baselines for normal network activity.
- Remove duplicate events during investigations.
- Refine detection rules to reduce unnecessary alerts.
- Use isolated directories when hosting temporary HTTP servers.
- Correlate endpoint and network evidence before determining malicious intent.

## 7. Conclusion

This project demonstrated practical experience in SIEM monitoring, DNS analysis, network traffic investigation, alert development, packet analysis, and evidence correlation.

The investigation was successfully completed, and no incident containment was required.
