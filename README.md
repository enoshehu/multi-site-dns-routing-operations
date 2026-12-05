# Multi-Site DNS and Routing Operations Lab

**Can a client in one office reach a web server in another office by name, when the lookup has to
pass through three DNS servers and three routers?**

Yes. In this Cisco Packet Tracer lab, the client resolved `www.example.com` to `10.4.0.3` through
the full DNS chain and loaded the web page. This README explains how the network is laid out, how
the lookup works, how it was tested, and how to troubleshoot it when a name stops resolving.

![Topology: Site A (client and local resolver), WAN (root DNS) and Site B (authoritative DNS and web server)](evidence/topology-audit-summary.png)

## The network

| Site | Devices | Role |
|---|---|---|
| **Site A: Company LAN** | Client PC, access switch, local DNS resolver, Company router | Where the user sits |
| **WAN** | Internet router, root DNS server | Transit between the sites |
| **Site B: Remote LAN** | Example router, access switch, authoritative DNS server, web server | Where the service lives |

10 devices, 9 links, 2 access networks, 3 routed hops. The full lists are in
[`topology/device-inventory.csv`](topology/device-inventory.csv) and
[`topology/link-inventory.csv`](topology/link-inventory.csv).

## How a name lookup travels

```text
Client ──▶ Local resolver ──▶ Root DNS ("ask example.com's server")
                    └──────▶ Authoritative DNS ("www.example.com = 10.4.0.3")
Client ──▶ HTTP to 10.4.0.3 ──▶ web page
```

The client asks only its local resolver. The resolver asks the root server, which refers it to the
authoritative server for `example.com`, which gives the final answer. Every step crosses routers, so
DNS works only if routing works too.

## How it was tested

From the client:

| Test | Result |
|---|---|
| Ping the gateway `10.0.0.1` | 4/4 replies |
| Ping the local DNS server `10.0.0.3` | 4/4 replies |
| `nslookup www.example.com` | First attempt timed out (cold cache); second returned `server.example.com`, `10.4.0.3` |
| Ping by name | 4/4 replies |
| Browser: `http://www.example.com` | Page loaded: "server.example.com (also known as www.example.com)" |

The first lookup timed out. In Packet Tracer the first request across several hops often does,
while the devices learn each other's hardware (ARP) addresses and the resolver's cache is still
empty. The result is recorded as it happened rather than hidden.

## Troubleshooting: when a name does not resolve

The key question is whether the problem is **the network** or **DNS**. Test the same server by IP
address first:

```text
Name lookup fails
        │
Does the server answer by IP address?
   ┌────┴────┐
  No         Yes
   │          │
Network      DNS problem:
problem:     check the client's DNS server setting,
check links, whether the resolver can reach the root,
gateway,     and the records on the authoritative server
routes
   └────┬─────┘
        │
Fix one thing, repeat the test, record the result
```

The full procedure is in [`docs/build-and-verification.md`](docs/build-and-verification.md).

## What is mine and what is Cisco's

The starting topology is Cisco's `Multilevel_DNS` sample that ships with Packet Tracer. I did not
design the device layout or the base addresses.

My work:
- chose the sample and narrowed the project to one question;
- audited every device, port and cable and recorded them in [`topology/`](topology/);
- labelled the saved project (`ADAPTED AUDIT · SITE A → WAN → SITE B`);
- ran and recorded the tests above;
- wrote the troubleshooting procedure and the [action log](docs/action-log.md), including what did
  not work (Packet Tracer crashed when I tried to edit device endpoints).

## Repository map

| Path | Contents |
|---|---|
| [`multi-site-dns-routing-operations.pkt`](multi-site-dns-routing-operations.pkt) | The Packet Tracer project (open in Packet Tracer 9) |
| [`docs/`](docs/) | Build notes, action log and research sources |
| [`evidence/`](evidence/) | Topology summary, inventory and workspace screenshots |
| [`topology/`](topology/) | Device and link inventories as CSV |

## Sources

DNS roles follow [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and
[RFC 1035](https://www.rfc-editor.org/rfc/rfc1035). `example.com` is a
[reserved documentation domain](https://www.iana.org/help/example-domains). Packet Tracer comes
from the [Cisco Networking Academy](https://www.netacad.com/resources/lab-downloads).
