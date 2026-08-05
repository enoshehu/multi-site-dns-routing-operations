# Build and verification notes

This page explains how I approached the lab and what the final evidence proves.

## Choosing the reference

I reviewed several Cisco examples before choosing `Multilevel_DNS`. It already had the pieces needed for a focused multi-site service story: two access networks, three routed hops, a client, a local resolver, a root DNS server, an authoritative DNS server and a remote application server.

I saved a separate project copy at [`../evidence/multi-site-dns-routing-operations.pkt`](../evidence/multi-site-dns-routing-operations.pkt).

## Reading the topology

I used Workspace List to check the device names, models, power states, ports and cable endpoints. The inventory records 10 devices and 9 links, with every listed link endpoint green.

![Audited topology overview](../evidence/topology-audit-summary.png)

The service dependency is:

```text
Client → local resolver → root referral → authoritative answer → application server
```

## DNS recovery procedure

When a name lookup fails, I first compare direct-IP access with name-based access. That tells me whether to start with connectivity and routing or with DNS settings and records.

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

## What I verified

From Client, the gateway (`10.0.0.1`) and local DNS server (`10.0.0.3`) both answered four ping requests. The first name lookup timed out, so I repeated it. The next lookup returned `server.example.com` at `10.4.0.3`, and a name-based ping returned four replies. The Packet Tracer browser then displayed `server.example.com (also known as www.example.com)`.

![Complete device and link inventory](../evidence/complete-inventory-summary.png)

![Saved project workspace](../evidence/topology-workspace-zoom.png)

## Evidence boundary

The `.pkt` started from Cisco's reference example. My documented contribution is the saved project copy, the visible adaptation label, the inventory, the evidence presentation and the DNS recovery documentation.
