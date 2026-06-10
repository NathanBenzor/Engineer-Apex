# Vehicle data seeded from NHTSA, not sourced from a live API

Vehicle inventory is populated once at setup time by fetching makes, models, and years from the NHTSA public vehicle API, then stored in the application's own database. There is no runtime dependency on any external vehicle data provider. This was chosen because a live external API dependency would make the price drop demo non-deterministic — the system needs to own its data to reliably trigger and demonstrate the full Command → Domain Event → WebSocket notification chain.

## Considered Options

- **Live third-party vehicle API (e.g. Marketcheck)** — provides richer data but introduces API keys, rate limits, cost, and the risk of the demo breaking mid-presentation due to network or availability issues.
- **Fully synthetic fake data** — avoids external dependency but produces obviously fake listings that undermine the realism of the demo video.
