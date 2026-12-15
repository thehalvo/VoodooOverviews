# Reel Room

Make a macOS listening desk for an oral history editor choosing clips from long interviews. The editor needs to audition the same sentence repeatedly, keep context and send a reliable selection list to somebody who uses a different audio editor. The original recording must remain untouched.

## Editing session

I drop three recordings into a new project. Each row shows filename, duration, sample rate and availability. Opening one presents a waveform, a time ruler and a playhead. Space toggles playback. I and O set the beginning and end of a selection. Return saves it as a clip and opens a title field. The clip list stays visible while I listen.

Let me audition a selection once, loop it or play it with two seconds of context at either end. Clamp context at file boundaries. The handles adjust in individual frames at maximum zoom and in ten millisecond increments from the keyboard. Include visible buttons for every shortcut. Announce selection duration without speaking on every playback tick.

## Accuracy contract

Accept mono and stereo PCM WAV at 44,100 and 48,000 frames per second, in 16 or 24 bits. Reject unsupported encodings before building a waveform. Address positions as integer source frames. Include the start and exclude the end. Never save an empty or reversed interval. Permit overlapping clips and duplicate names. Generate display time from frames only at the presentation boundary.

A clip from frame 48,000 to 120,000 at 48 kHz has exactly 72,000 frames. Looping ten times must request 720,000 source frames, regardless of the output device rate. Changing the output device pauses playback and preserves the last source position.

## Application design

Use SwiftUI for the window and AVFoundation for decoding and playback. Build waveform peaks on a cancellable background queue. Store a pyramid of minimum and maximum sample values per channel, beginning with blocks of 256 frames. Downsample from the previous level and invalidate a cache when the file digest or cache format changes. Keep allocations, disk reads and UI work off the audio render callback.

Store the project in a versioned document with source identifiers, access bookmarks, content hashes, clip boundaries, notes and order. Save atomically. A missing recording leaves its clips readable. Relink only after checking its digest. Let the editor discard derived caches independently.

## Deliverable

Export a UTF8 JSON selection list ordered exactly like the clip tray. Include the schema version, source basename, digest, sample rate, channel count, frame interval, title and note. Exclude local paths and access bookmarks. Show missing media before export and require explicit acknowledgement. No audio, network upload or cloud account is involved.

## Checks before delivery

- Use a generated impulse recording to compare first and last included frames for each sample rate.
- Cancel indexing midway, reopen the project and check that partial caches cannot appear complete.
- Open a two hour stereo file on an M1 Mac and start listening within three seconds, before indexing completes.
- Reorder two identically named clips, undo, redo and export. Check stable identifiers and exact order.

Leave multitrack mixing, transcripts, effects and destructive trimming to the main editor.
