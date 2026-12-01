# Multi-Site DNS and Routing Operations Lab

**Cisco Packet Tracer 9**
**10 devices · 9 links · 2 access networks · 3 routed hops**

This lab answers one practical question: how does a client reach a web service at a remote site when the name has to be resolved through a local resolver, a root server and an authoritative server?

It starts from Cisco's `Multilevel_DNS` sample topology. My work is the audit and documentation around it: a full device and link inventory, verification of the resolution path and the HTTP result, and a troubleshooting procedure for name-resolution failures.

## Adaptation shown in the project

The saved `.pkt` contains this label above the topology:

```text
ADAPTED AUDIT
SITE A → WAN → SITE B
10 DEVICES · 9 LINKS · 3 ROUTER HOPS
```

![Adapted topology overview](evidence/topology-audit-summary.png)

![Saved project workspace](evidence/topology-workspace-zoom.png)

## Project at a glance

| Area     | What is included                                                                          |
| -------- | ----------------------------------------------------------------------------------------- |
| Site A   | Client, access switch, local DNS resolver and Company router                              |
| WAN      | Internet router, Root DNS service and routed transit                                      |
| Site B   | Example router, access switch, authoritative DNS and web server                           |
| Evidence | Complete device/link inventory, topology visuals, verification summary and browser result |

## Verified scope

The project contains all 10 powered devices and all 9 links with green endpoints. The main service dependency is:

```text
Client → Local resolver → Root referral → Authoritative answer → HTTP server
```

The name-based test returned `server.example.com` at `10.4.0.3`, and the Packet Tracer browser displayed the expected server page.

![Complete device and link inventory](evidence/complete-inventory-summary.png)

## DNS recovery flow

```text
Name lookup fails
        │
Does direct IP work?
   ┌────┴────┐
  No         Yes
   │          │
Check links, Check DNS address,
gateway and  resolver and records
routes
   └────┬─────┘
        │
Repeat test and record result
```

## Repository map

- [`multi-site-dns-routing-operations.pkt`](multi-site-dns-routing-operations.pkt) — working Packet Tracer file
- [`docs/`](docs/) — student notes, build record and recovery procedure
- [`evidence/`](evidence/) — screenshots and visual evidence
- [`topology/`](topology/) — device and link inventories
