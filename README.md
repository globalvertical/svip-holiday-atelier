# GLOBAL VERTICAL — SVIP Holiday Atelier

A single-page, build-free Christmas gacha experience for **GLOBAL VERTICAL**.
The page is a rich interactive scene: a custom Christmas capsule cabinet, a photographic Santa host, Dasher and the sleigh, a decorated Christmas tree, three velvet stockings, continuous snow and an English Christmas carol soundtrack. Spin the cabinet for one of twenty international logistics privileges, then download a print-ready SVIP holiday card.

All interaction and styling are delivered by `index.html`; the brand artwork and two MP3 carols sit alongside it as ordinary local assets. There are no external CDNs, no webfonts, no third-party audio services and no runtime network calls beyond the site's own files.

---

## Live site

The published site is available at:

**https://globalvertical.github.io/svip-holiday-atelier/**

Use this cache-busting link when checking a new release in WeChat or another embedded browser:

**https://globalvertical.github.io/svip-holiday-atelier/?v=20261214**

Repository: **https://github.com/globalvertical/svip-holiday-atelier**

---

## Repository structure

```text
.
├── index.html                         # Page: HTML, inline CSS and inline JS
├── README.md
├── .nojekyll                          # GitHub Pages bypass marker
└── assets/
    ├── logo-placeholder.svg           # Original transparent GLOBAL VERTICAL logo
    ├── brand/
    │   ├── global-vertical-logo-gold.png  # Champagne-gold logo used on dark sections
    │   ├── global-vertical-mark.png       # Square emblem for capsule stickers
    │   └── santa-claus.jpg               # Supplied Santa portrait
    └── music/
        ├── jingle-bells.mp3
        └── we-wish-you-a-merry-christmas.mp3
```

`assets/logo-placeholder.svg` keeps its original filename and contains the transparent company logo supplied for this campaign. Every logo in the header, footer and dialogs now has a direct image `src` instead of waiting for JavaScript to hydrate it. The same applies to the Santa portrait. The brand mark therefore appears even if a script is delayed, blocked or fails on a particular mobile webview. The gold wordmark/globe files in `assets/brand/` are the versions used on the dark page; the original transparent logo remains available as the source asset.

---

## Deploy to GitHub Pages

1. Sign in to GitHub as **globalvertical**.
2. Create a new **public** repository named **`svip-holiday-atelier`** (or use the existing repository).
3. Upload the site, preserving this structure:
   - `index.html`
   - `README.md`
   - `.nojekyll`
   - `assets/` (including `assets/brand/` and `assets/music/`)
4. If the uploader hides dotfiles or folder trees, use **Add file → Create new file** for `.nojekyll` (empty) and create the folders/files individually. GitHub's **Upload files** dialog also accepts dragging the `assets` folder.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select **Branch: `main`** and **Folder: `/ (root)`**, then **Save**.
8. Wait for the deployment to finish (usually 1–2 minutes), then open the URL above with `?v=20261214` to bypass old embedded-browser caches.

`index.html`, `README.md` and `.nojekyll` sit at the repository root. The site is already built; no build tool or additional dependency is required for hosting.

---

## Experience features

- **Christmas scene direction** — deep pine, midnight, wine, champagne gold, aurora and frost palette; premium editorial typography, fine guilloché, frosted-glass and brass detailing.
- **Personified Santa** — the supplied photographic Santa portrait is used as a colour-graded key visual, with a circular cameo on phone screens and a larger feathered portrait on desktop.
- **Complete festive cast** — Santa, Dasher the reindeer, sleigh, decorated tree, three velvet stockings and animated snowfall are all present in the illustrated stage.
- **Custom capsule cabinet** — faceted glass globe, layered Christmas capsules with logo stickers, brass side rails, branded plates, gingerbread prize door, candy-cane lever, snow caps and a brass plinth.
- **Clear interaction guidance** — “Your turn” annotation, animated spin halo, Santa’s invitation, a pulsing `SPIN / 扭一扭` medallion and repeated instructions guiding visitors to the cabinet.
- **Full draw choreography** — lever pull, light pulses, bell sway, capsule drop, shell opening, gold particle burst and a card flip reveal.
- **Weighted, auditable rewards** — twenty unique service privileges; total weight exactly 100%; one singular grand prize at 1%.
- **Unique credentials** — every draw generates a new `SVIP-25-XXXX-XXXX` voucher, unique Member ID and unique card number.
- **Print-ready card export** — an offscreen 7680 × 4320 canvas at 300 DPI, delivered as PNG with a PNG `pHYs` density chunk. A JPG backup download is also available. The finished card is a rounded premium-card composition with a transparent gold logo, Santa cameo, reindeer medallion, Guilloche security lines, microlettering, metal chip, holographic foil seal, and no QR codes or barcodes.
- **Brand-first rendering** — the company logo and Santa portrait are ordinary local images with real `src` attributes. They are not dependent on JavaScript hydration or multi-megabyte data URIs, so they remain visible on every phone, desktop browser and embedded webview.
- **Phone-specific art direction** — below 640px the layout becomes a left-set editorial column: one full-width gold call to action, a compact 20 / 1% / 100% proof strip and a calm vertical tableau of Santa cameo, glowing tree, sleigh, centred cabinet and stockings. Tiny overlapping labels, the large Santa hat and the floating “turn” annotation are removed on phones. On desktop the original two-column hero and full scene remain.
- **English Christmas soundtrack** — two public-domain carols, “Jingle Bells” and “We Wish You a Merry Christmas”, performed by the United States Air Force Band of Mid-America. The MP3 files are served as local assets and play as a looping playlist. A dedicated header control pauses/plays the music, independently of the ambient sound effects.
- **Autoplay with a graceful invitation** — on load the page asks the browser to start the music immediately. Desktop browsers that permit audible autoplay begin at once. When a browser blocks audible autoplay, phones show a compact gold “Hear the Christmas carols” invitation inside the hero, while larger screens show a small bottom invitation. Any first tap/click/keypress, either invitation or the header music button starts the same playlist. This is the strongest behaviour web browsers allow without an interaction.
- **WeChat-aware audio** — the soundtrack uses direct local MP3 files (not data/blob media), listens for `WeixinJSBridgeReady`, attempts WeChat's `getNetworkType` bridge handshake and has explicit `touchend` handlers on the music controls. This is the combination that works in WeChat's X5/WKWebView embedded browser.
- **Old-WebView friendly JavaScript** — the inline script is transpiled for Chrome 58 / Safari 11 class engines. It avoids optional chaining and other newer syntax that would stop the whole page from running on older Android or WeChat webviews. The capsule drop also has a fallback when the Web Animations API is missing.
- **Sound design** — ambient effects and draw cues are synthesised locally with the Web Audio API. Music and effects have separate controls; the effects choice is remembered in `localStorage`.
- **Accessibility and motion** — native buttons, visible focus states, ARIA labels, keyboard operation, restrained `prefers-reduced-motion` mode, adaptive canvas particle counts and separate music/effects toggles.
- **Fullscreen** — available from the header control where supported by the browser.

> **A note on the download button:** the print canvas is intentionally very large (7680 × 4320). Generation and PNG compression can take a little time, especially on a phone. A progress overlay appears during export, and the displayed button will re-enable after completion. If a device cannot allocate the full print canvas, the page reports it clearly rather than producing a low-resolution file.

---

## Reward configuration

All rewards live in the single `<script>` block in `index.html`:

```js
const PROBABILITIES = { ... };  // one weight per reward id, totals 100
const REWARDS = [ ... ];        // names, benefits, redemption notes, validity, grand flag
```

The current weights are:

| # | Reward | Weight |
|---:|---|---:|
| 1 | 100 USD Holiday Logistics Voucher | 1% |
| 2 | Free Cargo Insurance up to USD 500 | 7% |
| 3 | Free Peak-Season Space Guarantee once | 6% |
| 4 | Free Container Guarantee once | 6% |
| 5 | Free 14-Day Warehousing | 6% |
| 6 | Free 7-Day Warehousing | 6% |
| 7 | Priority Booking Slot once | 5% |
| 8 | Free Customs Documentation Review | 5% |
| 9 | Free Bill of Lading Amendment once | 5% |
| 10 | Free Certificate of Origin Handling | 5% |
| 11 | Free Fumigation Certificate Assistance | 5% |
| 12 | Free Loading & Unloading Supervision once | 5% |
| 13 | Free 30-Day Real-Time Tracking Pro Upgrade | 5% |
| 14 | Free 30-Day Dedicated Account Manager | 5% |
| 15 | Free Route Optimization Consultation | 5% |
| 16 | Free Dangerous Goods Compliance Check | 5% |
| 17 | Free Temperature-Controlled Handling Upgrade once | 5% |
| 18 | Free Last-Mile Delivery Upgrade once | 5% |
| 19 | Free Warehouse Inspection Photo Report | 4% |
| 20 | Free 30-Day Holiday Priority Support | 4% |
|  | **Total** | **100%** |

Rules enforced by the page at runtime:

- `REWARDS` must contain twenty entries.
- `PROBABILITIES` must total exactly 100.
- Exactly one reward must carry `grand: true`.
- The grand prize must carry a weight of `1`.
- Each reward has English copy, a benefit description, redemption instructions and a 12-month validity period.
- If the configuration is invalid, the spin controls are disabled and a visible configuration message is shown.

To change a weight, edit **both** the reward’s `weight` and the corresponding value in `PROBABILITIES` so they match. Keep the total at 100.

---

## Brand, logo and links

At the top of the script:

```js
const LOGO_FULL_ASSET = "assets/brand/global-vertical-logo-gold.png";
const LOGO_MARK_ASSET = "assets/brand/global-vertical-mark.png";
const SANTA_PHOTO_ASSET = "assets/brand/santa-claus.jpg";

const MUSIC_ASSET_VERSION = "20261214";
const MUSIC_JINGLE_BELLS_URL = "assets/music/jingle-bells.mp3?v=" + MUSIC_ASSET_VERSION;
const MUSIC_WE_WISH_URL = "assets/music/we-wish-you-a-merry-christmas.mp3?v=" + MUSIC_ASSET_VERSION;

const BRAND_CONFIG = Object.freeze({
  brandName: "GLOBAL VERTICAL",
  logoUrl: LOGO_FULL_ASSET,
  logoMarkUrl: LOGO_MARK_ASSET,
  cardLogoUrl: LOGO_FULL_ASSET,
  redeemUrl: "https://www.global-vertical.com/",
  shareUrl: "https://www.global-vertical.com/",
  codePrefix: "SVIP-25",
  validityMonths: 12,
  export: Object.freeze({
    width: 7680,
    height: 4320,
    dpi: 300,
    jpgQuality: 0.94
  })
});
```

- **Company name** — change `brandName` if required. Page elements marked `data-brand` are updated from this value; the HTML itself already contains the visible brand fallback.
- **Logo** — the dark sections use the transparent champagne-gold treatment. All header/footer/dialog images have a direct `src` in the HTML, so the logo appears before and even without JavaScript. To update the logo:
  1. Replace the three files under `assets/brand/` (or keep the names and overwrite them).
  2. Update `LOGO_FULL_ASSET` and `LOGO_MARK_ASSET` if the filenames change.
  3. Update the direct `src` on the four `[data-logo-full]` images in `index.html` if the filenames change.
  4. Optionally refresh `assets/logo-placeholder.svg` as the original transparent source reference.
  5. The capsule stickers use `LOGO_MARK_ASSET`; the card canvas uses `cardLogoUrl`. Both read the same file.
- **Redeem URL** — update `redeemUrl` and `shareUrl`. The page and the downloadable card both read the same value.
- **Santa portrait** — replace `assets/brand/santa-claus.jpg` (or point `SANTA_PHOTO_ASSET` at the new path). The hero portrait has a direct `src`; the card's Santa cameo loads the same asset for the canvas. A square crop of roughly 900px is ideal.
- **Voucher format** — `codePrefix` controls the fixed part of `SVIP-25-XXXX-XXXX`. The current format follows the brief.
- **Card copy** — edit the `CARD_COPY` object to change the English card typography and wording.
- **Colour tokens** — the primary palette is defined once in the `:root` CSS variables near the top of the inline stylesheet.

### Mobile layout tuning

The ≤640px art direction is isolated in the final responsive blocks of the inline stylesheet. It changes:

- hero alignment, title scale, the compact mobile lede, the gold full-width CTA and the three-cell proof strip;
- the appearance of the Santa portrait (circular medallion), the tree backdrop, the centred cabinet and the stockings below it;
- which ornaments are shown (the large hat, bells, tiny labels and the floating turn guide are hidden on phones);
- the inline “Hear the Christmas carols” invitation, which replaces the fixed bottom banner on phones.

Desktop rules above those breakpoints are deliberately left intact. Test at 390 × 844 and 430 × 932 as well as a desktop viewport after changing them.

---

## Card export specification

- Output: **7680 × 4320 px**, 16:9 premium landscape card.
- **PNG** primary download, with a **300 DPI (`pHYs`) metadata chunk** inserted into the encoded PNG.
- **JPG backup** at 94% quality with 300 DPI JFIF density where supported by the browser encoder.
- Filename: `GLOBAL_VERTICAL_SVIP_Holiday_Card_[CODE].png` / `.jpg` after brand replacement.
- Card shape: rounded, bevel-edged physical-card composition on a deep presentation surface.
- Card visuals: champagne gold foil logo top-centre, Santa cameo, reindeer medallion, wine silk ribbon, pine wreath, Guilloche rosettes, microlettering, snowflake relief, metal card chip, holographic foil seal, and international logistics line art.
- **No QR codes or barcodes are rendered on the card.**
- All required English card lines are present:
  - `SEASONAL SUPREME CARD`
  - `SVIP HOLIDAY EDITION`
  - `INTERNATIONAL LOGISTICS`
  - `Exclusive Reward: [Reward Name]`
  - `Voucher Code: [CODE]`
  - `Member ID: [ID]`
  - `Issued by GLOBAL VERTICAL`
  - `Valid Until: [DATE]`
  - `Redeem at https://www.global-vertical.com/`
  - `Happy Holidays & Smooth Deliveries Worldwide`

Example card fields in the modal include the unique voucher code, member ID, valid-until date, issue date, reward description and redemption instructions.

---

## Christmas music, sound and autoplay

### Playlist

| # | Track | Performance | Length | Rights |
|---:|---|---|---:|---|
| 1 | Jingle Bells (2020) | United States Air Force Band of Mid-America — Starlifter and Roots in Blue | 2:13 | Public domain |
| 2 | We Wish You a Merry Christmas (2020) | United States Air Force Band of Mid-America — Starlifter and Roots in Blue | 2:15 | Public domain |

Both recordings are from the ensemble’s 2020 album *The Spirit of the Season*. Source files on Wikimedia Commons:

- [Jingle Bells (2020)](https://commons.wikimedia.org/wiki/File:Jingle_Bells_(2020)_-_Starlifter_and_Roots_in_Blue_-_United_States_Air_Force_Band_of_Mid-America.mp3)
- [We Wish You a Merry Christmas (2020)](https://commons.wikimedia.org/wiki/File:We_Wish_You_a_Merry_Christmas_(2020)_-_Starlifter_and_Roots_in_Blue_-_United_States_Air_Force_Band_of_Mid-America.mp3)

The tracks are encoded as 44.1 kHz stereo MP3 at 80 kbps and shipped as local files under `assets/music/`. They are streamed from the same origin as needed; they are not fetched from Wikimedia at runtime, and there are no third-party audio requests. The two-song playlist loops.

### Controls

- **Music button** in the header: `Play music` when blocked or paused, `Music on` while playing. Pressing it starts, pauses or resumes the carols. When playing, the button shows a small animated equaliser.
- **Effects button** in the header: independently enables or mutes the synthesised ambient effects and draw sounds. That preference is kept in `localStorage`.
- **Phone invitation:** when a phone browser blocks audible autoplay, a compact “Hear the Christmas carols” bar appears in the hero beside a round note icon. Tapping it (or the header music icon) starts the playlist.
- **Desktop / tablet invitation:** when blocked, a small bottom banner reads “Christmas music — Tap anywhere to play / 点击任意处播放”. It disappears as soon as the music starts.
- Any first tap/click/keypress outside the music controls also starts the playlist; the header and invitation controls call the player directly.
- The music automatically advances from Jingle Bells to We Wish You a Merry Christmas and loops back to the beginning. A polite ARIA live status announces each track for assistive technology.

### Why one tap may be required

Modern browsers — Safari on iPhone/iPad, Chrome on Android, and many desktop browsers without a prior media-engagement history — deliberately block audible autoplay until a user gesture. A website cannot bypass that policy. WeChat's embedded browser adds further quirks.

The page therefore does all of the following:

1. tries to start the first track immediately on load, with a gentle fade-in; the audio element also carries `autoplay`;
2. listens for WeChat's `WeixinJSBridgeReady`, and when `WeixinJSBridge` exists, performs the `getNetworkType` bridge handshake before asking for playback;
3. uses direct local MP3 URLs rather than data/blob media, which is materially more reliable inside X5/WKWebView;
4. handles `touchend` on the music controls as well as `click` and keyboard activation;
5. if the browser still blocks sound, shows the inline (phone) or bottom (desktop/tablet) invitation and starts the playlist on the first gesture.

A play attempt can stay pending in some embedded webviews; the player deliberately times out its attempt lock so later taps are never ignored. The music controls therefore remain live even after several blocked attempts.

### Customising the soundtrack

The two tracks live in the `MUSIC_TRACKS` array in the inline script and in the initial `<audio>` `src` attribute. To change the music:

1. Replace `assets/music/jingle-bells.mp3` and/or `assets/music/we-wish-you-a-merry-christmas.mp3`.
2. Bump `MUSIC_ASSET_VERSION` in the inline script and the `?v=` value on the `<audio>` element so embedded browsers fetch the new file.
3. Update the `title`, `credit` and `durationLabel` fields in `MUSIC_TRACKS`.
4. Adjust `TARGET_VOLUME` in the `Music` module for a different background level (currently `0.36`).

The playlist logic is intentionally simple: two tracks, automatic advance, loop, one shared pause/resume control. The files are local, so changing them does not introduce a third-party request.

### Motion sensitivity

- The page respects `prefers-reduced-motion` at load and on change. Animation-heavy sequences are shortened, snow is rendered without continuous motion, and the card preview appears without a 3D flip.
- Snow and particle counts adapt to viewport size and processor count.
- Music is unaffected by the reduced-motion preference; it has its own explicit play/pause control.

---

## Local preview

A plain double-click of `index.html` may still work visually, but browsers restrict Web Audio, canvas images and local media on `file://`. For a clean local test use any static server:

```bash
# Python 3
python -m http.server 8080

# or Node
npx serve .
```

Then open `http://127.0.0.1:8080/`.

The page HTML/CSS/JS is approximately **1.0 MB**. The brand images are about 0.4 MB total, and each 80 kbps MP3 is about 1.3 MB; audio loads separately and is cached by the browser. This is intentionally smaller and more reliable on mobile than embedding audio as data URIs.

No server-side code is involved. The draw is performed locally in the browser; no personal data is transmitted or stored on a server.

---

## Notes

- The GLOBAL VERTICAL logo and the supplied Santa portrait are brand-provided assets used for this campaign. Confirm the usage rights and final service terms with the company before publishing.
- The two Christmas recordings are performances by the United States Air Force Band of Mid-America, released into the public domain. They are shipped as local assets; retain the credit line and the public-domain provenance if the page is reused.
- The page is built to run on current desktop browsers and older mobile webviews: JavaScript syntax is transpiled for Chrome 58 / Safari 11-class engines, brand and Santa images have direct `src` attributes, and the capsule animation has a fallback when Web Animations is unavailable.
- WeChat and other embedded browsers can cache pages aggressively. Use a versioned link such as `?v=20261214` when verifying a deployment.
- All typography is drawn from system serif/sans-serif/monospace stacks; no external or unlicensed webfonts are requested.
- The page intentionally has no third-party runtime calls, analytics or trackers. The only outbound links are the public website and licence/source references in this README.
