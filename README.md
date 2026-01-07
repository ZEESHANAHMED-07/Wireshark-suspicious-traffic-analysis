# Network Traffic Analysis – Suspicious Traffic Using Wireshark

## Project Overview

This project focuses on analyzing potentially suspicious network traffic using **Wireshark**. The objective is to observe, filter, and interpret real network packets to identify traffic patterns that may require further investigation in a cybersecurity or SOC (Security Operations Center) environment.

The analysis was conducted on live network traffic generated through normal system activity and controlled testing. No malicious attacks were performed as part of this project.

---

## Tools Used

- Wireshark – Packet capture and protocol analysis  
- Windows Command Prompt – Traffic generation (`ping`)  
- TCP/IP Protocol Suite – ICMP, TCP, DNS  
- Git & GitHub – Version control and documentation  

---

## Methodology

1. Captured live network traffic using Wireshark on an active Wi-Fi interface.
2. Applied protocol-specific display filters to isolate traffic patterns:
   - ICMP traffic
   - TCP retransmissions
   - TCP SYN packets without ACK responses
3. Observed packet details such as:
   - Source and destination IP addresses
   - Protocol behavior
   - Flags, sequence numbers, and retransmissions
4. Documented findings using screenshots and written analysis.

---

## Key Observations

### Continuous ICMP Traffic
- Repeated ICMP echo requests and replies were observed.
- Such patterns may indicate aggressive connectivity testing or misconfiguration.

### TCP Retransmissions
- Multiple retransmitted TCP packets were identified.
- Retransmissions can occur due to packet loss, congestion, or unstable connections.

### SYN Scan–Like Behavior
- Multiple TCP SYN packets without corresponding ACK responses were detected.
- This pattern may be indicative of scanning activity or repeated failed connection attempts.

---

## Learning Outcomes

Through this project, I gained hands-on experience in:

- Capturing and analyzing live network traffic
- Applying Wireshark display filters effectively
- Understanding TCP/IP protocol behavior
- Identifying potentially suspicious traffic patterns
- Writing professional technical documentation

This project reflects real-world defensive security analysis techniques used in network monitoring and SOC operations.

---

## Disclaimer

All traffic analyzed in this project was generated in a controlled and ethical manner. This project is intended strictly for educational and defensive cybersecurity purposes.
