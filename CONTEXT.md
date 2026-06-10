# Carvana Apex — Domain Context

## Glossary

**Vehicle**
A used car listing in the inventory. Has a make, model, year, price, and mileage. Sourced from the NHTSA public dataset at seed time. The system owns its own copy — there is no runtime dependency on an external API.

**Inventory**
The full collection of Vehicles in the system. Managed by the Admin. Treated as the write model in CQRS — normalized, authoritative.

**Search**
A read-side operation. A User submits filter criteria (make, model, year range, price range) and receives a list of matching Vehicles from the read model. Never touches the write model.

**Read Model**
A denormalized, search-optimized Postgres view derived from the write model. Queries are resolved against the read model exclusively.

**Write Model**
Normalized Postgres tables (Vehicles, PriceHistory, WatchlistItems). All Commands mutate the write model only.

**Command**
A CQRS write-side operation that mutates state. Examples: UpdateVehiclePrice, AddToWatchlist, RemoveFromWatchlist.

**Query**
A CQRS read-side operation that returns data without mutating state. Examples: SearchVehicles, GetWatchlist.

**Domain Event**
An immutable record that something happened. Emitted by a Command handler after a successful write. Example: VehiclePriceDropped. Consumed by other handlers asynchronously.

**Watchlist**
A User's saved list of Vehicles they want to monitor. Adding a Vehicle to a Watchlist is a Command. Viewing a Watchlist is a Query.

**Price Drop Alert**
A real-time WebSocket notification pushed to a User when a Vehicle on their Watchlist has its price reduced. Triggered by the VehiclePriceDropped domain event.

**User**
An authenticated person who can search Vehicles and manage their Watchlist. Authenticated via GitHub OAuth.

**Admin**
A privileged User who can update Vehicle prices, triggering the price drop event chain.

**PriceHistory**
An append-only log of every price change for a Vehicle. Written by the UpdateVehiclePrice Command handler.
