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
