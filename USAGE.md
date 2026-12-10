# podsub.link Usage Reference

podsub.link is a static website with two pages. The generator page (`index.html`) turns a podcast RSS feed URL into a shareable link. The subscription page (`buttons.html`) takes that link and shows one button per podcast app, plus the raw feed URL and a QR code. There is no backend and no server-side configuration.

## Quick Start

```bash
npm install
npm run dev
```

Open `http://localhost:3000/`, paste a feed URL such as `https://example.com/podcast/feed.xml`, and click the generate button. The page shows a shareable link of the form:

```
http://localhost:3000/buttons.html?feed=https%3A%2F%2Fexample.com%2Fpodcast%2Ffeed.xml
```

Open that link to see the subscription page.

## Installation

Prerequisites: Node.js and npm.

```bash
npm install
```

This installs the build-time dev dependencies `archiver`, `clean-css`, `html-minifier-terser` and `terser`. The development server uses only Node built-ins. In the browser, both pages load QRCode.js from cdnjs.cloudflare.com, and the Font Awesome icon stylesheet, so a network connection is needed for QR codes and icons.

## npm Scripts

| Script | Command | What it does |
|---|---|---|
| `npm run dev` | `node scripts/serve.js` | Serves the site from `src/` on port 3000 (or `PORT`). |
| `npm run build` | `node scripts/build.js` | Minifies the site into `build/` and writes `app.zip`. |
| `npm run clean` | `rm -rf build/*` | Empties `build/`. |
| `npm run lint` | `echo` | Prints "No linting configured". |
| `npm test` | `echo` | Prints "No tests configured". |

None of these scripts take positional arguments.

## Configuration

| Setting | Where | Default | Meaning |
|---|---|---|---|
| `PORT` | environment variable read by the dev server | `3000` | Port for `npm run dev`. |
| `theme` | browser `localStorage` | `light` | `light` or `dark`; set by the theme toggle button on both pages. |
| `lastUsedPlatform` | browser `localStorage` | `apple` | Last clicked platform; that button is shown first on the subscription page. |
| `customUrlScheme` | browser `localStorage` | empty | URL template for the Custom button; must contain `{URL}`. |

Example with another port:

```bash
PORT=8080 npm run dev
```

The dev server prints `Development server running at http://localhost:<port>` and `Serving files from src/ directory`.

## Dev Server Behaviour

`scripts/serve.js` maps `/` to `src/index.html`. For any other path it uses the file under `src/` if it exists there, and otherwise looks relative to the project root. Query strings are ignored when resolving files. A missing file returns HTTP 404 with the body `File not found`. Known MIME types: html, js, css, json, png, jpg, gif, svg, ico; anything else is served as `text/plain`.

## Generator Page

1. Paste a feed URL into the input. The generate button stays disabled until the URL passes validation; an invalid non-empty value shows a validation message.
2. Click generate. A missing scheme is added (`example.com/feed.xml` becomes `https://example.com/feed.xml`) and a malformed `https:/host` is repaired to `https://host`.
3. The page shows the shareable link (the `buttons.html` page next to the generator, with the feed in the `feed` query parameter), a copy button, and a QR code of the link. Copying shows a toast, "Shareable link copied!".
4. The clear button empties the input and hides the link and QR code.
5. The theme toggle switches light and dark, and the QR code is redrawn in the matching colours.

The generator also accepts `index.html?feed=<url>`: if the value is valid it is placed in the input; otherwise a toast says "The feed URL in the link is invalid".

### URL validation

A URL is accepted when it parses as a URL with an `http:`, `https:` or `feed:` scheme and at least one of these holds:

- the URL contains `rss`, `feed` or `podcast`
- the path ends in `.xml` or `.rss`
- the URL contains `anchor.fm/s/`, `feeds.megaphone.fm`, `simplecast.com`, `omnycontent.com`, `transistor.fm`, `acast.com`, `spreaker.com` or `libsyn.com`

Examples:

| Input | Accepted |
|---|---|
| `https://example.com/podcast/feed.xml` | yes |
| `https://feeds.simplecast.com/abc123` | yes |
| `https://example.com/episodes` | no |
| `ftp://example.com/feed.xml` | no |

## Subscription Page

Open `buttons.html?feed=<url-encoded feed URL>`. The page shows:

- One button per platform, listed in the table below. The platform you last clicked moves to the front; Custom is always last.
- A Feed URL section with the raw feed URL, a copy button ("RSS Feed URL copied!") and a QR code of the feed URL.
- A theme toggle.

Buttons open the app's deep link in a new tab. Hovering over the Apple Podcasts button shows the title "(may not work on all devices)".

| Platform | Deep link built from feed URL |
|---|---|
| Apple Podcasts | `podcast:<feed>` |
| Overcast | `overcast://x-callback-url/add?url=<encoded feed>` |
| Pocket Casts | `pktc://subscribe/<encoded feed without http(s)://>` |
| Downcast | `downcast://<feed without http(s)://>` |
| Custom | your template with `{URL}` replaced by the raw feed URL |

Platforms other than these five are only reachable through the Custom button.

### Custom app

Initially the Custom button reads "Configure". Clicking it opens a configuration panel with a text field. Enter a URL template that contains `{URL}`, for example:

```
myapp://subscribe?url={URL}
myapp://feed/{URL}
myapp://add?feed={URL}
```

Saving stores the template in `localStorage` (`customUrlScheme`) and shows the Custom button, with an edit icon beside it to change the template. The feed URL is inserted as is, without encoding. The template applies to every feed in that browser.

### Feed URL handling

On load the page decodes the `feed` parameter, repairs `https:/host` to `https://host`, adds `https://` if no scheme is present, and validates it with the same rules as the generator.

## Building for Production

```bash
npm run build
```

The build processes `buttons.html`, `index.html`, `app.js`, `styles.css` and `buttons.js` from `src/`: HTML is minified with inline JS and CSS, JS with terser, CSS with clean-css. Output goes to `build/` (created if missing), and each file logs `Minified <file> -> build/<file>`. Then everything in `build/` is zipped to `app.zip` in the project root and the script logs `Packaged distribution into app.zip`.

Deploy the contents of `build/`, or unzip `app.zip`, on any static host. Both pages must sit in the same directory because the generator links to `buttons.html` relative to its own address.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Generate button disabled and a validation message shown | The URL failed the validation rules above. |
| Toast "Please enter a valid podcast feed URL" | The URL failed validation after the scheme was normalised. |
| Subscription page says "Error: No podcast feed URL provided. Please generate a link from the main page." | `buttons.html` was opened without a `feed` parameter. |
| Subscription page says "Error: Invalid feed URL format provided." | The `feed` parameter could not be decoded or failed validation. |
| Toast "URL scheme must include {URL} placeholder" | The custom template lacks `{URL}`. |
| Toast "Please enter a URL scheme" | The custom template field was empty on save. |
| QR area shows "QR code generation failed (library not loaded)." | The QRCode.js script from cdnjs did not load. |
| Toast "Failed to copy link" | The Clipboard API and the legacy copy fallback both failed. |

## Known issues

- `README.md` lists Castro and Podcast Addict as supported, but `buttons.js` defines no buttons for them; only Apple Podcasts, Overcast, Pocket Casts, Downcast and Custom exist.
- The Apple Podcasts web link (`podcasts.apple.com/podcast?itsct=...`) and the other `webLink` entries in `buttons.js` are defined but never used by any button.
- The build script logs errors for individual files or the zip step but does not exit non-zero.
