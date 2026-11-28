# Tunneling Strategy

**Montgomery, Warner Robins, and North Florida**

| | |
|---|---|
| Status | Draft |
| Date | 28 November 2026 |
| Related | [Statement-of-Need.md](Statement-of-Need.md), [Growth-Plan.md](Growth-Plan.md) |

## 1. Three gateways

Montgomery, Warner Robins, and North Florida are the three gateways. Every other station is a WireGuard client of its own gateway. A radio link is used only where a path at that site has already been checked.

The North Florida gateway is the station there that can keep a stable Internet connection. Put it in Tallahassee if that is where the operator already is. Local North Florida stations tunnel to that gateway the same way Montgomery stations tunnel to Montgomery and Warner Robins stations tunnel to Warner Robins.

## 2. The three tunnels

Each gateway is the listener for one partner and the client for the other. Any one gateway can be down and the other two stay connected.

| Link | Listening gateway | Client |
|---|---|---|
| Montgomery — Warner Robins | Warner Robins | Montgomery |
| Warner Robins — North Florida | North Florida | Warner Robins |
| North Florida — Montgomery | Montgomery | North Florida |

## 3. Ports

Forward a UDP block on each gateway, not a single port. AREDN starts at port 5525 and uses the next port for each added client. Give the gateway a reserved address on the home router so the forward does not move. Each gateway needs NTP or GPS at boot, or WireGuard will not come up.

| Gateway | Forward | Use |
|---|---|---|
| Warner Robins | UDP 5525–5534 | 5525 for Montgomery, the rest for Warner Robins stations |
| Montgomery | UDP 5525–5534 | 5525 for North Florida, the rest for Montgomery stations |
| North Florida | UDP 5525–5534 | 5525 for Warner Robins, the rest for North Florida stations |

Outbound tunnels need no inbound port. A cellular or satellite backup usually cannot be the listener. Use it so a gateway can still call out. The listening address stays on the connection that has a public address or a real port forward.

## 4. Stations in each city

A station kit is an indoor AREDN router. It opens one tunnel to its own city’s gateway and serves the phones and laptops on that LAN. The club, a shelter, and home stations use the same kit. Two radios that can see each other share one tunnel.

Each gateway site keeps the local copy of chat, forms, and the file drop, so that building still works with the Internet unplugged. Other buildings in the city reappear when their tunnels come back.

If a city’s gateway cannot take connections, point that city’s station kits at whichever of the other two gateways is up. One active tunnel per station. Home nodes do not keep permanent tunnels to all three gateways.

## 5. When only one site can listen

If only one of the three can accept inbound UDP, that site is the hub for the first working network. It forwards UDP 5525–5534, and both other gateways plus every station connect outbound to it. Add the other two legs when a second site can listen, then move each city’s stations back to their own gateway.

## 6. Order to build

1. At Montgomery, Warner Robins, and the North Florida site, write down the gateway hardware, the WAN, whether UDP 5525–5534 can be forwarded, and the backup power.
2. Bring up whichever leg can listen now. A hub is enough to pass chat and a small file among the three.
3. Add the other two legs so the table in section 2 is complete.
4. Issue station kits in each city: club first, then one shelter, then home stations.
5. From each city, send a message with the primary Internet disconnected and confirm the backup WAN reconnects the tunnel.
