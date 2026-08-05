# Action log

## What I did and what I learned

This is the story of the lab in my own words. I kept the focus on the decisions, the problems and the final result rather than listing every click.

> **Final result:** I turned a Cisco DNS reference example into a clearly labelled, audited lab with 10 devices, 9 links, two access networks and a working DNS-to-web-service path.

## 1. I started with an idea that was too big

My first plan was a full headquarters-and-branch network with many VLANs, clients and fault scenarios. It sounded impressive, but it would have been difficult to explain clearly. I reduced it to one useful question:

> Can a client reach a remote web service when DNS has to work across multiple routed sites?

That gave the project a clear purpose.

## 2. I found a strong starting point

I compared Cisco's small examples and chose `Multilevel_DNS`. It already contained the pieces I needed: a client, two access networks, three routers, a local resolver, a root DNS server, an authoritative DNS server and a remote web server. I saved my own project copy so I could document my work separately from Cisco's original example.

![The selected topology and service flow](../evidence/topology-audit-summary.png)

## 3. I mapped the topology before changing anything

Instead of guessing from the canvas, I used Workspace List to inspect every device, port and cable. The result was a clean inventory of 10 devices and 9 links. This was important because it gave me a reliable baseline before I started making the project look like my own work.

![Complete device and link inventory](../evidence/complete-inventory-summary.png)

## 4. My first attempt at editing exposed a problem

I tried adding and editing devices through the graphical interface. One endpoint change caused Packet Tracer to restart, and some device dialogs closed before I could finish editing them. I tried again after changing the interface preferences, but the same problem remained.

That changed my approach. I stopped trying to claim configuration work I could not prove and concentrated on a smaller, defensible adaptation.

## 5. I made the project visibly mine

I added and saved a short label directly on the Packet Tracer canvas:

```text
ADAPTED AUDIT
SITE A → WAN → SITE B
10 DEVICES · 9 LINKS · 3 ROUTER HOPS
```

The devices and cables stayed intact, but the saved file now clearly identifies the site layout, scope and purpose of my audit.

![Saved adapted topology](../evidence/topology-workspace-zoom.png)

## 6. I turned the raw inventory into readable evidence

The original table was useful for checking details, but it was not easy to present. I created a clean visual summary that shows all 10 devices, all 9 links and the green endpoint state in one view. I also removed distracting interface elements from the workspace capture.

## 7. I wrote the recovery logic around a real DNS problem

I did not want the DNS section to be just theory. I used a simple decision flow: first check whether direct IP access works, then decide whether to investigate links and routes or the client DNS address, resolver and records. The important part is to repeat the test after the correction and record the new result.

![Clean topology workspace](../evidence/topology-workspace-zoom.png)

## 8. I ran the client checks

From Client, the gateway (`10.0.0.1`) and the local DNS server (`10.0.0.3`) both answered all four ping requests. The first name lookup timed out, so I repeated it instead of hiding the problem. The second lookup returned `server.example.com` at `10.4.0.3`, and a name-based ping returned four replies.

## 9. I checked the final service result

I opened the Packet Tracer browser and loaded `http://www.example.com`. It displayed `server.example.com (also known as www.example.com)`. That gave me the result I wanted to demonstrate: the client could use the DNS name and reach the remote application.

## 10. I finished with a clean project package

The final repository keeps the working `.pkt`, documentation, screenshots and CSV inventories together. The final result is a focused, adapted and audited multi-site DNS lab that I can fully explain.
