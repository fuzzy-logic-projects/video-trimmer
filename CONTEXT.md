# Context

## Goal
A website that trims videos precisely and fast, entirely on the user's device.

## Rules
- Video data must never leave the browser: no uploads, no analytics, no third-party requests.
- Two steps: (1) trim, (2) optional compression.
- Plain HTML/CSS/JS, no build step.

## Files
- `public/index.html`: all UI and logic
- `public/vendor/mediabunny.min.js`: Mediabunny 1.66.8 (global `Mediabunny`)
- `wrangler.jsonc`: Cloudflare static assets config

## Cut modes
- `exact`: re-encodes the selected range (`run()`).
- `fast` (Instant): moves the start back to the previous keyframe and copies. Duration can be longer than selected.
- `smart`: `smartCut()` re-encodes from the start to the next keyframe, then copies the rest. Parameter sets are kept in-band so both encodes can be joined. Falls back to `exact` on failure.

## Auto recommendation
Cannot decode: Instant. H.264 and file up to 1 GB: Smart cut. Otherwise: Exact. The 1 GB limit is an untested estimate.

## Known limits
- Smart cut: H.264 only, needs a keyframe inside the clip, builds output in memory, end may run a few frames long, seam may not play in every player.
- Exact and compress write to OPFS temp files (`clip.tmp`, `small.tmp`) when available, else memory.
- Compressing after Exact re-encodes twice.

## Status
Owner tested the three cut modes and Smart cut worked well. Auto recommendation and this standalone packaging are untested.

## Ideas
HEVC smart cut, larger-file support for smart cut, offline (PWA) support.
