# Hi, I'm Yannick 👋

I build systems that run themselves: self-hosted infrastructure, automation, optimization and native iOS apps.
I care about the same things an industrial engineer does: uptime, throughput, removing manual work, and measuring the result.

🌐 [yannickmorgans.ca](https://yannickmorgans.ca)

## Highlights

### 🖥️ Homelab and off-site monitoring
15+ self-hosted services (media, photos, DNS, reverse proxy, my website) on a Lenovo ThinkCentre, all in
version-controlled Docker Compose. Monitoring runs **off-site on Oracle Cloud** over Tailscale, so a power or
internet cut at home still sends a phone alert within ~3 minutes. Migrated the whole stack from a Mac mini with
no data loss.
`Linux` `Docker` `Tailscale` `Caddy` `Uptime Kuma` `Oracle Cloud`

### 🐟 [BIG TUNA](https://github.com/yannickbigtuna-dev/BIG-TUNA): the platform behind yannickmorgans.ca
A dependency-light Node.js server that hosts my web tools, the APIs and accounts for my iOS apps, push
notifications and an MCP server for AI agents. Deployed with Docker and a Cloudflare Tunnel; 220+ commits.
`Node.js` `Docker` `Cloudflare Tunnel` `APNs` `MCP`

### 📱 Native iOS apps (SwiftUI)
| App | What it does |
|---|---|
| **Tuna Remote** | Mac → iPad remote display at native resolution and 120 Hz: virtual HiDPI display, ScreenCaptureKit, hardware HEVC over TCP |
| **Challengers** | Train-together fitness challenges: accounts, invite links and QR codes, live scoreboard, widgets, XCTest CI |
| **Draft** | Draft-day tool: Elo-ranked head-to-head picks, live draft board, PDF and Excel export |
| **AURA** | App for two: shared counters, doodle and photo widgets, custom notifications |
| **Yannick Lights** | iPhone + Apple Watch smart-light control with widgets and Control Center |
| **PocketShift** | Live earnings counter with an animated mascot, no backend or tracking |

<sub>App source is private; demos and code walkthroughs on request.</sub>

## Toolbox
`Python` `JavaScript / Node.js` `Swift / SwiftUI` `SQL` `Docker` `Linux` `Git / GitHub Actions` `Excel`

## Working on next
Operations-focused projects: production scheduling with optimization (OR-Tools), discrete-event simulation (SimPy),
and a reliability study (MTBF / MTTR / availability) built from my own monitoring data.
