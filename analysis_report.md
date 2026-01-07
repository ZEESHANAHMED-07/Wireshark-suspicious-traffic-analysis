# Network Traffic Analysis Report – Suspicious Traffic Using Wireshark

## Introduction

Network traffic analysis is a fundamental activity in cybersecurity that involves capturing, inspecting, and interpreting network packets to understand communication behavior and detect anomalies. This report documents the analysis of potentially suspicious network traffic observed using Wireshark.

The analysis was conducted on live traffic generated through normal system usage and controlled testing. No malicious activity was intentionally performed as part of this project.

---

## Packet Capturing

Packet capturing is the process of intercepting and recording network packets as they travel across a network interface. It allows analysts to inspect packet headers, protocol flags, and communication patterns.

In this project, Wireshark was used to capture packets from an active Wi-Fi interface. The captured data was then filtered and analyzed to identify patterns of interest.

---

## Why Wireshark Is Used

Wireshark is a widely used network protocol analyzer that enables deep inspection of hundreds of protocols. It is commonly used by network administrators and cybersecurity professionals for:

- Network troubleshooting
- Protocol analysis
- Performance monitoring
- Security investigations

Wireshark provides powerful display filters and detailed packet-level visibility, making it an essential tool for defensive security analysis.

---

## Observed Protocols

### ICMP (Internet Control Message Protocol)

ICMP traffic was observed in the form of echo request and echo reply packets generated using the `ping` command.

**Key observations:**
- Continuous ICMP echo requests and replies
- Successful round-trip communication with no packet loss
- Incrementing sequence numbers indicating sustained activity

Sustained ICMP traffic may indicate aggressive connectivity testing, misconfiguration, or behavior that requires monitoring.

---

### TCP (Transmission Control Protocol)

TCP traffic analysis revealed retransmissions and repeated connection attempts.

**Key observations:**
- TCP retransmissions and spurious retransmissions
- Retransmitted SYN, PSH, and FIN packets
- Traffic observed on common service ports such as 80 and 443

TCP retransmissions may occur due to packet loss, congestion, or unstable network conditions and are important indicators during traffic analysis.

---

### SYN Scan–Like Behavior

TCP packets with the SYN flag set and no corresponding ACK flag were identified using display filters.

**Key observations:**
- Multiple SYN packets without completed handshakes
- Repeated connection attempts from the same source
- SYN packets targeting different destination ports

Such patterns may be indicative of SYN scanning behavior or repeated failed connection attempts and are commonly reviewed during security monitoring.

---

## Insights Gained

Through this analysis, several important insights were obtained:

- Not all suspicious-looking traffic is malicious, but it warrants investigation
- Protocol-level analysis helps identify abnormal communication patterns
- Display filters are essential for isolating relevant traffic
- Ethical and defensive analysis is critical in cybersecurity practice

---

## Conclusion

This project demonstrates practical network traffic analysis using Wireshark to identify and interpret potentially suspicious behavior. The findings highlight how ICMP, TCP retransmissions, and SYN-only packets can provide valuable insight into network activity.

The analysis reflects real-world defensive security techniques used in network monitoring and SOC environments and reinforces the importance of packet-level visibility in cybersecurity operations.

---

## Disclaimer

All traffic analyzed in this report was captured ethically in a controlled environment and is intended solely for educational and defensive cybersecurity purposes.
