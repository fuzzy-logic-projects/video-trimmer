# Video Trimmer

Trim and compress videos in your browser. The video is never uploaded.

- Exact, Smart cut (experimental, H.264) and Instant trimming
- Optional compression down to 144p
- Recommends a cut mode for each video

## Run locally
    npx serve public

## Deploy
Cloudflare Workers, using `wrangler.jsonc`. Deploy command: `npx wrangler deploy`.

## License
MIT. The bundled [Mediabunny](https://github.com/Vanilagy/mediabunny) library is MPL-2.0 (see `public/vendor`).
