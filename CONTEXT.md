# Video Trimmer: Context

## What it is
A website that trims and optionally compresses videos entirely in the browser. All processing happens on the user's device.

## Hosting and deployment
- Source code: a public GitHub repository.
- Hosting: Cloudflare Workers, static assets only.
- Deploy: Cloudflare is connected to the repository. A commit to `main` triggers `npx wrangler deploy`.
- `wrangler.jsonc` sets the project name, serves `./public`, and includes `"workers_dev": true` to keep the `workers.dev` address on.

## Files
- `public/index.html`: all UI, styles and logic
- `public/vendor/mediabunny.min.js`: Mediabunny 1.66.8 video library (MPL-2.0)
- `wrangler.jsonc`, `README.md`, `LICENSE` (free to use and modify, not for sale), `CONTEXT.md`

## How it works
1. The user picks a file. It is read locally; the preview uses an in-memory blob URL.
2. The app reads codec, duration, size and frame rate, then recommends a cut mode.
3. The user sets start and end by dragging the timeline handles or typing times. "Tiny step back/forward" moves about one frame, and "Play selection" plays the chosen part.
4. Step 1, Trim. Step 2, Compress (optional), which works on the trimmed clip.
5. The result is saved with a normal browser download.

If start and end cover the whole video, Trim passes the original file through.

## Cut modes
- **Smart cut** (`smartCut()`): re-encodes from the start to the next keyframe, copies the rest and copies audio. H.264 only. Falls back to Exact if it fails.
- **Exact** (`run()`): re-encodes the selected range, using hardware encoding where available.
- **Instant** (`run()`): moves the start back to the previous keyframe and copies, so the clip can be longer than selected.

## Recommendation rules
- Browser cannot decode the video: Instant
- H.264 and file up to 1 GB: Smart cut
- Otherwise: Exact

The 1 GB limit is an untested estimate.

## Compression
Options are 1080p down to 144p, limited to below the source resolution, with an estimated size.

## Output and storage
MP4 by default, WebM if the browser cannot keep the audio in MP4 (Exact, Instant and Compress). Exact, Instant and Compress use temporary browser storage (OPFS) when available, else memory. Smart cut uses memory.

## Rules for changes
- Keep all video processing on the device and serve all files from the site itself.
- Plain HTML, CSS and JavaScript.
- Plain language for a general audience.
- Dropdown options are "Exact", "Smart cut" and "Instant", each explained below.
- Buttons highlight on hover and shrink slightly on click.

## Known limits
- Smart cut needs a keyframe inside the clip, may run a few frames past the end, and its join may not play in every player.
- Large files can run out of memory.
- Compressing after Exact re-encodes twice.

## Time entry and shortcuts
- The label is "Start From - End At". Each time has digit-only boxes (HH, MM, SS, milliseconds) that auto-advance. The first box is focused after upload.
- Ctrl/Cmd + O uploads, Space plays or pauses the selection, Enter trims (or presses a focused button), Tab and Shift + Tab move between boxes.
- The shortcuts are listed under "Learn Shortcut Keys".
- Tab on the last "End At" box loops back to the first "Start From" box.

## Saving
- "Choose save folder" (shown only where the browser supports `showDirectoryPicker`) stores the folder handle in IndexedDB. Chrome asks for access as needed.
- If the folder is missing, the app asks for a different one. Existing files are not overwritten: a number is added to the name.
- With no folder chosen, or after "Use default Downloads", files go to the normal download folder.
- The homepage recommends Google Chrome on a computer.

## File names and extra shortcut
- Saved name: `<name>_HH_MM_SS-HH_MM_SS.<ext>`, using the selected times. `_` replaces `:`, which Windows does not allow. Compressed files add the quality, such as `_360p`.
- `<name>` starts as the original file name and can be edited. "Add timestamps" (ticked by default) turns the times off.
- Shift + Enter trims and then saves.
- The homepage has a "How it works and your privacy" section with a link to the source code. Keep it accurate when behaviour changes.
