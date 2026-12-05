# Session 2 — Practical 01: DNS Packet Anatomy

* **Date:** December 4, 2026
* **Estimated Duration:** 25–35 minutes
* **Objective:** Understand DNS by examining actual network traffic rather than relying exclusively on theoretical knowledge.

## Conceptual Questions

### 1. What is the difference between a recursive DNS resolver and an authoritative DNS server?

A recursive DNS resolver acts as a middleman that hunts down an IP address on our behalf, making iterative queries all the way to the authoritative nameserver, which is the absolute source of truth holding the domain's DNS record.

> **Flag:** Minor scope limitation — a recursive resolver resolves any requested DNS record type (e.g., `AAAA`, `MX`, `TXT`, `PTR`), not exclusively IP addresses.

### 2. What is the difference between an A record and an AAAA record?

One record stores a 32-bit IP address, while the other stores a `4 × 32 = 128`-bit IPv6 address.

> **Flag:** Slight ambiguity — the answer refers to the `A` record as storing a "32-bit IP address" without explicitly naming IPv4 (though 32-bit implies IPv4).

### 3. Why does DNS usually use UDP port 53?

DNS uses UDP for lower overhead. If DNS servers ran over TCP by default, the sheer number of sockets and resources allocated for millions of queries would be exhausting.

### 4. Under what circumstances can DNS use TCP port 53?

Either when the truncated flag is set—meaning the message was too long and exceeded the allowed packet size, prompting the use of TCP—or for a DNS zone transfer (`IXFR`), which needs to be performed in the ordered and reliable manner provided by TCP.

> **Flag:** Incomplete — mentions `IXFR` (incremental zone transfer) specifically, omitting `AXFR` (full zone transfer), which also uses TCP.

## Experiments Overview

| Experiment | Activity | Status |
| :--- | :--- | :--- |
| E01 | Resolve an A record | Completed |
| E02 | Resolve an AAAA record | Completed |
| E03 | Resolve an MX record | Completed |
| E04 | Resolve a TXT record | Completed |
| E05 | Query a nonexistent domain using the reserved `.invalid` TLD | Completed |
| E06 | Perform a reverse DNS lookup | Completed |
| E07 | Perform a DNS query explicitly over TCP | Attempted (Flagged) |
| E08 | Repeat the same domain query several times | Completed |

## Experiment Logs & Captured Packets

### E01 — Resolve an A Record

**Commands & Output**

```bash
dig +short A example.com
# 104.20.23.154
# 172.66.147.243
# (Ran at 01:55:06, prior to packet capture start)

dig +short A github.com
# 4.187.247.160
```

**Captured Packets**

```text
1	0.000000000	10.26.140.99	10.26.140.85	DNS	70	Standard query 0x3720 A github.com
2	0.162093006	10.26.140.85	10.26.140.99	DNS	86	Standard query response 0x3720 A github.com A 4.187.247.160
```

### E02 — Resolve an AAAA Record

**Commands & Output**

```bash
dig +short AAAA example.com
# 2606:4700:83b5:72db:f274:4cc:ef6b:ff98
# (Ran at 01:55:27, prior to packet capture start)

dig +short AAAA github.com
# 64:ff9b::4bb:f7a0
```

**Captured Packets**

```text
3	21.654242189	10.26.140.99	10.26.140.85	DNS	70	Standard query 0xa7cd AAAA github.com
4	21.871120847	10.26.140.85	10.26.140.99	DNS	98	Standard query response 0xa7cd AAAA github.com AAAA 64:ff9b::4bb:f7a0
```

### E03 — Resolve an MX Record

**Commands & Output**

```bash
dig +short MX github.com
# 0 github-com.mail.protection.outlook.com.

dig +short MX student.citexams.in
# (No MX record returned; SOA returned in authority section)
```

**Captured Packets**

```text
5	39.663469393	10.26.140.99	10.26.140.85	DNS	70	Standard query 0xd116 MX github.com
6	39.896270892	10.26.140.85	10.26.140.99	DNS	121	Standard query response 0xd116 MX github.com MX 0 github-com.mail.protection.outlook.com
11	80.068569462	10.26.140.99	10.26.140.85	DNS	79	Standard query 0xc103 MX student.citexams.in
12	80.240638909	10.26.140.85	10.26.140.99	DNS	148	Standard query response 0xc103 MX student.citexams.in SOA ns1.dns-parking.com
```

### E04 — Resolve a TXT Record

**Command & Output**

```bash
dig +short TXT example.com
# "_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9"
# "v=spf1 -all"
```

**Captured Packets**

```text
13	119.927689234	10.26.140.99	10.26.140.85	DNS	71	Standard query 0x32fa TXT example.com
14	120.075575793	10.26.140.85	10.26.140.99	DNS	140	Standard query response 0x32fa TXT example.com TXT TXT
```

### E05 — Query a Nonexistent Domain Using the Reserved `.invalid` TLD

**Command & Output**

```bash
dig +trace hoogabooga.invalid
# Step 1: Received root NS list (525 bytes) from 127.0.0.53#53 in 0 ms
# Step 2: Queried m.root-servers.net (2001:dc3::35#53) directly ->
#         NXDOMAIN (No such name) with root SOA (a.root-servers.net.),
#         DNSSEC NSEC proofs (aaa., intuit. -> investments.), and RRSIGs (1046 bytes in 761 ms)
```

**Captured Packets**

```text
7	81.426542432	2001:db8:1::10	2001:dc3::35	DNS	121	Standard query 0x995e A hoogabooga.invalid OPT
8	82.187645790	2001:dc3::35	2001:db8:1::10	DNS	1108	Standard query response 0x995e No such name A hoogabooga.invalid SOA a.root-servers.net RRSIG NSEC aaa RRSIG NSEC investments RRSIG OPT
```

### E06 — Perform a Reverse DNS Lookup

**Initial Attempt (Flagged)**

```bash
dig -x +short 8.8.8.8  # should retrieve their PTR records
# Query 1: +short.in-addr.arpa. IN PTR -> status: NXDOMAIN (SOA: b.in-addr-servers.arpa.)
# Query 2: 8.8.8.8. IN A -> status: NOERROR (8.8.8.8)
```

```text
65	863.780950881	10.26.140.99	10.26.140.85	DNS	79	Standard query 0xbb3d PTR +short.in-addr.arpa
66	863.911538502	10.26.140.85	10.26.140.99	DNS	147	Standard query response 0xbb3d No such name PTR +short.in-addr.arpa SOA b.in-addr-servers.arpa
67	863.913926850	10.26.140.99	10.26.140.85	DNS	67	Standard query 0x9dd6 A 8.8.8.8
68	863.917442229	10.26.140.85	10.26.140.99	DNS	83	Standard query response 0x9dd6 A 8.8.8.8 A 8.8.8.8
```

> **Flag:** Incorrect command syntax — placing `-x` immediately before `+short` caused `dig` to interpret `+short` as the address to reverse-lookup (`PTR +short.in-addr.arpa` → `NXDOMAIN`) and `8.8.8.8` as a separate standard `A` record query.

**Completed Run (Iterative Trace)**

```bash
dig +trace +short -x 8.8.8.8
# Root NS list from 127.0.0.53 in 0 ms
# PTR dns.google. from server 216.239.32.10 in 80 ms.
```

**Captured Packets**

```text
1	0.000000000	10.22.114.99	192.36.148.17	DNS	103	Standard query 0xc74a PTR 8.8.8.8.in-addr.arpa OPT
2	0.192415057	192.36.148.17	10.22.114.99	DNS	979	Standard query response 0xc74a PTR 8.8.8.8.in-addr.arpa NS d.in-addr-servers.arpa NS b.in-addr-servers.arpa NS f.in-addr-servers.arpa NS a.in-addr-servers.arpa NS c.in-addr-servers.arpa NS e.in-addr-servers.arpa DS DS DS DS RRSIG A 193.0.9.1 A 203.119.86.101 A 200.10.60.53 A 196.216.169.10 A 199.253.183.183 A 199.180.182.53 AAAA 2a13:27c0:30::1 AAAA 2001:dd8:6::101 AAAA 2001:13c7:7010::53 AAAA 2001:43f8:110::10 AAAA 2001:500:87::87 AAAA 2620:37:e000::53 OPT
3	0.198042032	2001:db8:1::10	2001:500:87::87	DNS	139	Standard query 0x8da6 PTR 8.8.8.8.in-addr.arpa OPT
4	2.620500650	2001:500:87::87	2001:db8:1::10	DNS	451	Standard query response 0x8da6 PTR 8.8.8.8.in-addr.arpa NS r.arin.net NS u.arin.net NS x.arin.net NS y.arin.net NS z.arin.net NS arin.authdns.ripe.net DS RRSIG OPT
5	2.625269975	2001:db8:1::10	2001:500:f0::63	DNS	139	Standard query 0x7e5d PTR 8.8.8.8.in-addr.arpa OPT
6	3.026235935	2001:500:f0::63	2001:db8:1::10	DNS	436	Standard query response 0x7e5d PTR 8.8.8.8.in-addr.arpa NS ns3.google.com NS ns4.google.com NS ns1.google.com NS ns2.google.com NSEC 80.8.8.in-addr.arpa RRSIG OPT
7	3.030299698	10.22.114.99	216.239.32.10	DNS	119	Standard query 0x8b67 PTR 8.8.8.8.in-addr.arpa OPT
8	3.109701466	216.239.32.10	10.22.114.99	DNS	115	Standard query response 0x8b67 PTR 8.8.8.8.in-addr.arpa PTR dns.google OPT
```

### E07 — Perform a DNS Query Explicitly Over TCP

**Command & Output**

```bash
dig +tcp student.citexams.com
# Returned NXDOMAIN (No such name) with SOA a.gtld-servers.net
```

**Captured Packets**

```text
1	0.000000000	2001:db8:1::10	2001:db8:1::53	DNS	100	Standard query 0x6b01 A student.citexams.com
2	1.501568813	2001:db8:1::53	2001:db8:1::10	DNS	173	Standard query response 0x6b01 No such name A student.citexams.com SOA a.gtld-servers.net
```

> **Flag:** The captured packet length (`100` bytes = 14 Ethernet + 40 IPv6 + 8 UDP + 38 DNS) indicates that the upstream query to `2001:db8:1::53` went over **UDP**, not TCP. `dig +tcp` likely connected over TCP to the local stub resolver (`127.0.0.53`), which then forwarded the query upstream over UDP. To capture DNS over TCP on the external interface (including the TCP handshake), query an external resolver directly (e.g., `dig +tcp @8.8.8.8 example.com`) or capture on loopback (`lo`).

### E08 — Repeat the Same Domain Query Several Times

**Command & Output**

```bash
for i in {1..5}; do
    dig github.com &
done
# All 5 concurrent responses returned:
# github.com.  47  IN  A  20.207.73.82  (Query times: 41–46 ms via 127.0.0.53#53)
```

**Captured Packets**

```text
81	1157.916968403	10.26.140.99	10.26.140.85	DNS	70	Standard query 0xe802 A github.com
82	1157.962913323	10.26.140.85	10.26.140.99	DNS	86	Standard query response 0xe802 A github.com A 20.207.73.82
```

> **Flag:** Launching all 5 `dig` commands concurrently in the background (`&`) caused the local stub resolver (`127.0.0.53`) to coalesce them into a single upstream wire transaction (packets 81–82), preventing you from observing TTL decrements or cache-hit response time drops across separate sequential queries.

## Investigation Questions

*Answer these using packet-level evidence.*

### 1. How can you distinguish a DNS query from a response?



### 2. How can you associate a response with its corresponding query?



### 3. Does the DNS transaction ID remain the same across repeated queries?



### 4. Which flags are set in queries and responses? What do they mean?



### 5. What are the Question, Answer, Authority and Additional sections?



### 6. What happens when a requested domain doesn't exist?



### 7. What differences do you observe between DNS over TCP and UDP?



### 8. Does repeatedly querying the same domain produce any observable changes in TTL or response time?



### 9. Which DNS resolver is your system communicating with?



### 10. Can you observe the communication between your recursive resolver and the authoritative nameserver from your workstation?
