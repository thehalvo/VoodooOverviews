# Parcel Bench

Build a local benchmark for a team choosing how to compress a digital museum collection. A smaller archive is useful only if staff can recover every byte and open a record quickly. Give us a repeatable experiment with a clear audit trail. Do not crown a winner on one lucky run.

## Decisions the report must support

Compare uncompressed storage, gzip at levels 1 and 6, and Zstandard at levels 3 and 9. Treat every input file as an independent object. Our common operation is retrieving a single item. Exclude solid archives, chunk deduplication, network transfer and cloud pricing from the comparison.

The command line tool runs on Linux and macOS with no external service. Build it in Rust using pinned codec libraries. Provide Scan, Run and Compare commands with concise terminal output and a versioned JSON format. Scan is useful on its own and requires no write access to the collection.

## Corpus and reproducibility

Scan regular files beneath one directory in sorted relative path order. Skip symbolic links, devices and sockets and report their counts. Include empty files. Refuse an output directory inside the corpus. Record a manifest of relative names, lengths and SHA256 digests locally. Derive the corpus identifier from an unambiguous length prefixed encoding of those records.

A report that leaves the machine contains only the corpus identifier, size buckets and aggregates. Never include paths, file contents, usernames or hostnames. Record the tool version, codec versions, operating system, CPU family, thread count, random seed and exact experiment parameters.

## Measurement protocol

Run one codec at a time and use one thread. Limit source items to 64 MiB and explicitly count any exclusions. Read each eligible item before starting its timer. Measure encode and decode separately using a monotonic clock. Verify the decoded bytes against the input outside the timing window on every pass. A mismatch fails that configuration and prevents any speed claim for it.

Discard one warmup pass. Perform seven measured passes with a seeded rotation of codec order. Report the median total encode time, median total decode time, 95th percentile per item decode latency and total stored bytes. Compute the storage ratio from aggregate bytes. Report it as unavailable for an all empty corpus. Label timings as memory operations. A short timer reading must never turn into infinite throughput.

## Recovery and interpretation

Write a checkpoint after each verified pass using an atomic rename. Resume only when manifest, parameters, environment and codec versions agree. Drop an interrupted pass. A changed source file invalidates the run. Compare refuses different corpus identifiers or measurement protocols. Flag different hardware prominently and suppress relative timing claims across machines.

## Acceptance experiment

- Include compressible prose, random bytes, repeated files, tiny files, one empty file and one item above the limit.
- Flip a byte in a test decoder. Confirm the report identifies a failed verification and contains no speed ranking for that codec.
- Use a virtual clock and known sample durations to check medians, percentile selection and units.
- Interrupt after pass three and verify that four measured passes remain on resume.

Deliver fixtures generated locally, a reproducible run command and an explanation of why this benchmark cannot predict network restore time.
