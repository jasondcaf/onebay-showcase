# Evidence and limits

This showcase documents software behavior. It is not a ridership forecast, an engineering approval or an independent travel-time benchmark.

## Implementation evidence

The screenshots and subway export come from the built application at source commit [`6df8cbd`](https://github.com/jasondcaf/onebay/commit/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14).

The through-express implementation was checked with backend and repository tests, TypeScript checking, an Expo web export, targeted presentation/routing checks and built-app browser checks on phone and iPad viewports. The dated express audit covers 24 combinations of direction, scope, operations profile and ready time.

These checks verify the implemented model against its configured inputs. They do not establish real-world arrival accuracy. In particular, the retained express audit did not load a complete existing-service comparison, so it proves no same-date advantage over agency transit or driving.

## Inspect the source receipts

Links below point to the captured implementation commit so the portfolio's evidence stays reproducible.

| Evidence | What to inspect |
| --- | --- |
| [Through-express implementation notes](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/through-express.md) | Stops, departure clocks, access, cost boundaries and dated model results |
| [Dated model output](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/evidence/through-express-implementation.json) | Retained cases and input/code digests |
| [Connected express configuration](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/config/connected-express-services.json) | Scenario services, bay concepts, walks and source references |
| [Live-data configuration and limits](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/realtime.md) | Provider matching, freshness and authorized feed configuration |
| [Routing accuracy guide](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/routing-accuracy.md) | Comparisons, timetable assumptions and access limits |
| [Product readiness](https://github.com/jasondcaf/onebay/blob/6df8cbd0d6701d03ddf7ecec507a2c7a093a1d14/docs/product-readiness.md) | Remaining gates between a prototype, a rider pilot and an operating system |

## Keep these distinctions visible

- **Published schedule:** a dated agency timetable; it may not predict today's delay.
- **Matched live observation:** a fresh provider record associated with the correct published service; coverage depends on the feed.
- **Proposed service:** a OneBay scenario using explicit assumptions, without an operating commitment.
- **Demonstration playback:** a simulated journey, separate from an observed vehicle location.

Unverified station access, curb locations, rights of way, fleet and staffing requirements, construction costs and operating support remain study requirements. No third-party validation score is presented as proof of financial or public-benefit feasibility.
