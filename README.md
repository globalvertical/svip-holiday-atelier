# GLOBAL VERTICAL — SVIP Holiday Atelier

A single-page, build-free Christmas gacha experience for **GLOBAL VERTICAL**.
The page is a self-contained interactive scene: a custom Christmas capsule cabinet, a photographic Santa host, Dasher and the sleigh, a decorated Christmas tree, three velvet stockings, continuous snow and an English Christmas carol soundtrack. Spin the cabinet for one of twenty international logistics privileges, then download a print-ready SVIP holiday card.

Everything runs in the browser. There are no build steps, no external CDNs, no webfonts and no runtime image or audio requests.

---

## Live site

The published site is available at:

**https://globalvertical.github.io/svip-holiday-atelier/**

Repository: **https://github.com/globalvertical/svip-holiday-atelier**

---

## Repository structure

```text
.
├── index.html                     # Complete single-file experience (HTML + CSS + JS + embedded music)
├── README.md
├── .nojekyll                      # Required so GitHub Pages serves files verbatim
└── assets/
    └── logo-placeholder.svg       # Transparent GLOBAL VERTICAL logo asset
```

The filename `assets/logo-placeholder.svg` is retained for compatibility with the original brief. It now contains the supplied transparent GLOBAL VERTICAL logo. The live page also embeds that logo as a base64 data URI so it renders even if the page is opened on its own.

---

## Deploy to GitHub Pages

1. Sign in to GitHub as **globalvertical**.
2. Create a new **public** repository named **`svip-holiday-atelier`**. Do not add a README, `.gitignore` or licence during creation if you plan to upload the supplied files.
3. Upload the four delivered files, preserving the folder structure:
   - `index.html`
   - `README.md`
   - `.nojekyll`
   - `assets/logo-placeholder.svg`
4. If the GitHub web uploader hides dotfiles, use **Add file → Create new file**, name it exactly `.nojekyll`, leave it empty and commit.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select **Branch: `main`** and **Folder: `/ (root)`**, then **Save**.
8. Wait for the first deployment to finish (usually 1–2 minutes), then open:
   **https://globalvertical.github.io/svip-holiday-atelier/**

`index.html` and `README.md` sit at the repository root, and every asset path is relative. No build tool or additional dependency is required.

---

## Experience features

- **Christmas scene direction** — deep pine, midnight, wine, champagne gold, aurora and frost palette; premium editorial typography, fine guilloché, frosted-glass and brass detailing.
- **Personified Santa** — the supplied photographic Santa portrait is embedded as a transparent, colour-graded key visual.
- **Complete festive cast** — Santa, Dasher the reindeer, sleigh, decorated tree, three velvet stockings and animated snowfall are all present in the illustrated stage.
- **Custom capsule cabinet** — faceted glass globe, layered Christmas capsules with logo stickers, brass side rails, branded plates, gingerbread prize door, candy-cane lever, snow caps and a brass plinth.
- **Clear interaction guidance** — “Your turn” annotation, animated spin halo, Santa’s invitation, a pulsing `SPIN / 扭一扭` medallion and repeated instructions guiding visitors to the cabinet.
- **Full draw choreography** — lever pull, light pulses, bell sway, capsule drop, shell opening, gold particle burst and a card flip reveal.
- **Weighted, auditable rewards** — twenty unique service privileges; total weight exactly 100%; one singular grand prize at 1%.
- **Unique credentials** — every draw generates a new `SVIP-25-XXXX-XXXX` voucher, unique Member ID and unique card number.
- **Print-ready card export** — an offscreen 7680 × 4320 canvas at 300 DPI, delivered as PNG with a PNG `pHYs` density chunk. A JPG backup download is also available. The finished card is a rounded premium-card composition with a transparent gold logo, Santa cameo, reindeer medallion, Guilloche security lines, microlettering, metal chip, holographic foil seal, and no QR codes or barcodes.
- **English Christmas soundtrack** — two public-domain carols, “Jingle Bells” and “We Wish You a Merry Christmas”, performed by the United States Air Force Band of Mid-America. Both MP3s are embedded in the single HTML file and play as a looping playlist. A dedicated header control pauses/plays the music, independently of the ambient sound effects.
- **Autoplay with a graceful invitation** — on load the page asks the browser to start the music immediately. Desktop browsers that permit audible autoplay begin at once; browsers that follow a user-gesture policy show a discreet gold “Christmas music — tap anywhere to play” invitation. Any first tap/click/keypress, the invitation or the header music button starts the same playlist. This is the strongest behaviour web browsers allow without an interaction.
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
const LOGO_FULL_DATA_URI = "data:image/png;base64,...";
const LOGO_MARK_DATA_URI = "data:image/png;base64,...";
const SANTA_PHOTO_DATA_URI = "data:image/jpeg;base64,...";

const BRAND_CONFIG = Object.freeze({
  brandName: "GLOBAL VERTICAL",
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

- **Company name** — change `brandName` if required. Page elements marked `data-brand` are updated from this value.
- **Logo** — the layout uses a transparent champagne-gold reverse treatment for dark-background legibility. The original transparent logo file is in `assets/logo-placeholder.svg`. To update the logo:
  1. Replace `assets/logo-placeholder.svg` with your transparent SVG/PNG asset.
  2. Replace the base64 value in `LOGO_FULL_DATA_URI` with a base64 data URI of the new logo, and rebuild the page (or edit the inline string directly).
  3. Replace `LOGO_MARK_DATA_URI` with a square crop of the emblem for the capsule stickers.
- **Redeem URL** — update `redeemUrl` and `shareUrl`. The page and the downloadable card both read the same value.
- **Santa portrait** — replace the base64 value in `SANTA_PHOTO_DATA_URI` with the new transparent/brand-supplied image. The page-level portrait and the card’s Santa cameo use this one asset.
- **Voucher format** — `codePrefix` controls the fixed part of `SVIP-25-XXXX-XXXX`. The current format follows the brief.
- **Card copy** — edit the `CARD_COPY` object to change the English card typography and wording.
- **Colour tokens** — the primary palette is defined once in the `:root` CSS variables near the top of the inline stylesheet.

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

The tracks are encoded as 44.1 kHz stereo MP3 at 80 kbps, embedded as base64 data URIs inside `index.html`, and decoded locally. They are not fetched from Wikimedia at runtime; there are no third-party audio requests. The two-song playlist loops.

### Controls

- **Music button** in the header: `Play music` when blocked or paused, `Music on` while playing. Pressing it starts, pauses or resumes the carols. When playing, the button shows a small animated equaliser.
- **Effects button** in the header: independently enables or mutes the synthesised ambient effects and draw sounds. That preference is kept in `localStorage`.
- An **invitation** appears above the bottom edge only when the browser has blocked audible autoplay. It displays “Christmas music — Tap anywhere to play / 点击任意处播放”. The invitation or any first interaction starts the playlist. Once started, the invitation disappears.
- The music automatically advances from Jingle Bells to We Wish You a Merry Christmas and loops back to the beginning. A polite ARIA live status announces each track for assistive technology.

### Why one tap may be required

Modern browsers — Safari on iPhone/iPad, Chrome on Android, and many desktop browsers without a prior media-engagement history — deliberately block audible autoplay until a user gesture. A website cannot bypass that policy.

The page therefore:

1. tries to start the first track immediately on load, with a gentle fade-in;
2. if the browser permits it, starts automatically with no prompt;
3. if the browser blocks it, shows the gold music invitation and starts the playlist on the first tap, click or keypress (or on the header music button).

A quiet invitation is the most reliable cross-browser way to give every visitor the soundtrack while respecting the platform’s autoplay rules.

### Customising the soundtrack

The two tracks live in the `MUSIC_TRACKS` array in the inline script. Their base64 payloads are supplied by `MUSIC_JINGLE_BELLS_DATA_URI` and `MUSIC_WE_WISH_DATA_URI`. To change the music:

1. Replace the source MP3s used by the build, or replace those two data URIs directly in `index.html`.
2. Update the `title`, `credit` and `durationLabel` fields in `MUSIC_TRACKS`.
3. Adjust `TARGET_VOLUME` in the `Music` module if a different background level is wanted (the current target is `0.36`).

The playlist logic is intentionally simple: two tracks, automatic advance, loop, one shared pause/resume control.

### Motion sensitivity

- The page respects `prefers-reduced-motion` at load and on change. Animation-heavy sequences are shortened, snow is rendered without continuous motion, and the card preview appears without a 3D flip.
- Snow and particle counts adapt to viewport size and processor count.
- Music is unaffected by the reduced-motion preference; it has its own explicit play/pause control.

---

## Local preview

A plain double-click of `index.html` usually works because everything is embedded, though some browsers restrict Web Audio or Canvas image loading on `file://`. For a clean local test use any static server:

```bash
# Python
python -m http.server 8080

# Node (if installed)
npx serve .
```

Then open `http://127.0.0.1:8080/`. The published single-file page is approximately **5.1 MB** because the two carols are embedded; it may take a moment to arrive on a slow mobile connection, after which all interaction and music are local.

No server-side code is involved. The draw is performed locally in the browser; no personal data is transmitted or stored on a server.

---

## Notes

- The GLOBAL VERTICAL logo and the supplied Santa portrait are brand-provided assets embedded for this campaign. Confirm the usage rights and final service terms with the company before publishing.
- The two Christmas recordings are performances by the United States Air Force Band of Mid-America, released into the public domain. They are embedded for convenience; retain the credit line and the public-domain provenance if the page is reused.
- All typography is drawn from system serif/sans-serif/monospace stacks; no external or unlicensed webfonts are requested.
- The page intentionally has no runtime network calls, third-party scripts, analytics or trackers. The only outbound links are the public website and licence/source references in this README.
