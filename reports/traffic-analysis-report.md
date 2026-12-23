\# Task 5: Wireshark Traffic Capture and Analysis



\## 1. Objective

Capture and analyze network traffic using Wireshark to identify protocols and understand network communication.



\## 2. Environment

\- Operating System: Kali Linux

\- Capture Tool: Wireshark 4.6.6

\- Network Interface: eth0

\- Kali IP Address: 192.168.201.129

\- Capture Format: PCAPNG



\## 3. Capture Summary



| Parameter | Result |

|---|---|

| Total packets | 77 |

| Capture duration | 56.69 seconds |

| File size | 16 KB |

| Encapsulation | Ethernet |

| Interface | eth0 |



\## 4. Traffic Generation

The following activities generated network traffic:

\- ICMP ping test to example.com.

\- HTTPS request using curl.

\- DNS queries generated during domain resolution.



The ping test transmitted five packets and received all five, with 0% packet loss.



The HTTPS request returned HTTP/2 status 200.



\## 5. Protocol Analysis



The protocol hierarchy identified the following:



| Protocol | Frames |

|---|---:|

| Ethernet | 77 |

| IPv4 | 59 |

| ARP | 17 |

| UDP | 14 |

| DNS | 10 |

| ICMP | 10 |

| TCP | 35 |

| TLS | 12 |

| NTP | 4 |

| IPv6 | 1 |

| ICMPv6 | 1 |



Note: Protocol hierarchy counts represent different protocol layers and should not be added together.



\## 6. DNS Analysis

\- DNS client: 192.168.201.129

\- DNS server: 192.168.201.2

\- Domain queried: example.com

\- Query types: A, AAAA and PTR.

\- A records returned: 104.20.23.154 and 172.66.147.243.

\- An IPv6 AAAA response was also observed.

\- One PTR lookup returned No such name.



\## 7. TCP and TLS Analysis

A TCP connection was established between:

\- Client: 192.168.201.129

\- Server: 172.66.147.243

\- Destination port: 443



The capture showed:

\- TCP three-way handshake.

\- TLS Client Hello with SNI example.com.

\- TLS 1.3 Server Hello.

\- Encrypted application data exchange.

\- TCP connection termination using FIN/ACK.



\## 8. ICMP Analysis

The ping test to example.com was successful:

\- Packets transmitted: 5

\- Packets received: 5

\- Packet loss: 0%



\## 9. Wireshark Display Filters Used

\- `dns` — DNS traffic.

\- `tcp` — TCP traffic.

\- `tls` — TLS traffic.

\- `tcp || tls` — TCP and TLS traffic.

\- `icmp` — ICMP traffic.



\## 10. Conclusion

The packet capture successfully recorded and analyzed network traffic on the Kali Linux eth0 interface. DNS resolution, TCP communication, TLS encryption, ICMP connectivity, ARP and NTP traffic were observed.



The exercise demonstrated how Wireshark can capture packets, filter protocols and inspect network communication.



\## 11. Evidence

Screenshots are retained in the Windows host Gallery. The original capture is saved in the Kali Linux project directory as `network-traffic.pcapng`.




