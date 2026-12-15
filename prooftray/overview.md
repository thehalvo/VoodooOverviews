# Prooftray

Build a browser based proofing room for a freelance illustrator. A customer circles a crooked wheel on a bicycle drawing. Three versions later I should still know which wheel they meant and which exact drawing they approved.

## A complete job

An illustrator creates a job, uploads a PNG, names the proof and invites one reviewer by copying a private link. The reviewer opens it on a phone, taps a point, writes a comment and submits it. The illustrator sees the comment on the desktop, replies, uploads a revision and marks the thread addressed. Approval always names a specific version.

The opening screen shows the job title, current version, a large image and unresolved comments. On a phone use a bottom sheet for comments. On desktop place the thread list beside the canvas. Number pins by creation order. Selecting a pin scrolls to the thread and focuses its heading. Provide a keyboard alternative using arrow keys to move a crosshair. A comment can also apply to the whole image.

## Image coordinates and versions

Accept PNG and JPEG up to 15 MB and 24 million decoded pixels. Verify the actual format, apply orientation, strip metadata and generate a display image and thumbnail in a bounded worker. Keep uploads in private storage. Do not publish a version until both derivatives exist.

Store points as fractions of oriented image width and height, measured from the upper left. Reject points outside the image including letterboxing. Pin positions must survive zoom, resize and rotation. Threads stay attached to their original version. Compare any two versions side by side with independent pins. Carrying a thread forward requires choosing a new point and preserves a link back to the old thread.

## Service and permissions

Use a TypeScript web client, a Python API, PostgreSQL and private object storage. Give jobs, versions, invites, threads, replies and approvals separate identifiers. Ownership is checked on every read, write and image request. An invite is restricted to one job, expires after seven days and can be revoked immediately. Store only a hash of the invite secret. Exchange it for a scoped session and remove it from the address bar. Exclude secrets and artwork from logs.

Only the owner may upload, resolve, archive or revoke. Reviewers can comment and approve. Ask for explicit confirmation with the version number and a thumbnail. In one transaction check that the version is still current and record the reviewer, time and image digest. A later upload needs fresh approval. Retried submissions with the same operation identifier return the original result.

## Edge cases that matter

- If a new proof appears during approval, keep the old discussion visible and ask the reviewer to open the new version.
- If image processing fails, keep the previous proof current and offer another upload.
- If the connection drops while writing, preserve the unsent comment in memory and offer Retry. Clear it on sign out.
- If the link expires, disclose no job title, customer name or thumbnail.

## Release test

Upload a portrait JPEG with orientation metadata. Place a pin one quarter across and halfway down. Verify its location on a narrow phone, a wide monitor and after zooming to 300 percent. Approve version one from two tabs and confirm exactly one approval. Upload version two, revoke the link and confirm all private reads stop.

Leave payments, vector editing, email delivery and live cursors out of the first release.
