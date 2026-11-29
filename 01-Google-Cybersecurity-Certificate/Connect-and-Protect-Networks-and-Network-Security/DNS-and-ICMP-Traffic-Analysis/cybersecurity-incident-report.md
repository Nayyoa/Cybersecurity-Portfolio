# Cybersecurity Incident Report: Network Traffic Analysis

## Part 1: Provide a summary of the problem found in the DNS and ICMP traffic log.

**The UDP protocol reveals that:**

DNS requests sent from the source IP address 192.51.100.15 to the DNS server at 203.0.113.2 could not be successfully delivered to UDP port 53.

**This is based on the results of the network analysis, which show that the ICMP response returned the error message:**

"udp port 53 unreachable." This error occurred three times, indicating a persistent issue with DNS communication.

**The port noted in the error message is used for:**

Port 53 is used by the Domain Name System (DNS) to resolve domain names into IP addresses.

**The most likely issue is:**

The DNS service is unavailable or is not listening on UDP port 53. As a result, the browser cannot resolve the domain name www.yummyrecipesforme.com into an IP address and cannot establish an HTTPS connection to the website.

## Part 2: Explain your analysis of the data and provide at least one cause of the incident.

**Time incident occurred:**

The first recorded DNS request occurred at 13:24:32.192571 (1:24 p.m.).

**Explain how the IT team became aware of the incident:**

Several customers reported that they were unable to access www.yummyrecipesforme.com and received a "destination port unreachable" error.

**Explain the actions taken by the IT department to investigate the incident:**

The cybersecurity analyst attempted to access the website and encountered the same error. The analyst then used tcpdump to capture and analyze network traffic while attempting to access the website again.

**Note key findings of the IT department's investigation:**

- DNS queries were sent using UDP to port 53 of the DNS server at 203.0.113.2.
- The DNS server returned ICMP destination unreachable messages.
- The error message "udp port 53 unreachable" appeared three times.
- The browser was unable to resolve the website's domain name, preventing access to the website.

**Note a likely cause of the incident:**

The DNS service may have stopped running or crashed, leaving no service listening on UDP port 53. A firewall configuration rejecting DNS traffic is another possible cause.

**Current status:**

The incident has been reported to the direct supervisor and is currently being investigated by the security engineering team.

**Recommended next steps:**

- Verify that the DNS service is running and listening on UDP port 53.
- Review DNS server logs and firewall configurations.
- Restart the DNS service if it has stopped.
- Test DNS resolution and website accessibility to confirm that the issue has been resolved.
