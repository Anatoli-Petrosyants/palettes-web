# palettes-web — Palettes Lab

Static site for **palettes.anatolipetrosyants.dev**, served by GitHub Pages.

- `p.html` — the Palette Links landing page (`/p#v=1&c=RRGGBB-RRGGBB…`). The colours travel in the
  URL fragment, which is never sent to the server. Its parsing rules match the iOS and
  Android apps' `PaletteLink`: format version `1`, 1–64 colours, each exactly six hex digits.
- `.well-known/apple-app-site-association` — lets the iOS app open `/p` links directly.
- `.well-known/assetlinks.json` — lets the Android app open `/p` links directly. The fingerprint is the
  Play **app signing** certificate (Play Console → App signing), not the upload key.
- `.nojekyll` — required so GitHub Pages publishes the `.well-known` folder.

After deploying, check Apple's cached copy:
`https://app-site-association.cdn-apple.com/a/v1/palettes.anatolipetrosyants.dev`
