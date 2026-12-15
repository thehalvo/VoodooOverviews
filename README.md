# Voodoo Overviews

Pick the example closest to the thing you want to build. Each folder contains one complete project description named overview.md. You can read it on GitHub, download the raw Markdown or use the sections as a starting point for your own brief.

## Which file should I start with?

### iPhone and iPad

- [Birdbell](birdbell/overview.md) is an iOS field notebook in SwiftUI and SQLite. Start here for offline data entry, gestures, permissions, location or CSV export.
- [Last Ferry Home](ferry/overview.md) is an iPad strategy game in Swift and SpriteKit. Start here for simulation rules, scoring, saved games and repeatable playtests.

### Mac apps

- [Matinee Ledger](matinee/overview.md) is a macOS costume lending desk in SwiftUI. Start here for searchable records, scheduling, barcode input and printing.
- [Reel Room](reelroom/overview.md) is a macOS audio editor in SwiftUI and AVFoundation. Start here for media files, playback, precision editing and background work.

### Python apps

- [Seed Share](seedshare/overview.md) is a Python and PostgreSQL reservation service. Start here for forms, inventory, permissions, email and competing requests.
- [Prooftray](prooftray/overview.md) is a Python API with a TypeScript client. Start here for uploads, private sharing, visual feedback and approvals.

### Websites and browser apps

- [Paper Circuit](papercircuit/overview.md) is a TypeScript puzzle editor that runs in the browser. Start here for local drafts, background computation and printing.
- [Quiet Floor](quietfloor/overview.md) uses a Go service and a TypeScript client. Start here for live displays, shared status and unreliable connections.

### Command line tools

- [Caption Mill](captionmill/overview.md) is a Rust subtitle utility. Start here for file formats, precise transformations, error messages and safe writes.
- [Parcel Bench](parcelbench/overview.md) is a Rust benchmarking tool. Start here for repeatable experiments, data validation and measurable performance goals.

## Make one your own

1. Open a title above and choose Download raw file on GitHub. Keep the Markdown extension.
2. Replace the first paragraph with your user, their problem and the platform. Describe one real trip through the product, from the first click to the result.
3. Add the decisions you care about. What should survive a restart? Who can see the data? What happens if two people try the same thing at once?
4. Give at least one example with specific inputs and the result you expect. Say which features can wait. Mark undecided items as questions.
5. Remove passwords, private links and customer information. In Voodoo Banana, choose your project description file, review the text and save your answer.

A few precise sentences can change a build. Compare “support reservations” with “when two people try to reserve the last packet at once, one reservation succeeds and the other person keeps the rest of their basket.” The second version gives the Architect a decision to plan around and the team a test to run.

These are original project briefs. The examples describe intended behavior and performance targets. They contain no application source or measured benchmark results.

## Reuse

You may use, copy, modify and share these briefs for personal or commercial projects under the [MIT License](LICENSE).
