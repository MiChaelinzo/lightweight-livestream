# Product steering

## Product
LightStream is a lightweight desktop livestreaming launcher for older PCs. It orchestrates FFmpeg, prioritizes low resource use, and supports RTMP/RTMPS and SRT destinations.

## Audience and product priorities
- Optimize for users with older or resource-constrained computers.
- Prefer clear, safe defaults and explicit opt-in for features that can affect a live stream.
- Make local testing possible without publishing a stream (`--test-local`).
- Be precise about platform support and verification; do not imply that unverified hardware, operating systems, or release artifacts have been tested.

## Safety principles
- Treat stream keys and other credentials as secrets: never log, persist, or include them in diagnostics.
- Avoid starting or modifying a live stream without explicit user action.
- Preserve backwards compatibility where practical and document behavior changes.
