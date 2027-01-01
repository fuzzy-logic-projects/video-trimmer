# Video Trimmer

Trim and compress videos in your browser. The video is never uploaded.

**Live site:** https://video-trimmer.nikhilfirst.workers.dev/

For the best experience, use Google Chrome on a computer.

- Exact, Smart cut (experimental, H.264) and Instant trimming
- Optional compression down to 144p
- Recommends a cut mode for each video
- Keyboard shortcuts, including Shift + Enter to trim and save
- Editable file names with optional timestamps
- Choose a save folder (where the browser supports it)

## Run locally
    npx serve public

## Deploy
Cloudflare Workers, using `wrangler.jsonc`. Deploy command: `npx wrangler deploy`.

## License
This app is free and should not be used to make money. Use it for anything, including work, and modify it freely, but do not sell it or any modified version (see `LICENSE`). The bundled [Mediabunny](https://github.com/Vanilagy/mediabunny) library is MPL-2.0 (see `public/vendor`).
