# Session 2 — Practical 01: DNS Packet Anatomy

- **Date:** December 4, 2026
- **Estimated Duration:** 25–35 minutes
- **Objective:** Understand DNS by examining actual network traffic rather than relying exclusively on theoretical knowledge.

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
| E05 | Query a nonexistent domain using the reserved `.invalid` TLD | Pending |
| E06 | Perform a reverse DNS lookup | Attempted (Flagged) |
| E07 | Perform a DNS query explicitly over TCP | Pending |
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

```

**Captured Packets**

```text

```

### E06 — Perform a Reverse DNS Lookup

**Command & Output**

```bash
dig -x +short 8.8.8.8  # should retrieve their PTR records
# Query 1: +short.in-addr.arpa. IN PTR -> status: NXDOMAIN (SOA: b.in-addr-servers.arpa.)
# Query 2: 8.8.8.8. IN A -> status: NOERROR (8.8.8.8)
```

**Captured Packets**

```text
65	863.780950881	10.26.140.99	10.26.140.85	DNS	79	Standard query 0xbb3d PTR +short.in-addr.arpa
66	863.911538502	10.26.140.85	10.26.140.99	DNS	147	Standard query response 0xbb3d No such name PTR +short.in-addr.arpa SOA b.in-addr-servers.arpa
67	863.913926850	10.26.140.99	10.26.140.85	DNS	67	Standard query 0x9dd6 A 8.8.8.8
68	863.917442229	10.26.140.85	10.26.140.99	DNS	83	Standard query response 0x9dd6 A 8.8.8.8 A 8.8.8.8
```

> **Flag:** Incorrect command syntax — placing `-x` immediately before `+short` caused `dig` to interpret `+short` as the address to reverse-lookup (`PTR +short.in-addr.arpa` → `NXDOMAIN`) and `8.8.8.8` as a separate standard `A` record query, so no actual PTR lookup for `8.8.8.8` occurred.

### E07 — Perform a DNS Query Explicitly Over TCP

**Command & Output**

```bash

```

**Captured Packets**

```text

```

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


