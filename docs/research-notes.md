# My research notes

## I chose Packet Tracer from Cisco's official source

I used the Cisco Networking Academy Resource Hub to download Packet Tracer and authenticate the application. I did not use a third-party installer.

Source: [Cisco Networking Academy — Resource Hub](https://www.netacad.com/resources/lab-downloads?courseLang=en-US)

## I used DNS concepts from the primary standards

I used the resolver, root, referral and authoritative-server roles described in the DNS concepts and implementation standards. These roles gave me a clear way to divide the verification path.

Sources: [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034), [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)

## I treated the reserved example domain as lab data

I retained `example.com` because it is reserved for documentation and examples.

Source: [IANA — IANA-managed Reserved Domains](https://www.iana.org/help/example-domains)

## I kept the reference boundary explicit

I used Cisco's `Multilevel_DNS` example as the simulator seed. I did not claim that the supplied device placement, base addresses or initial service configuration were authored by me. My contribution is documented in the action log and evidence package.

![Selected reference topology](../evidence/topology-audit-summary.png)
