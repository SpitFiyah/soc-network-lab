**Q1 — Fundamentals
Jab browser kisi website se TCP connection establish karta hai, toh SYN, SYN-ACK aur ACK ko primarily kaun handle karta hai?
**
```
A. Browser
>>B. Linux kernel
C. Network card
D. DNS resolver
```

**Q2 — Reasoning
Suppose Firefox aur curl simultaneously ek hi server ke port 443 se connected hain.
Kernel ko kaise pata chalega ki incoming TCP data Firefox ko deliver karna hai ya curl ko?
**
---
```
ANS:- TCP DEMULTIPLICATION INVOLVES TCP 4 TUPLE = (SOURCE IP, SOURCE PORT
                                                  DESTINATION IP , DEST. PORT 
                                                   )
```
Though the destination ip and port , source ip  might be same but source port would be unique for firefox and curl. Unique tuples help 
in tcp de multipliction.
```
Q3 — Scenario
**Tumhare Linux system par firewall incoming TCP port 8080 ko drop kar raha hai.
Ek incoming packet Wireshark mein visible hai, lekin port 8080 par running application ko receive nahi hua.
Kya aisa possible hai? Agar haan, toh kyun?**
```
Yes, Since Wireshark works at network interface layer , tou before packets reach Kernel wireshark can capture the packets  , thus making the scenario possible where
packet is visible in wireshark and firewall at kernel level dropping the same packet and not then reaching the application it was destined for```
>>  CORRECTION: Wireshark does not capture packets before they reach the kernel.
It uses kernel-level packet capture mechanisms (such as AF_PACKET on Linux)
to obtain packet copies before certain Netfilter hooks process them.
Therefore, a packet may be visible in Wireshark even if it is subsequently
dropped by the firewall and never delivered to the destination application.

Key takeaway: Packet captured ≠ Packet accepted by the firewall.
---

**Q4 — **Critical thinking
Agar iptables ek user-space utility hai, toh command execute hone aur terminate hone ke baad bhi firewall rules kaise kaam karte rehte hain?**
**
```
iptables makes sys calls to the kernel to update its firewall rules , after the exceution & termination of iptables utility kernel makes sure that that the rules are enforced. 
```
>> Iptables utility does not make the firewall changes directly  , enforcement of firewall rules is the responsibility of Kernel.
----

Q1 — Performance
**Suppose ek network card har second 500,000 packets receive kar raha hai.**

**Agar har packet ke liye separate hardware interrupt generate ho, toh system performance par kya impact ho sakta hai? NAPI is situation mein kaise useful hoga?**

```
```

Q2 — Packet metadata
L**inux kernel ne ek packet ko internally mark kiya:
Packet mark = 10**

**Packet ke IP aur TCP headers unchanged hain.
**
**Agar tum doosri machine par Wireshark se packet capture karo, toh kya tumhe Packet mark = 10 visible hoga


Q3 — Troubleshooting
S**uppose tumhare system par:
NIC is receiving packets.
Wireshark is capturing packets.
Application is not receiving packets.**

**Firewall ke alawa aur kaunse possible reasons ho sakte hain?
**
**At least do hypotheses propose karo. Abhi verify karne ke commands nahi chahiye, sirf reasoning.**


Q4 — Reconstruct the packet flow
In components ko correct logical order mein arrange karo, assuming an incoming packet is accepted and delivered to a local TCP application:
A. Application
B. Network driver
C. TCP processing
D. NIC
E. Netfilter and routing
F. Kernel packet representation (sk_buff)
