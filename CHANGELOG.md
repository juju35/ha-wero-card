# Changelog

## 1.15.0 - 2027-01-01

### Features
- **`animations: false`**: stops everything that moves in one card, its animations and its transitions, and keeps its states and its buttons. In YAML and in the visual editor, for the full card and the mini card. Nothing changes without it, and the reduced motion setting of the system still stops them everywhere.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.14.8 - 2026-12-10

### Fixes
- Translations: a card built while its language file was loading, before being attached to the page (masonry view, cached view, cold start of the iOS app), is redrawn once the file is in instead of staying in English. A file that fails to load is fetched again (after 1, 2, 4, 8 then 16 s), and the language picked in Home Assistant is fetched as soon as the card loads, along with the page's.
- Visual editor: option labels and choices are translated again once the language's file is in.

## 1.14.7 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.14.6 - 2026-11-27

### Fixes
- Mini card: back to the compact view when it leaves the page (another view, a conditional card hidden), like the other mini cards.

## 1.14.5 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/` (entry `src/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.14.4 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.14.3 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.14.2 - 2026-11-20

### Fixes
- The status pill is placed from the card's first frame: it was measured before Home Assistant's `<ha-card>` had laid out its content (0 px wide), so for a frame it showed on the wrong line (under the title, or beside it when it belongs under it), sometimes changing the card's height, before jumping to its place. It is now fitted once the card is drawn.
- A state update patches the card in place instead of drawing it again — the banner's picture, the Wero logo and their animations keep their nodes, the full screen QR code stays open, and the card keeps its height: a re-created card is laid out again, which can make the dashboard jump (scroll anchoring). Updates of other entities still touch nothing.
- Mini card: the header icon keeps the full card's size (40 px) on narrow cards too, as on the other ha-* mini cards (it shrank to 36 px under 300 px and 32 px under 200 px).

### Maintenance
- README: a row with the Wero logo (linking to Wero's site) under the repo's own logo, and a line saying that every option applies to both cards (except `zoom`, mini card only) and is editable in the visual editor.

## 1.14.1 - 2026-11-18

### Fixes
- Illustrated header: `auto` now follows the Home Assistant theme alone — a light theme keeps the day picture after sunset, a dark theme still shows the night one.

## 1.14.0 - 2026-11-18

### Features
- Mini card laid out like the WiFi card's: the detail and copy buttons in a column in the banner's top right corner (detail at the corner, copy under it), the scannable QR code (56 px) standing on the counter at their left, the terminal and its lamp at its left. From 300 px down the buttons go back on one line with the QR under them.
- The Wero logo as a small badge on the header icon (full and mini card), like the WiFi logo on the WiFi card; `logo: false` removes it.

## 1.13.0 - 2026-11-17

### Features
- **Illustrated header** on the full and mini cards (90 px): a shop counter with its payment terminal, a phone tapping it and the Wero logo on the counter front, over a 10 px Wero-yellow strip edge to edge. Round `mdi:qrcode` icon whose colour follows the payment status; day and night pictures (night when `sun.sun` is below the horizon or the theme is dark; `illustration_theme: day | night` forces one), animations off with reduced motion. `illustration: false` keeps the classic header.
- Optional `entity` for the payment status: « Waiting for payment » (the phone taps the terminal), « Payment received » (green tick and screen, green icon) or unavailable (grey icon).
- The compact mini card is the illustrated header alone, with the scannable QR code standing on the counter (in a white frame, day and night, under the copy and detail buttons); a tap on it opens the full screen QR code.
- **Status pill** back on the title row of every header (full and mini card, illustrated or classic): a dot and Ready, Waiting, Received or Unavailable, in the colour of the icon, placed by measurement in every language: right after the title only when the whole title and the whole label fit there, otherwise on its own line under the payee; when the label would still be cut or leave the banner above its yellow strip, and on a card of 200 px or less, only its dot shows. From 270 px down the full card's banner keeps only its yellow strip, so that the title stays whole and the pill keeps its label; the banner is now the size container of its own narrow layouts. The subtitle keeps the payee.
- Mini card: the detail button sits in the banner's top right corner (24 px, frosted), the copy button at its left on the same line, never stacked.
- README: animated captures (GIF) of the header, ready, waiting and mini card, light and dark.
- Night picture with the dark theme even while the sun is up.
- Visual editor: `entity`, `illustration` and `illustration_theme` (in the mini card's editor too); new strings in every language.

## 1.12.1 - 2026-11-14

### Fixes
- **Visual editor**: the language choice now starts with « Automatic » (translated in every language), as in the other cards' editors: it removes `language` from the YAML, so the card follows the language of Home Assistant again.

## 1.12.0 - 2026-11-12

### Features
- `show_title` option (also in the visual editor) hides the header's title, for a card placed under a section heading of its own (asked in juju35/ha-vehicle-card#72).

## 1.11.1 - 2026-11-09

### Fixes
- Translations: the cards are defined once the page's language file has arrived (at most 1.5 s; Home Assistant builds a card when its element gets defined), so the first render is already translated instead of English then redrawn; until a language file is in, a missing text reads the English one wherever the card has no fallback of its own.

## 1.11.0 - 2026-11-09

### Performance
- **Translations load on demand**: the bundle keeps English only (58 KB → 44 KB) and each other language is its own `wero-card.i18n.<lang>.js` file next to it, fetched the first time a card needs it. Home Assistant loads every dashboard resource on every dashboard, so each page used to download and parse all 22 languages to use one. Until a language file has arrived (a few milliseconds), texts fall back to English, and the cards redraw once it is there.

### Maintenance
- Build: `scripts/i18n-split.mjs` splits the built bundle and rebuilds every table from the split files to check them (the build fails on any difference); `src/` keeps every language as before.
- Release: every file of `dist/` is attached. Manual installation copies the translation files too.

## 1.10.1 - 2026-11-08

### Fixes
- The full screen QR code no longer shows a focus ring around it (a dark outline drawn by the browser, on phones in particular); Escape still closes it and the focus still returns to the QR code.

## 1.10.0 - 2026-11-08

### What's new
- The QR code image's screen reader label is translated in the 22 languages of the card and follows a language change.
- The main card's name and description in the card picker are shown in the language of Home Assistant, like the mini card's.
- Mini card: the copy button moves under the detail button in the top right corner, so the QR thumbnail sits right next to that column and lines up with the other mini cards (such as the Wi-Fi one).

## 1.9.2 - 2026-11-07

### Fixes
- Accessibility: the QR code inside the clickable "Enlarge QR code" area is hidden from screen readers, so the button is announced once by its own label; the full screen QR stays an image.

## 1.9.1 - 2026-11-07

### Changes
- Mini card: a tap on the QR thumbnail opens the QR code full screen directly (like the full card's QR), instead of switching to the full card; the detail button still does.

## 1.9.0 - 2026-11-07

### What's new
- Mini card `wero-mini-card`: the Wero logo, the title and the payee name on one row, with a small QR thumbnail and the copy button, about a quarter of the full card's height. Its detail button (top right, `zoom: false` removes it) or a tap on the thumbnail switches to the full card with the big scannable QR code; the button, or a click anywhere outside the card, brings the compact view back. On a card 200 px wide or less the thumbnail gets smaller and the copy button gives way.
- The mini card has its own visual editor (the same fields plus the detail button toggle) and its own entry in the card picker, translated in the 22 languages of the card.

### Maintenance
- Tests: compact markup, detail button and thumbnail, `zoom: false`, grid options, click outside the card, editor and translations of the mini card (41 tests in all).
- Screenshots and README: mini card (light, dark and narrow), `zoom` option and YAML example; single-file size updated to ~55 KB.

## 1.8.6 - 2026-11-04

### Documentation
- README: images and links use absolute URLs, so the screenshots, icons, badges and links display in HACS (relative paths broke there).
- README: screenshots get a display size, so cards no longer show oversized in HACS and on GitHub.

## 1.8.5 - 2026-11-04

### Changes
- Added Romanian, Danish, Swedish, Bulgarian, Russian, Ukrainian, Hungarian, Slovak, Czech, Slovenian, Latvian and Greek translations: the card and its visual editor are available in `ro`, `da`, `sv`, `bg`, `ru`, `uk`, `hu`, `sk`, `cs`, `sl`, `lv` and `el`, auto-detected from Home Assistant or forced with `language:`; the editor's language selector offers Română, Dansk, Svenska, Български, Русский, Українська, Magyar, Slovenčina, Čeština, Slovenščina, Latviešu and Ελληνικά.

### Maintenance
- Tests: the parity test covers the 12 new languages and a new test checks their resolution (`sv-FI`, `el-GR`, `cs-CZ`…) through the card and the editor (32 tests in all).
- README: languages, `language` option and translations table updated; single-file size updated to ~43 KB.

## 1.8.4 - 2026-11-01

### Fixes
- Sections dashboards: the card now takes at least 6 columns. At 4 columns the header left about 50 px to the title, which was cut in every language ("Wyśl…"); the title keeps at least 4 characters and shows its full text in a tooltip, and the copy button never shrinks.
- Copy button: a round 24 px button with a tinted background on hover; the copy button and the QR code show a clear focus ring when reached with the keyboard.
- Screen readers: "Link copied" or "Could not copy the link" is announced after a tap on the copy button (in the card's language).
- A language change no longer drops the keyboard focus from the copy button or the QR code, and giving the focus back no longer scrolls the dashboard to the card.

### Maintenance
- Biome 2.6.4 (pre-commit hook and schema), like the other cards.
- New tests: header at narrow widths, focus and hover states, screen-reader announcement, focus kept across a re-render without scrolling (31 tests in all).
- Screenshots: the script rewrites a screenshot only when its decoded pixels change, so a re-encoding alone no longer produces a screenshot commit.
- README: minimum width, keyboard use and screen-reader feedback; single-file size updated to ~36 KB.

## 1.8.3 - 2026-11-01

### Changes
- Added Italian, Dutch, European Portuguese and Polish translations: the card and its visual editor are available in Italian (`it`), Dutch (`nl`), European Portuguese (`pt`) and Polish (`pl`), auto-detected from Home Assistant or forced with `language:`; the editor's language selector offers Italiano, Nederlands, Português (Portugal) and Polski. `pt-BR` falls back to European Portuguese.

### Maintenance
- Tests: the parity test covers every language (keys, value types, placeholders, no empty value) and a new test checks the resolution of `it-IT`, `nl-BE`, `pt`, `pt-BR`, `pl-PL`, `sr-Latn` and `ja` (22 tests in all).
- README: languages, `language` option and translations table updated; single-file size updated to ~34 KB.

## 1.8.2 - 2026-11-01

### Changes
- Added Serbian (Cyrillic and Latin) translations: the card and its visual editor are available in Serbian, Cyrillic (`sr`) and Latin (`sr-Latn`) scripts, auto-detected from Home Assistant or forced with `language: sr` / `language: sr-Latn`; the editor's language selector offers Српски and Srpski (latinica).
- Language detection: a full language code is used when it is translated (`sr-Latn`), otherwise its base (`fr-FR` gives French), otherwise English.

### Maintenance
- New tests: Serbian parity with English (keys, placeholders, script) and language resolution (21 tests in all).
- README: Serbian listed, single-file size updated to ~32 KB.

## 1.8.1

### Fixes
- Visual editor: opening it for the first time while Home Assistant re-sends the configuration no longer creates two forms; a failure to load the form is reported in the console and retried.
- Copy button: when the browser refuses to copy (fallback mode), a brief alert icon is shown instead of nothing.
- The card no longer re-renders (nor rebuilds its QR code) when Home Assistant's language changes without changing the language displayed; a language change reuses the QR code already built.

### Maintenance
- CI: the Chromium download of the Screenshots workflow is time-boxed and retried, the apt step fails explicitly after 3 attempts, and a `package-lock.json` change refreshes the screenshots. When it pushes refreshed screenshots to a pull request, it re-runs the Lint, Validate and HACS checks on that commit (Lint can now also be started manually).
- README: the full-options example is in English; single-file size updated to ~30 KB. Redundant Biome globals removed; 4 new tests (19 in all).

## 1.8.0

### Changes
- German and Spanish translations: the card and its visual editor are now available in English, French, German and Spanish (auto-detected from Home Assistant, or forced with `language: de` / `language: es`); the editor's language selector offers Deutsch and Español.

### Maintenance
- New test checking that every language has exactly the keys of English and is offered by the editor (15 tests in all).
- README: languages listed, single-file size updated to ~29 KB.

## 1.7.1

### Fixes
- Changing the Home Assistant language while the zoomed QR code is open no longer leaves a stale dialog: it closes cleanly and reopens on the refreshed card. The zoom dialog's QR code is now built only when first opened.
- README: the dark screenshot caption no longer says "French" (the capture is in English).

### Maintenance
- The QR encoder picks the code size directly from its capacity table instead of trying every size in turn (same result).
- CI: release gated on tests, new Screenshots workflow, `hacs/action` pinned to a release tag, `npm ci` before the build check, unused ruff tooling removed; 2 new tests (14 in all).

## 1.7.0

### Fixes
- README: the feature list announced the single file as "~25 KB" while the built `dist/wero-card.js` is now ~28 KB; the stated size is corrected.

## 1.6.0
### Changes
- Header: the Wero wordmark sits on a 40 × 40 px tile of the Wero yellow (10 px radius), scaled to the tile width, like the 40 px header icons of the other ha-* cards; without the logo, the QR code icon sits in a 40 px round tinted badge (24 px icon).
- Header: 8 px between the header and the QR code.

## 1.5.1

### Fixes
- A negative, zero or non-numeric `qr_size` falls back to the default 176 px instead of hiding the QR code.
- The copy icon no longer stays on the check mark when the card is removed from the page and shown again during the copy confirmation.
- Very long payment links (well over a thousand characters) no longer get a larger QR code than needed: the built-in encoder had a wrong table entry for one size, and an error other than "too long" is no longer silently skipped.

### Maintenance
- New tests for `qr_size`, the copy icon and the QR encoder (12 in all); the screenshot script renders each capture in its own page, and the duplicate-code check ignores test folders.

## 1.5.0

### Changes
- `qr_size` now takes effect: the QR code used to stay at 176 px whatever the setting. Without `qr_size` nothing changes (176 px, now also the default shown in the editor and the README, instead of 200).
- Card size in the sections view explicitly follows its content (`rows: auto`, unchanged in practice), and the card picker description reads "Wero QR code, no CDN".

### Fixes
- Long payment links (about 110 characters or more) produced a QR code that could not be scanned; every length now works.
- A payment link containing an emoji no longer produces an unreadable QR code.
- The copy confirmation shows on the right icon even if the card is redrawn meanwhile.

### Maintenance
- CI: actions pinned by commit SHA, read-only token permissions, Dependabot for GitHub Actions, duplicate-code annotations, and QR round-trip tests run on every push.

## 1.4.3

### Maintenance
- Neutral name in the README example and the screenshot mock data; screenshots regenerated.

## 1.4.2

### Changes
- Wero logo shown 36 px high, the same height as the WiFi logo of ha-wifi-card (was 24 px).

## 1.4.1

### Maintenance
- Tooling only, no functional change: Biome linting, pre-commit and a Lint CI (duplication checks). Card source modernized (optional chaining, template literals), identical behavior.

## 1.4.0

### Changes
- More compact layout with the same information, like the other ha-* cards: 12 px card padding, 36 px header icon, 16 px name and 12 px subtitle, 11 px pills, tighter tiles and sections.
- QR code shown at 176 px, tighter payee block and hint.

## 1.3.3

### Changes
- HACS now asks for Home Assistant 2024.8 or later, the version that brought the sections view the card supports; the README says so under **Prerequisites**.
- README: **Add to HACS** button in the installation steps, as in the other ha-* repositories.

### Maintenance
- CHANGELOG headings use the same plain English set as the other ha-* repositories.

## 1.3.2

### Maintenance
- Merged branches are deleted automatically (new `cleanup-branches` workflow). Nothing changes for users.

## 1.3.1

### Development
- The built card is no longer committed in `dist/`: CI builds it on every push, and the release workflow builds it and attaches it to the release, which is where HACS downloads it from. Nothing changes for users.

## 1.3.0

### Changes
- Header aligned with the other ha-* cards: title 18px next to the Wero logo.
- Rounded corners, spacing and label sizes aligned with the other cards.

### Development
- The card source moves to `src/wero-card.js`; `npm run build` stamps the version from `package.json` into `dist/wero-card.js`, and CI checks that `dist/` is up to date.
- `npm run screenshots` renders the README screenshots (light and dark).
- Releases are now published from `CHANGELOG.md`, added in this version, when `version` in `package.json` has no tag yet, like the other ha-* repositories (Release Drafter removed).

## 1.2.3

### Changes
- When the card is stretched to match a taller neighbour, its content now sits at the top instead of being centered vertically.

## 1.2.2

### Fixes
- The card now fills the full height of its slot, so it lines up with its neighbours in a horizontal stack or grid; content stays centered vertically.

## 1.2.1

### What's new
- The QR code background now uses the yellow of the Wero logo (#fff48d), with dark modules (#1d1c1c) so it still scans reliably. This applies to the card and to the fullscreen view.

### Changes
- README screenshot updated.

## 1.2.0

### What's new
- Visual editor: add the card from **Add card → Wero QR Card** and set every option from a form (link, title, payee name, logo, QR size, language), no YAML needed.
- The card picker now shows a live preview of the card.

### Changes
- Editor labels in French and English, following Home Assistant's language.
- The YAML saved by the editor leaves out empty fields and default values.

## 1.1.0

### What's new
- Tap the QR code to show it fullscreen on a dark background.
- Tap it again, tap the background, or press Escape to close it.

### Changes
- The card version is now logged to the browser console on load.

## 1.0.0

### What's new
- First release: Wero payment QR code generated in pure JavaScript (embedded Reed-Solomon encoder), no CDN and no network requests.
- Wero logo in the header (`logo: false` to hide it), copy-link button, optional payee name.
- French / English, dark mode and sections dashboards supported.
