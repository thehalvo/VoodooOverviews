# Last Ferry Home

Make a small strategy game for iPad about running a ferry service on a chain of islands. The boats are slow, the timetable is public and everyone on Bell Island wants to see the same concert. I want to finish a round in ten minutes and immediately understand which decision stranded the brass band.

## The board

Draw an original paper chart with four docks. Harbor connects to Bell in four minutes and Reed in six. Reed connects to Bell in three and Quarry in five. Bell connects to Quarry in seven. All routes work both ways. No other crossing is legal. Mark each route with its travel time and draw a dotted preview before dispatch.

Two boats start at Harbor with capacities of six and ten. A passenger has an origin, destination, arrival minute and deadline. Riders board only a direct crossing to their destination. Never transfer riders automatically. A boat may reposition empty.

## One round

Run a sixty minute afternoon. Start paused, reveal the first ten minutes of demand and show the entire tide schedule. Offer pause, normal speed and triple speed. At normal speed each simulated minute takes eight seconds. A boat can hold one pending sailing. Edit or cancel it while docked. Commit the passenger list only when it leaves.

At each integer minute resolve arrivals, release queued passengers, process departures in boat identifier order, then count missed deadlines. Boarding chooses the earliest deadline, then earliest arrival, then passenger identifier. A passenger arriving at the deadline counts as on time. Count a missed rider once and still allow a later trip home.

Close the Reed to Quarry crossing for departures from minute 20 through 29. Boats already at sea finish normally. Show the next legal departure time. A blocked order waits until reopening unless the player changes it. Do not accept a departure that would finish after minute 60.

## Scoring and scenarios

Award three points for an on time arrival, one for a late arrival and zero for anyone left behind. Subtract one point per empty sailing. At minute 60 resolve arrivals and stop. Show a dock by dock ledger and let me scrub the timeline to see every missed sailing.

Ship a fixed tutorial, the concert scenario and a daily puzzle generated locally from the calendar date in UTC. Use a versioned random number generator with fixed test seeds. The tutorial starts with seven riders at Harbor bound for Bell at minute zero, due at minute four. Sending the large boat earns 21 points.

## Engineering boundaries

Use Swift and SpriteKit for the chart and SwiftUI for menus. Keep simulation state independent of rendering. Record the scenario version, seed, current minute, order sequence and player commands. Save atomically after each order and minute, retain the previous save and offer recovery after corruption. Backgrounding pauses the clock. Larger type may move the timetable into a sheet. Every action must work without dragging.

## What to prove

- Replay the same commands at both speeds and compare the final ledger byte for byte.
- Dispatch both boats toward the same queue and verify nobody boards twice.
- Try departures at minutes 19, 20, 29 and 30 on the tide route.
- Close the app during a crossing. Resume paused with identical passengers and arrival time.

No subscriptions, multiplayer, external maps or real weather feeds.
