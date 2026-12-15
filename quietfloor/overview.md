# Quiet Floor

Create a live reading room display that answers one question from the library entrance. Where can I find two seats together right now? Staff already walk the building every fifteen minutes. Give them a fast way to update the display without tracking individual visitors.

## Three views

The wall screen is a browser in portrait orientation. Show each room's floor, total free seats, largest adjacent group and time since the last count. Sort rooms with two or more adjacent seats by walking distance from the entrance, then name. Always display closed and stale rooms separately. Include a high contrast layout readable from three metres.

The public phone view lets someone choose a group size from one to six, quiet or conversation zones, and accessible desks. Show a textual route from the entrance for each match. A selection never holds a seat. State when the count was taken.

The staff view opens a room diagram and a list alternative. Tap a seat to cycle through Free, Occupied and Unavailable. Review changes before submitting the whole room. Include Mark room closed and Reopen with a new count. A closed room stays closed until a fresh observation arrives from an authorized staff member.

## Floor plan and adjacency

Model a room as ordered rows of desks. Each desk has a permanent identifier, row position, accessibility flag and an optional aisle boundary before it. Seats are adjacent only within the same row with consecutive positions and no intervening aisle. Count the longest uninterrupted run that satisfies the selected filters. Accessible mode requires every seat in the group to be marked accessible.

For a row of six free seats with an aisle before seat four, the largest group is three. Occupying seats two and five leaves four free seats and a largest group of one. Make this example an executable test fixture.

## Updates and freshness

Use a Go service, SQLite in a single process and a small TypeScript client. Store immutable count snapshots with a room revision, floor plan revision, operator identifier and server timestamp. Check the prior revision on save. If another volunteer just submitted a count, show both versions and require a fresh review. Never merge seats from observations made at different times.

Deliver public snapshots over a server event stream with periodic refresh as a fallback. Serve only room aggregates and directions on public endpoints. Authenticate staff, authorize assigned rooms and retain staff audit entries for thirty days. Do not collect photographs, device identifiers or occupant names.

At twenty minutes mark a count stale and remove it from recommendations. A disconnected screen must keep aging the last snapshot using elapsed time. Show Reconnecting and the last successful update. After a reload without a snapshot show Availability unknown.

## Release gates

- Submit a count from a staff phone. A connected wall display reflects it within three seconds on the library network.
- Disconnect for twenty minutes and confirm no old counts look current.
- Edit a floor plan and verify every count for its previous revision stops being advertised.
- Run two staff sessions against one room and exercise conflict review by keyboard alone.

No seat reservations, cameras, Bluetooth scanners or occupancy prediction.
