# Incident Report Analysis DoS Attack

## Summary

The organization experienced a Denial of Service (DoS) attack that disrupted its internal network for two hours. A malicious actor flooded the network with Internet Control Message Protocol (ICMP) packets through an improperly configured firewall, overwhelming network resources and preventing legitimate traffic from accessing network services.

The incident management team responded by blocking incoming ICMP traffic, temporarily disabling non-critical network services, and restoring critical services.

Following the investigation, the cybersecurity team implemented additional firewall rules, source IP address verification, network monitoring software, and an intrusion detection and prevention system (IDS/IPS) to reduce the risk of similar attacks.

## Identify

The cybersecurity team identified the incident as an ICMP flood DoS attack targeting the availability of the organization's internal network.

The primary vulnerability was an improperly configured firewall that allowed excessive incoming ICMP traffic without adequate filtering or rate limiting.

The attack affected internal network infrastructure, network services, and business operations that depended on network connectivity.

The organization should conduct regular security audits, maintain an inventory of critical network assets, and review firewall configurations to identify vulnerabilities and assess potential risks.

## Protect

To protect the network against future attacks, the cybersecurity team implemented the following security controls:

- Firewall rules to limit the rate of incoming ICMP packets.
- Source IP address verification to identify and filter spoofed traffic.
- Network monitoring software to identify abnormal traffic patterns.
- An IDS/IPS to detect and filter suspicious network traffic.

The organization should also regularly review firewall configurations, establish secure configuration baselines, implement network segmentation, and maintain documented network security procedures.

These measures will reduce the attack surface and improve the organization's resilience against future network-based attacks.

## Detect

The cybersecurity team should continuously monitor network traffic to identify unusual activity, including sudden increases in ICMP traffic, suspicious source IP addresses, and abnormal network resource consumption.

A SIEM solution can be used to centralize and correlate firewall, IDS/IPS, and network device logs. Automated alerts should notify security analysts when abnormal traffic patterns or predefined thresholds are detected.

Regular analysis of network traffic, application activity, and user access logs will also help identify unauthorized access and other potential security incidents.

## Respond

The organization should establish a documented incident response playbook for DoS attacks.

In the event of a similar incident, the incident response team should:

1. Validate security alerts and determine the scope and severity of the attack.
2. Contain the incident by filtering or rate-limiting malicious traffic.
3. Temporarily disable non-critical services if necessary to preserve network resources.
4. Collect and analyze firewall logs, IDS/IPS alerts, and network packet captures to investigate the incident.
5. Notify relevant stakeholders and communicate the status of the incident.
6. Update security configurations and response procedures based on the investigation findings.

A post-incident review should be conducted to identify weaknesses in the response process and improve future incident handling.

## Recover

The organization should establish a recovery plan that prioritizes the restoration of critical network services and business operations.

Once malicious traffic has been mitigated, the recovery team should:

- Verify that network traffic has returned to normal levels.
- Confirm that firewall rules and IDS/IPS configurations are functioning correctly.
- Restore critical network services before gradually restoring non-critical services.
- Test network connectivity, service availability, and system performance.
- Continue monitoring the network for recurring malicious activity.
- Inform stakeholders when normal operations have been restored.

The organization should regularly test and update its recovery procedures to minimize downtime and improve resilience against future incidents.

## Reflections / Notes

This incident demonstrates the importance of secure firewall configurations, continuous network monitoring, and effective incident response planning.

Applying the NIST Cybersecurity Framework provides a structured approach to identifying security weaknesses, implementing preventive controls, detecting threats, responding to incidents, and restoring normal business operations.
