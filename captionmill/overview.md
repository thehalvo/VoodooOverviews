# Caption Mill

Create an offline command line utility for podcast editors. We receive subtitle files from several transcription services. I need a repeatable way to find unreadable captions, correct timing drift and prove that no dialogue disappeared before I deliver an episode.

## Interface

Ship one Rust executable for macOS and Linux called captionmill. Give it three commands.

- Inspect reads one WebVTT file and reports timing and readability findings. It never writes a file.
- Shift takes a signed integer offset in milliseconds and a destination. Move every cue by the same amount. Reject the whole operation if any start would become negative.
- Fit takes two pairs of source and destination timestamps and an output path. Apply one linear transform to all timestamps. Reject equal or reversed anchors on either timeline. Extrapolate using the same slope outside the anchor interval.

Print a short usage example for each command in built in help. All commands support a machine readable JSON report on standard output. Send progress and diagnostics to standard error. Exit with 0 on a clean result, 1 for completed work with findings, 2 for invalid input or arguments and 3 for an input or output failure.

## Parsing contract

Accept UTF8 WebVTT with an optional byte order mark and either common line ending convention. Preserve header metadata, cue identifiers, positioning settings, NOTE blocks, STYLE blocks, whitespace and text payloads byte for byte. Only replace the timestamp tokens. Reject malformed timing lines, invalid Unicode, ambiguous block boundaries and files above 32 MiB with the first offending line where available.

Represent timestamps as integer milliseconds. For Fit subtract the first source anchor, multiply by the ratio of destination span to source span, then add the first destination anchor. Use checked rational arithmetic and round the final value to nearest millisecond with ties to even. Fail if any cue collapses, reverses or exceeds the supported display range of 99 hours, 59 minutes and 59.999 seconds.

## Findings

Report each cue whose duration is below 800 milliseconds or above seven seconds. Flag overlap with any earlier cue still on screen. Touching boundaries are fine. Flag more than two visible lines or over 20 visible grapheme clusters per second. Exclude WebVTT tags and decode entities for counting only. Report the cue ordinal, original line, rule identifier and measured value. Sort by source position then rule identifier. Never print transcript text in a report.

## Safe writes

Check both source and transformed results before opening the destination. Refuse an existing target, including a symbolic link or an alias of the input. Write beside the target, flush and publish atomically without replacing an existing file. Remove temporary files on ordinary failure. Validate the output again and compare the ordered payload digests before publication.

## Acceptance fixtures

- Fit source seconds 10 and 70 to destination seconds 11 and 74. A start at 30 seconds must become 32 seconds exactly.
- Shift by zero and compare every byte, including the final newline and byte order mark.
- Test overlapping speakers, combining accents, emoji sequences, an empty file and a full disk.
- Inspect 40,000 short cues in under two seconds on a named reference machine. Publish the fixture size and median of five runs.

Transcription, audio decoding, translation and automatic rewriting are out of scope.
