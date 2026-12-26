# OneBay project walkthrough

OneBay asks a practical question: how could a Tampa Bay resident plan a useful trip across local services and a proposed regional network without losing track of the transfers, waits and access involved?

The software pairs a rider app with a service-design model. Existing agency schedules remain distinct from proposed rail, shuttle, ferry and express scenarios.

## A rider's path through the app

1. **Rail or Bus:** Explore the map, inspect nearby stations/stops, choose a destination direction and view available departures.
2. **Plan Trip:** Select physical endpoints and a ready time. Compare eligible journeys and inspect riding, walking and waiting components.
3. **Follow the connection:** Replay a modeled journey with boarding, transfers and arrival. Playback is a demonstration, not vehicle tracking.
4. **More:** Open the subway diagram, line identities, station concepts, budget, passes and regional connections.

The blue location anchor stays at the selected origin. Exploring the map creates a separate purple search pin, so browsing nearby destinations does not silently move the starting point.

## A concrete use case: University Mall to downtown St. Pete

The implemented scenario introduces two proposed bus services:

| Service | Role |
| --- | --- |
| **UX · University–Westshore Express** | Limited-stop feeder from University Mall to a proposed Westshore express bay |
| **PX · St. Pete Through Express** | Westshore to downtown St. Petersburg across Howard Frankland, without a Pinellas Park change |

The planner can select the two services with one Westshore change. The model retains access walks and an explicit connection allowance. It does not replace a verified existing service or force the proposal to win.

The displayed example separates three clocks: when the rider is ready, when they should leave and when they arrive. An initial timetable gap can be spent before leaving; transfer waiting remains part of the journey. See the [implementation notes](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/through-express.md) for the dated assumptions and limitations.

## Central Florida without a forced detour

The regional view distinguishes operating services from station projects and OneBay concepts. It explores:

- A direct MCO–Daytona coach connection with local onward access.
- Inland rail to DeLand, then a proposed timed express to Daytona.
- A Space Coast alternative through Cocoa and Titusville.

The Tampa Brightline extension, Sunshine Corridor and Cocoa station are not treated as currently boardable journeys. Future connections receive neither fabricated departure times nor implied through-ticket agreements.

## Software responsibilities

```mermaid
flowchart LR
    A[Published GTFS schedules] --> B[Python / FastAPI planning API]
    C[Proposed network and timetable assumptions] --> B
    D[Provider observations and freshness checks] --> E[Matched live arrival / position overlays]
    B --> F[Expo / React Native rider app]
    E --> F
    G[Java / Spring Boot fare prototype] --> F
    F --> H[Interactive map and journey views]
    F --> I[SVG subway diagram]
```

The diagram separates live overlays from timetable routing deliberately: live arrivals and vehicle observations do not yet make every itinerary a live-aware prediction. Fare/pass demonstrations are also separate from valid agency tickets and production payments.

## Where development lives

The source repository is [jasondcaf/onebay](https://github.com/jasondcaf/onebay). This portfolio captures the implemented through-express branch at commit [`6df8cbd`](https://github.com/jasondcaf/onebay/commit/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14). [PR #8](https://github.com/jasondcaf/onebay/pull/8) contains that work; its current GitHub status is authoritative for merge state.
