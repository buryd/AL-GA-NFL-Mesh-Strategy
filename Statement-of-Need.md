# Statement of Need

**Inter-island AREDN connectivity: Middle Georgia, Central Alabama, and North Florida**

| | |
|---|---|
| Status | Draft — studying the need |
| Date | 28 November 2026 |
| Scenario | Gulf hurricane affecting the three regions |
| Decision | Link the islands, and the sites inside them, with WireGuard tunnels. Radio is only for a proven line-of-sight path. A Cloud Mesh supernode is out of scope. |

## 1. Purpose

Three existing Amateur Radio Emergency Data Network (AREDN) mesh islands — Middle Georgia, Central Alabama, and North Florida — need to operate as one coordinated network for mutual aid. The driving case is a hurricane that enters from the Gulf: coordination before landfall, operation through a partial outage, and recovery after it.

## 2. Gap

Each island can already serve operators at a site that has a working node. Trees and terrain block most paths between sites, so radio coverage stays local to a mast, a roof, or a campus. No planned path exists between the regions, or between most sites inside a region.

The centers of the three areas sit roughly 160–230 miles apart (Macon–Montgomery, Montgomery–Tallahassee, Macon–Tallahassee). Distance and non-line-of-sight both rule out a radio backbone, so sites and islands link over the Internet, on gateways the groups already operate.

## 3. Need

Two conditions have to be met. They are different kinds of connectivity.

**While any island still has a path to the Internet** — approach, partial outage, or recovery — the three islands are one operational network. Operators on each island can reach the partner islands’ nodes and services.

**When the Internet is gone,** each staffed site remains useful on its own. Nodes at that site that can see each other keep local chat, forms, and files. Sites with no radio path between them stay partitioned until a WAN path returns.

A link that exists only in a distant data center satisfies neither condition during the outage that motivated this study.

## 4. Required capabilities

1. **Inter-island tunnels.** One designated gateway router per island. Three WireGuard tunnels, one per pair, so any single gateway can be down and the other two islands stay linked.
2. **Gateway survivability.** Backup power at each gateway, and a second WAN (cellular or satellite) so the tunnel survives loss of the primary ISP.
3. **Local services.** Chat, forms, files, and situational awareness hosted on each island.
4. **Local radio where a path exists.** Non-line-of-sight is the normal case, so radio is not the plan for linking towns or states. Use RF or Device-to-Device only for nodes that share a proven line of sight. A 900 MHz hop may cover one short obstructed path. New towns and new stations join by tunnel. How the islands grow is in [Growth-Plan.md](Growth-Plan.md).

## 5. Tunnel topology

The three state gateways link the regions. Inside a state, a site that cannot see another node joins the island as its own WireGuard client to that state’s gateway. RF and Device-to-Device are used only where a path has been checked and line of sight exists, usually the same mast, roof, or campus. Nodes that share that path also share one tunnel.

| Link | Endpoints | Protocol |
|---|---|---|
| Middle Georgia — Central Alabama | GA gateway ↔ AL gateway | WireGuard |
| Central Alabama — North Florida | AL gateway ↔ FL gateway | WireGuard |
| North Florida — Middle Georgia | FL gateway ↔ GA gateway | WireGuard |

```
  Middle Georgia                         Central Alabama
  gateway                                gateway
     *--------------------------------------*
      \                                    /
       \            WireGuard             /
        \         (Internet WAN)         /
         \                              /
          *----------------------------*
               North Florida gateway

  Each state gateway accepts tunnel clients from sites in that state.
  RF / DtD is used only where line of sight is already proven.
```

Implementation constraints from current AREDN tunnel behavior:

- Tunnels use WireGuard. Legacy vtund is incompatible with Babel and is excluded.
- The listening end of each tunnel must be reachable from the Internet. AREDN WireGuard uses UDP starting at port 5525, one port per tunnel client. In the full mesh, each gateway listens for one peer and opens a single UDP port. If only one site can accept inbound connections, start as a hub (that site opens 5525–5526 for the other two) and add the other two legs when a second site can listen.
- WireGuard key exchange needs correct time at boot. Each gateway needs NTP or GPS before the tunnel will come up.
- Bring the tunnels up only after a combined node count is known. Three modest islands merge cleanly, and every local node then sees partner services. If that count is large enough to load small radios, move the tunnels to a border node that is not device-to-device linked into the production mesh. Partner services are then reached from the border node, and each local routing table stays local.

Hub-and-spoke is an acceptable interim. The full mesh of three is the target, because it removes the single listening site as a point of failure.

## 6. Out of scope: Cloud Mesh supernode

A supernode is the gateway into the worldwide AREDN Cloud Mesh. Current AREDN design and deployment criteria:

- Dedicated node, radios off, no cross-links.
- Device-to-device attached to exactly one local mesh.
- Tunnels only to other supernodes, coordinated with existing supernode operators.
- Unmetered high-capacity Internet (a supernode can move on the order of a terabyte per month), with backup power, backup Internet, and near-continuous uptime.
- Attached at a high-bandwidth point on its one local mesh.

One supernode has a single local mesh behind it, so it cannot be the link among these three islands. Linking them that way means three supernodes, one per island, peered with each other over the Internet. That is a Cloud Mesh deployment: more configuration, more uptime demand, and more connectivity than this mission uses. It still fails wherever the WAN fails, which is the hurricane case.

A supernode comes back into scope only if a later need is access to services on the worldwide Cloud Mesh, kept off the local routing tables. That decision is separate from this tunnel fabric and from the growth plan.

## 7. Assumptions

- Each island already runs AREDN and can name one gateway with WAN access.
- At least one end of each tunnel can accept inbound UDP, or the group accepts a hub until a second listener exists.
- Operators will confirm node and service counts before the meshes are merged.
- Shared services can be duplicated on each island, and at each staffed site.
- Non-line-of-sight is the normal radio condition. Most sites reach the island by tunnel.

## 8. Next actions

1. For each island, name the gateway, its WAN, whether it can listen on UDP 5525, and its backup power.
2. Count nodes and list the services each island must still have when partitioned.
3. Stand up WireGuard between the gateways, hub first if only one site can listen, then the full mesh of three.
4. Place a copy of the shared services on each island.
5. Add a second WAN at each gateway.
6. Add staffed sites as tunnel clients to the island gateway. Install a radio link only after a path check shows line of sight.
