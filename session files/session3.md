| Experiment | Scenario |
|---|---|
| E01 | Successful TCP connection |
| E02 | Graceful connection termination |
| E03 | Connection to a closed port |
| E04 | Connection to a locally controlled port configured to silently drop packets |
| E05 | Transfer data over an established TCP connection |
| E06 | Establish multiple simultaneous TCP connections |



-------
**E01**
```
❯ nc -lvnp 1234
Listening on 0.0.0.0 1234
Connection received on 127.0.0.1 47804
```

```
❯ nc -v 127.0.0.1 1234
Connection to 127.0.0.1 1234 port [tcp/*] succeeded!
```

```
❯ tshark -i lo -f "port 1234"
Capturing on 'Loopback: lo'
    1 0.000000000    127.0.0.1 → 127.0.0.1    TCP 74 47804 → 1234 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3447705772 TSecr=0 WS=1024
    2 0.000024989    127.0.0.1 → 127.0.0.1    TCP 74 1234 → 47804 [SYN, ACK] Seq=0 Ack=1 Win=65483 Len=0 MSS=65495 SACK_PERM TSval=256548040 TSecr=3447705772 WS=1024
    3 0.000043615    127.0.0.1 → 127.0.0.1    TCP 66 47804 → 1234 [ACK] Seq=1 Ack=1 Win=65536 Len=0 TSval=3447705772 TSecr=256548040
    4 37.193017708    127.0.0.1 → 127.0.0.1    TCP 66 47804 → 1234 [FIN, ACK] Seq=1 Ack=1 Win=65536 Len=0 TSval=3447742965 TSecr=256548040
    5 37.193213135    127.0.0.1 → 127.0.0.1    TCP 66 1234 → 47804 [FIN, ACK] Seq=1 Ack=2 Win=65536 Len=0 TSval=256585233 TSecr=3447742965
    6 37.193254442    127.0.0.1 → 127.0.0.1    TCP 66 47804 → 1234 [ACK] Seq=2 Ack=2 Win=65536 Len=0 TSval=3447742965 TSecr=256585233
```


ensuring no service is listening on port 1234 
```

ss -tlnp | grep 1234
> no output

```

trying to connect to port 1234 by sending a syn using netcat :
since service is not available thus:
```
tshark -i lo f "port 1234"
capturing on 'Loopback: lo'
    1 0.000000000    127.0.0.1 → 127.0.0.1    TCP 74 41542 → 1234 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=2193970022 TSecr=0 WS=1024
    2 0.000017599    127.0.0.1 → 127.0.0.1    TCP 54 1234 → 41542 [RST, ACK] Seq=1 Ack=1 Win=0 Len=0
```
    
>>attempt connection where packets are silently dropped
>> making the port 9999 drop tcp syn packets :
```
sudo iptables -I INPUT 1 -i lo -p tcp --dport 9999 --syn -j DROP
```

```

❯ tshark -i lo -f "port 9999"


```
Capturing on 'Loopback: lo'
------
    1 0.000000000    127.0.0.1 → 127.0.0.1    TCP 74 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586590395 TSecr=0 WS=1024
    2 1.023222395    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586591419 TSecr=0 WS=1024
    3 2.047332599    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586592443 TSecr=0 WS=1024
    4 3.071336011    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586593467 TSecr=0 WS=1024
    5 4.095238513    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586594491 TSecr=0 WS=1024
    6 5.119257926    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586595515 TSecr=0 WS=1024
    7 7.167234417    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586597563 TSecr=0 WS=1024
    8 11.199237216    127.0.0.1 → 127.0.0.1    TCP 74 [TCP Retransmission] 39304 → 9999 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=3586601595 TSecr=0 WS=1024

Silent drops are making the client send retransmission SYN packets. 
Since there is no RST or any response sent back by the recepient port client will keep sending the SYN till stopped (using netcat )
>>*Interesting consequence*: Even if a server is actively listening on port 9999, new TCP connections will fail because their initial SYN packets are dropped. However, existing established connections can continue exchanging data because their packets don't match  **--syn**
---

**SENDING KNOWN AMOUNT OF DATA OVER TCP**

set up a listener on port 1234:

```
❯ nc -lvnp 1234
Listening on 0.0.0.0 1234
Connection received on 127.0.0.1 48190
```
---
Start capturing packets using tshark on port 1234
```
tshark -i lo -f " port 1234 " -w knwondata.pcapng
```
----
pipe data from /dev/zero stdout to stdin for netcat (512 bytes)
```
head -c 512 /dev/zero | nc -N 127.0.0.1 1234
```
----
Captured packets 
>> ``` wireshark -r knowndata.pcapng ```
```
1	0.000000000	127.0.0.1	127.0.0.1	TCP	74	48190 → 1234 [SYN] Seq=0 Win=65495 Len=0 MSS=65495 SACK_PERM TSval=216775477 TSecr=0 WS=1024
2	0.000028778	127.0.0.1	127.0.0.1	TCP	74	1234 → 48190 [SYN, ACK] Seq=0 Ack=1 Win=65483 Len=0 MSS=65495 SACK_PERM TSval=1850713911 TSecr=216775477 WS=1024
3	0.000068285	127.0.0.1	127.0.0.1	TCP	66	48190 → 1234 [ACK] Seq=1 Ack=1 Win=65536 Len=0 TSval=216775478 TSecr=1850713911
4	0.002184355	127.0.0.1	127.0.0.1	TCP	578	48190 → 1234 [PSH, ACK] Seq=1 Ack=1 Win=65536 Len=512 TSval=216775480 TSecr=1850713911
5	0.002204318	127.0.0.1	127.0.0.1	TCP	66	1234 → 48190 [ACK] Seq=1 Ack=513 Win=65536 Len=0 TSval=1850713914 TSecr=216775480
6	0.002752243	127.0.0.1	127.0.0.1	TCP	66	48190 → 1234 [FIN, ACK] Seq=513 Ack=1 Win=65536 Len=0 TSval=216775480 TSecr=1850713914
7	0.002797103	127.0.0.1	127.0.0.1	TCP	66	1234 → 48190 [FIN, ACK] Seq=1 Ack=514 Win=65536 Len=0 TSval=1850713914 TSecr=216775480
8	0.002821861	127.0.0.1	127.0.0.1	TCP	66	48190 → 1234 [ACK] Seq=514 Ack=2 Win=65536 Len=0 TSval=216775480 TSecr=1850713914
```
---
*PACKETWISE  ANALYSIS*
```
Total packets captured = 8

PACKET 1 :
sender/client opens a random port *48190* 
```
