# Telnet-vs-SSH-Security-Analysis
Comparative Security Analysis of Telnet and SSH using Wireshark
# Comparative Security Analysis of Telnet and SSH

## Objective
To demonstrate why Telnet is insecure and SSH is secure using real-time network traffic capture with Wireshark.

## Tools Used
- Kali Linux
- Telnet
- OpenSSH
- Wireshark

## Methodology
Telnet and SSH sessions were established on a Kali Linux system.
Wireshark was used to capture and analyze network packets.
Captured traffic was inspected using the Follow TCP Stream feature.

## Results
- Telnet transmitted username, password, and commands in plain text.
- SSH traffic was fully encrypted and unreadable.

## Conclusion
Telnet is insecure and vulnerable to sniffing attacks.
SSH provides encrypted communication and is the recommended secure protocol.
