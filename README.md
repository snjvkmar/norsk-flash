# Norsk flash (offline PWA)

Files: index.html, sw.js, manifest.webmanifest, three icons, _headers. No build step.

## Deploy on Cloudflare Pages (no code, about 3 minutes)
1. Cloudflare dashboard: Workers & Pages > Create > Pages > Upload assets.
2. Name the project (it becomes name.pages.dev), then drag in the contents of this folder (or the unzipped zip). Deploy.
3. Open the address in Safari on the iPhone and wait for the page to load once while online.
4. Share > Add to Home Screen. Open it from the new icon. It now works with no connection.

## Command line alternative
npx wrangler pages deploy . --project-name norsk-flash

## Updating later
Edit index.html, change VERSION in sw.js (for example norsk-flash-v2), upload again. Open the app twice while online to see the change.
