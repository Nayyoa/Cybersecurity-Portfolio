
# DNS and ICMP Network Traffic Analysis

## Project Overview

This project is part of Course 3 **Connect and Protect: Networks and Network Security** of the Google Cybersecurity Professional Certificate.

The objective is to investigate a network incident affecting website accessibility by analyzing DNS, UDP, and ICMP traffic captured using tcpdump.

## Scenario

A company providing IT services received multiple customer reports regarding an inaccessible client website, `www.yummyrecipesforme.com`.

Customers encountered a "destination port unreachable" error when attempting to access the website.

As a cybersecurity analyst, the task was to investigate the network traffic, identify the affected protocol and service, determine a potential root cause, and document the findings in a cybersecurity incident report.

## Objectives

- Analyze network traffic captured using tcpdump.
- Identify affected network protocols and services.
- Interpret DNS queries and ICMP error messages.
- Identify the potential root cause of a network incident.
- Recommend troubleshooting and remediation actions.
- Document findings in a structured incident report.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| tcpdump | Network packet capture and analysis |
| DNS | Domain name resolution |
| UDP | Transport of DNS queries |
| ICMP | Network error reporting |
| HTTPS | Secure web communication |

## Investigation Methodology

1. Review the reported website accessibility issue.
2. Analyze the captured network traffic.
3. Identify source and destination IP addresses.
4. Examine DNS queries and destination ports.
5. Interpret ICMP error messages.
6. Identify potential causes of the incident.
7. Document findings and recommend remediation steps.

## Network Traffic Analysis

| Parameter | Finding |
|---|---|
| Source IP address | 192.51.100.15 |
| DNS server IP address | 203.0.113.2 |
| Destination port | 53 |
| Transport protocol | UDP |
| Affected service | DNS |
| Error-reporting protocol | ICMP |
| Error message | udp port 53 unreachable |
| Failed attempts | 3 |
| First recorded timestamp | 13:24:32.192571 |
| Security impact | Availability |

## Key Findings

- DNS queries were sent to UDP port 53.
- The DNS server returned ICMP Destination Unreachable messages.
- Three consecutive DNS requests failed.
- The browser could not resolve the website's domain name.
- The DNS resolution failure prevented the browser from establishing an HTTPS connection to the website.

## Suspected Root Cause

The DNS service may have stopped running or may not have been listening on UDP port 53.

A firewall configuration rejecting DNS traffic is another possible cause.

The exact root cause remains unconfirmed and requires further investigation.

## Recommended Remediation

- Verify DNS service availability.
- Check whether the DNS server is listening on UDP port 53.
- Review firewall rules and DNS server logs.
- Restart the DNS service if necessary.
- Validate DNS resolution and website accessibility.

## Project Deliverables

- [Cybersecurity Incident Report](./cybersecurity-incident-report.md)

## Skills Demonstrated

- Network traffic analysis
- Packet inspection
- TCP/IP networking
- DNS troubleshooting
- ICMP error interpretation
- Network incident investigation
- Root cause analysis
- Security incident reporting
