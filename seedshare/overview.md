# Seed Share

Build a small web application for a library's seed exchange. Patrons reserve packets online, volunteers fill envelopes and a librarian counts what is left on the shelf. The same final packet should never be promised to two people.

## What a patron sees

Start on a searchable catalogue with variety, planting season, pickup branch and availability. Let people filter to one branch, save a basket of up to five distinct varieties and request one packet of each. Explain the pickup window before asking for a name and email. No account creation. The confirmation shows a short pickup code and a printable list.

On a phone the basket opens from a persistent button showing the current count. Preserve selections when filters change. If a variety sells out, identify it by name and let the patron remove it without losing the rest of the basket. Make all controls reachable by keyboard and keep stock labels readable without color.

## Behind the desk

Staff sign in through the library's existing identity provider. Branch volunteers may receive donations, count stock and record pickup for their own branch. A coordinator can reconcile inventory and export aggregate counts by variety and month. Enforce branch access in the service on every operation.

A donation creates a lot with a variety, branch, harvest year, received quantity and optional note. Allocate oldest harvest first, then earliest receipt. Mark a damaged lot unavailable and flag its outstanding reservations for reassignment. Require a reason for manual adjustments. Preserve an audit trail of quantities without including patron details.

## Reservation rules

Use a Python web service with PostgreSQL and server rendered pages. Keep stock movements, reservations, allocations and notification jobs in the database. Lock selected stock in stable lot order, check the entire basket and reserve all lines in one transaction. A repeated submission with the same request identifier and basket returns the same reservation. Reject a reused identifier with a changed basket.

Holds expire after 72 elapsed hours. Store instants in UTC and display the pickup branch's local time. At the exact expiry instant the hold is no longer collectible. Expiry and pickup compete for the same row lock and exactly one may win. A scheduled cleanup releases expired allocations. Availability queries must ignore expired holds even if cleanup is late.

## Privacy and delivery

Send a receipt through a transactional outbox. A mail failure must never cancel a valid hold. Let staff retry a failed notification without duplicating stock movements. Use an opaque, unguessable link for patron cancellation. The short pickup code works only at an authenticated desk. Keep personal fields out of reports, URLs and logs. Remove contact details seven days after cancellation, collection or expiry.

## Opening day rehearsal

- Run fifty simultaneous requests for the last packet. One succeeds and the other baskets stay intact.
- Reserve just before a daylight saving transition and verify the window is exactly 72 hours.
- Collect and expire the same hold concurrently. Reconcile every movement against stock.
- Disable mail delivery, complete pickup from the displayed code and ensure a stale confirmation is never sent.

Ship one library with multiple branches. Postal delivery, payments and trading between patrons are outside this release.
