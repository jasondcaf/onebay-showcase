<p align="center">
  <img src="assets/onebay-trolley.png" alt="OneBay trolley and bay logo" width="112" />
</p>

<h1 align="center">OneBay</h1>
<p align="center"><strong>A commuter-first transit planning prototype for Tampa Bay.</strong></p>
<p align="center">
  <a href="https://codespaces.new/jasondcaf/onebay?ref=main"><strong>Open OneBay in Codespaces</strong></a> ·
  <a href="https://github.com/jasondcaf/onebay">Application source</a> ·
  <a href="assets/onebay-subway-map.svg">Subway diagram</a> ·
  <a href="docs/PROJECT.md">Project walkthrough</a>
</p>

OneBay explores how existing transit, proposed elevated rail, local shuttles and cross-bay express connections could work together. It combines a rider-facing app with a planning model, making routes, transfer walks, departure clocks and assumptions visible in one place.

This repository is the visual portfolio. The application and its development history live in **[jasondcaf/onebay](https://github.com/jasondcaf/onebay)**. Screenshots here show the implemented planning prototype, including the [through-express implementation](https://github.com/jasondcaf/onebay/pull/8), now merged into the application's main branch.

## Open the system

**[Open OneBay in GitHub Codespaces](https://codespaces.new/jasondcaf/onebay?ref=main)**

Already have a OneBay workspace? Open it from **[Your Codespaces](https://github.com/codespaces)**.

1. Open your existing OneBay Codespace, or create one on `main` using the link above.
2. From the repository root, run `npm run web`.
3. Wait for **OneBay is ready on port 8081**, then choose **Ports → 8081 → Open in Browser**. Keep the terminal running.

First setup can take several minutes. GitHub sign-in and access to the private **jasondcaf/onebay** repository are required. The app's forwarded address works while the Codespace and its server are running.

## Inside the app

<table>
  <tr>
    <td width="50%"><img src="assets/journey-planner.png" alt="OneBay journey planner showing a modeled University Mall to downtown St. Petersburg connection" /></td>
    <td width="50%"><img src="assets/regional-connections.png" alt="OneBay regional connections page showing direct, inland and Space Coast alternatives toward Daytona" /></td>
  </tr>
  <tr>
    <td><strong>Follow the whole journey.</strong> See suggested departure, boarding, transfer waiting and arrival, with travel separated from the timetable gap before leaving.</td>
    <td><strong>Understand the wider region.</strong> Explore Tampa Bay–Orlando/MCO–Space Coast–Daytona connections, with operating services and future proposals identified separately.</td>
  </tr>
</table>

*Actual app screenshots. The journey is a proposed timetable demonstration, not a live ETA or independently verified advantage over driving or existing transit.*

## What the project demonstrates

- **One connected rider experience:** Rail, Bus, Status, Plan Trip and More, with nearby stops, destination directions and a map-first layout for phones and tablets.
- **Transparent journey calculations:** Published agency timetables and proposed service assumptions retain their own identities. Walking, riding, boarding and connection waits are visible.
- **A more direct cross-bay concept:** UX University–Westshore Express feeds PX St. Pete Through Express at Westshore, removing the modeled Pinellas Park change for this journey.
- **Maps at two scales:** An interactive 2D/3D regional map and a zoomable subway-style diagram, including service badges and walking connections.
- **Traceable live observations:** Matched PSTA arrival/vehicle observations carry source and freshness information. HART/TECO live adapters require authorized server configuration; proposed vehicles are never presented as live.
- **Planning beyond a route drawing:** Capital phasing, operating assumptions, station access, commercial-concourse concepts and simulated passes can be examined alongside the network.

## The network, at a glance

![OneBay subway-style diagram in the app](assets/subway-map.png)

**[Open the full SVG diagram](assets/onebay-subway-map.svg)** to inspect the stations and legend. This is a schematic planning diagram, not street navigation or a record of operating OneBay services. Map attribution is retained in the images and SVG.

The detailed Tampa Bay model covers communities in **Pasco, Hillsborough, Pinellas, Manatee and Sarasota**. The broader Central Florida strategy explores onward links through **Orlando/MCO, Cocoa and Daytona**, including direct and inland alternatives rather than forcing every trip through the Space Coast.

## Built with

| Layer | Tools and responsibilities |
| --- | --- |
| Rider app | React Native, Expo, React Native Web and TypeScript |
| Mapping | MapLibre GL JS, regional vector data and exported SVG schematics |
| Transit and planning API | Python, FastAPI, SQLite and GTFS schedule processing |
| Fare-service prototype | Java and Spring Boot; separate from real payment fulfillment |
| Verification | Timetable audits, routing tests, TypeScript checks and built-app browser checks |

## Status

**Working software prototype; proposed transport network.** OneBay is an independent planning project, not a transit operator or an official agency plan. It does not sell valid travel tickets. The portfolio demonstrates implemented software and explicit scenarios; it does not establish construction feasibility, agency fare agreements, secured funding or measured ridership.

The requested core capital scope exceeds the model's $10 billion ceiling. The new express overlays and commercial additions remain unpriced. Right of way, safe access, operating subsidy and engineering require further work.

## Explore the work

- [Project walkthrough and architecture](docs/PROJECT.md)
- [Evidence, reproducibility and current limits](docs/EVIDENCE.md)
- [Image and map credits](docs/CREDITS.md)
- [Application repository](https://github.com/jasondcaf/onebay)
- [Implementation review: through express and regional connections](https://github.com/jasondcaf/onebay/pull/8)

To run the application, use the setup instructions in the application repository. This showcase contains screenshots, the exported map and project documentation.
