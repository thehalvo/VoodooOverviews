# Birdbell

I want an iPhone field notebook for a bird count volunteer wearing gloves. The central interaction is recording a sighting without looking down for more than a second. It must work from sunrise to lunch with airplane mode on.

## Walk through a count

Create a route called North Marsh with three ordered stops. Pick up to eight species for the quick grid and keep their positions stable for the whole count. Start at the first stop. Each large tile shows a short common name, the current count and a clear plus sign. Tapping Heron three times records three separate observations. Give each accepted tap a short haptic response if the device allows it.

Press Undo to reverse the most recent active sighting at this stop. Press and hold a tile to enter a flock size from 1 through 999. Provide a visible Enter flock size action for anyone who cannot hold a gesture. An Unknown tile accepts a count and an optional note. Resolve an unknown later without changing its original time or location.

## Field conditions

Show elapsed time and the current stop even in landscape. Use large text, spoken control labels and high contrast counts. A bottom bar exposes Pause, Undo and Next stop. Advancing requires confirmation when the current stop has no observations. Store a deliberate zero count so an empty visit is distinguishable from a skipped stop.

Location is optional. Ask only when the volunteer chooses Record position. Use one reading per stop. After ten seconds offer Retry or Continue without position. Never require location access to save or export a count. Do not keep a movement trail.

## Records and calculations

Build with SwiftUI and SQLite for iOS 17 and later. A route owns an ordered set of stops. Starting a count snapshots the stop list, species labels and grid order. A visit records start, end, pauses and the optional position. A sighting has a stable identifier, visit, species, quantity, observation instant and note. Corrections reference the original event. Never apply the same undo twice.

Commit an event before acknowledging it. Changing the device clock must not produce negative durations. Use elapsed time while active, checkpoint it on pause or suspension, and ask whether to resume after an unexpected exit. Never count time while the app was terminated.

## Getting the results home

Finish shows species totals by stop and a list of unresolved sightings. Permit export with unknowns after confirmation. Use the system share sheet for a UTF8 CSV with one row per stop and species, including a distinct empty visit row. Default to excluding coordinates. Quote commas and embedded newlines, and neutralize spreadsheet formulas in notes. Export is repeatable and never clears history.

## Acceptance walk

- Tap three Herons, undo once, enter a flock of twelve and resolve two Unknowns as Herons. The total must be sixteen on screen and in the export.
- Turn location off, finish a zero visit, skip the third stop and inspect all three statuses.
- Interrupt a write and relaunch. Show either the old count or the new count exactly once.
- Complete a two hour synthetic count with 5,000 events offline. No network request is permitted.

Leave species recognition, accounts and shared editing for another release.
