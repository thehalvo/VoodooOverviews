# Matinee Ledger

Build a native macOS app for the person who lends costumes to local theatre groups. On opening night they need to know which production has the blue coat, when it comes back, and whether the next actor can collect it tomorrow. A spreadsheet makes all three answers look equally plausible.

## The first useful minute

Open an empty collection with two actions, Add garment and Try a sample wardrobe. The sample lives in a separate library. Give it twelve garments, two productions, a partially returned loan and a damaged hat. Closing the sample must return to the original library without importing anything.

In the real collection I add coat C014, size M, rail 3. I select a production, choose a collection date and return date, scan the coat label and press Reserve. I should see the next available collection date before I confirm. A printed packing slip goes into the garment bag.

## What the desk looks like

Use SwiftUI with a sidebar for Today, Wardrobe, Productions and Repairs. Today groups overdue items, returns due and collections in that order. A single search field accepts an exact label, a word in a garment name or a production title. Selecting an exact label takes priority over a partial text match.

Keep the selected garment visible while the right pane changes between its calendar, loan history and condition notes. Support the entire checkout flow from a keyboard with a scanner that sends Return. Repeated scans highlight the existing line. Show counts and words alongside any color.

## Reservations and physical custody

Dates are civil dates in the wardrobe's chosen time zone. Both endpoints are occupied. Reserve one complete cleaning day after the promised return. A coat due Tuesday is available Thursday. A late return moves cleaning forward from the actual return date. Flag affected future reservations for a human decision. Never quietly move a booking.

Reserve several garments in one transaction. If one conflicts, show its booking and keep the other selections in the draft. Collection records actual custody per garment. Allow partial returns and mark each line Clean, Needs cleaning or Damaged. Even Clean items retain their scheduled buffer. Damage blocks collection until a dated repair entry releases the garment. A cancellation can release uncollected items only.

## Storage and recovery

Use a local SQLite file with migrations, foreign keys and a single writer. Garments have immutable identifiers and unique case insensitive printed labels. Productions own contact details. Loan lines join garments to bookings. Append dated custody and repair events in the same transaction as each state change. Archive referenced records instead of deleting them.

Make a consistent backup before migrating. Offer a portable library export with a format version and checksum. Validate restores in a new directory and show counts before switching libraries. Exclude phone numbers and email from printed slips and diagnostic output.

## Proof of completion

- Reserve C014 for Monday through Tuesday. Reject Wednesday, accept Thursday and flag the Thursday booking if the coat comes back Wednesday.
- Collect five items, return four, then restart. Exactly one item remains out. Its original borrower and due date survive.
- Disconnect the printer during checkout. Reprint the slip from history without creating another loan.
- Search 10,000 seeded garments on a base M1 Mac. Aim for the first results within 150 milliseconds for 95 of 100 searches.

Ship one local library per Mac. Online payments, cloud accounts, automatic reminders and multiple simultaneous desks can wait.
