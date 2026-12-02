# Network Capture Analysis: `session1_capture.pcapng`

This report summarizes the packet capture data extracted using `tshark`, including protocol distribution, active IPv4 endpoints, and top IPv4 conversations.

---

## 1. Protocol Hierarchy Statistics

**Command Executed:**
```bash
tshark -r session1_capture.pcapng -q -z io,phs
```

**Hierarchy Breakdown:**
```text
frame                                    frames:108 bytes:18956
  eth                                    frames:108 bytes:18956
    ip                                   frames:41 bytes:11558
      tcp                                frames:33 bytes:9310
        tls                              frames:15 bytes:6916
      udp                                frames:8 bytes:2248
        ntp                              frames:8 bytes:2248
    ipv6                                 frames:61 bytes:7146
      tcp                                frames:57 bytes:5874
        tls                              frames:36 bytes:4032
      udp                                frames:4 bytes:1272
        ntp                              frames:4 bytes:1272
    arp                                  frames:6 bytes:252
```

### Summary Table
| Protocol | Layer | Frames | Total Bytes |
| :--- | :--- | :---: | :---: |
| **Ethernet (`eth`)** | Data Link | 108 | 18,956 |
| **IPv6 (`ipv6`)** | Network | 61 | 7,146 |
| **IPv4 (`ip`)** | Network | 41 | 11,558 |
| **ARP (`arp`)** | Network | 6 | 252 |
| **TCP (`tcp`)** | Transport (IPv4 + IPv6) | 90 | 15,184 |
| **UDP (`udp`)** | Transport (IPv4 + IPv6) | 12 | 3,520 |
| **TLS (`tls`)** | Application (IPv4 + IPv6) | 51 | 10,948 |
| **NTP (`ntp`)** | Application (IPv4 + IPv6) | 12 | 3,520 |

---

## 2. IPv4 Endpoints

**Command Executed:**
```bash
tshark -r session1_capture.pcapng -q -z endpoints,ip
```

| IP Address | Total Packets | Total Bytes | Tx Packets | Tx Bytes | Rx Packets | Rx Bytes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **10.253.24.99** | 41 | 11 kB | 21 | 6,925 | 20 | 4,633 |
| **34.107.243.93** | 26 | 8,692 | 13 | 3,233 | 13 | 5,459 |
| **172.64.155.209** | 7 | 618 | 3 | 276 | 4 | 342 |
| **185.125.190.122** | 4 | 920 | 2 | 460 | 2 | 460 |
| **185.125.190.121** | 2 | 596 | 1 | 298 | 1 | 298 |
| **91.189.91.113** | 2 | 732 | 1 | 366 | 1 | 366 |

---

## 3. Top 5 IPv4 Conversations (by Packet Count)

**Command Executed:**
```bash
tshark -r session1_capture.pcapng -q -z conv,ip
```

| Endpoint A | Endpoint B | Frames (`<-`) | Bytes (`<-`) | Frames (`->`) | Bytes (`->`) | Total Frames | Total Bytes | Relative Start (s) | Duration (s) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **10.253.24.99** | **34.107.243.93** | 13 | 3,233 | 13 | 5,459 | **26** | 8,692 | 0.000000000 | 92.5050 |
| **10.253.24.99** | **172.64.155.209** | 3 | 276 | 4 | 342 | **7** | 618 | 33.071700852 | 59.4333 |
| **10.253.24.99** | **185.125.190.122** | 2 | 460 | 2 | 460 | **4** | 920 | 46.640448273 | 64.7065 |
| **10.253.24.99** | **185.125.190.121** | 1 | 298 | 1 | 298 | **2** | 596 | 31.364032286 | 0.3167 |
| **10.253.24.99** | **91.189.91.113** | 1 | 366 | 1 | 366 | **2** | 732 | 81.635380058 | 0.6427 |

---

## 4. What proportion of traffic is IPV6 vsersus IPV4?

```
no. of IPV4 packets = 41
no. of IPV6 packets = 61
Total no. of packets = 108
ipv4 = 41/108 * 100 -> 37.962 %
ipv6 = 61/108 * 100  -> 56.48 %
```

## 5. Is DNS visible? Which DNS server are involved?

![screenshot](../.images/zerodnspackets.png)


## 6. What does the traffic to multicast or broadcast addresses represent?

```
captured traffic to broadcast address: (captured after a while/diff ip)

861	6.047842068	10.10.1.57	10.255.255.255	UDP	594	55229 → 3490 Len=552
538	3.996313307	10.10.1.9	10.255.255.255	UDP	594	57805 → 3490 Len=552

```
## 7. Are there TCP retransmissions ?

```
YES

5	0.283605136	10.253.24.99	34.107.243.93	TCP	1244	[TCP Retransmission] 53964 → 443 [PSH, ACK] Seq=1289 Ack=1 Win=64512 Len=1178 TSval=230119213 TSecr=2038509328

```
## 8. Which protocols dominate the capture, and why ?

<p>Capture was dominated with TCP and TLS protocols as modern web connection use tls which wraps tcp inside </p>
<p>multiple packets for handshake , retransmissions packets etc also contributes to tcp dominance. Dominance can also be because of cached dns of os and the browser(that is a hypothesis)</p>
