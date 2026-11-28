# Growth Plan

**Middle Georgia, Central Alabama, and North Florida AREDN islands**

| | |
|---|---|
| Status | Draft |
| Date | 28 November 2026 |
| Constraint | Non-line-of-sight. Radio links between sites are the exception. |
| Related | [Statement-of-Need.md](Statement-of-Need.md) |

## 1. How an island grows

A new site joins by tunnel. A radio link is only for nodes that already share a clear path, usually the same mast, roof, or campus.

Each staffed place is a small bubble: the radios and laptops at that building, tied with Device-to-Device or a short shot someone has already proven. The island is those bubbles connected by WireGuard to that island’s gateway. Middle Georgia, Central Alabama, and North Florida connect the same way, gateway to gateway.

An operator who cannot see any other node still belongs on the island. An indoor router at home, the club, a shelter, or the EOC tunnels to the gateway and serves the phones and laptops on that LAN. When the Internet is down, that building keeps its own chat, forms, and files. It sees the other buildings again when a path to the gateway returns.

## 2. Shared rules

- One gateway per island on hardware that can host the tunnels (a multiport AREDN router), with NTP at boot, a UPS, and a second WAN.
- Current AREDN firmware and WireGuard. Legacy vtund stays unused.
- One station kit: a known-good indoor node, the flash steps, and the tunnel settings for that island’s gateway.
- The same local services at each staffed site (chat, forms, a file drop, a situation page).
- One shared map of tunnel sites. A site that is down for a month comes off the growth count.
- RF or Device-to-Device only after a path check shows line of sight. A 900 MHz hop is the option for one short path through foliage. It moves less data and has fewer hardware choices, so it covers that hop, not a county.

## 3. Where new sites go

Add a site when someone there will host a tunnel client and keep it powered. Priority order at each island: club station, then the EOC or shelter the group would staff in a hurricane, then operators at home.

Towns along the seams join the same way, the week a host exists. They do not wait on a radio path.

| Island | Staff first | Add when a host exists |
|---|---|---|
| Middle Georgia | Macon and Warner Robins club, then a county EOC or shelter | Columbus; Perry; Albany |
| Central Alabama | Montgomery club and the served agency operators already support | Auburn–Opelika; Tuskegee; Phenix City; Troy; Dothan |
| North Florida | Tallahassee club and a staffed shelter or the state EOC | Thomasville; Quincy; Marianna |

Columbus / Phenix City, Dothan, and Thomasville or Albany are where the states meet. Each of those towns is another tunnel site on its home island’s gateway.

## 4. How a site is added

1. A host at that site agrees to power and access.
2. Flash the station-kit node and bring up its WireGuard client to the island gateway.
3. Confirm chat and a small file transfer to the gateway.
4. Put the local services on that site and confirm they still work with the WAN unplugged.
5. Put the site on the shared map.
6. If two nodes at that site, or a nearby tower, have a checked line of sight, add the radio or Device-to-Device link and let those nodes share the one tunnel.

## 5. Twelve-month sequence

**Months 1–2.** Name the gateway, the WAN, whether it can listen on UDP 5525, and the backup power. Publish the station kit. Stand up the local services on the gateway site. Bring up the inter-island tunnels in the statement of need (hub first if only one site can listen).

**Months 3–6.** Place a kit at the club and at one staffed shelter or EOC in each state. Run one evening at each of those buildings with the WAN unplugged.

**Months 6–9.** Add home stations and the first seam town that has a host (Columbus, Dothan, or Thomasville). Each new site is a tunnel client.

**Months 9–12.** One joint drill across the three gateways: each island sends a situation message and a small file, then repeats it from a staffed site with the primary ISP disconnected. Add the next site where the drill showed a hole.

If the gateway or the small radios struggle with routing load, add a second tunnel server on that island. Tens of tunnel sites is a normal mesh. A Cloud Mesh supernode stays out of scope, as in the statement of need.

## 6. What to count

- Tunnel sites that stay up.
- Staffed locations that still pass chat and a small file with the WAN unplugged.
- Operators who have brought up a node from the kit.
- A live tunnel to the other two islands.

A radio shot is recorded only after a path check succeeds. It is not the measure of growth.
