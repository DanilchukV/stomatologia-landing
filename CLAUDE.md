# Stomatologia — landing page

A landing site for a dental clinic. She designs it in her own Claude chat (as an HTML artifact or
a design prototype); this repo turns that prototype into proper static code and publishes it on
GitHub Pages, so the site can be shared by a link. The workflow copies the Nitowska Visual project
(`~/nitowska-landing`) — when in doubt, look at how it is done there.

Talk to the user in Russian.

## Status

The clinic is **Grevitident** («Гревитидент», ООО, УНП 291784711), a dental office in Brest (Belarus):
ul. Vorovskogo 27, office 150. The client agreed to the site on 2026-12-05 and sent real data: the address
and phones are real since then (+375 (162) 52-62-95 landline, the first and main one, and
+375 (33) 642-67-28 work mobile); two doctors are real since then too — Марина Сайко (therapist) and Алексей Сайко (orthodontist), named in the
Yandex reviews; the surgeon and the orthopedist are still invented (both men, names to come). en.html still shows the old invented address and phones. Licence (photo from the client):
medical activity № 32230000079454, Ministry of Health, decision of 18.12.2023 № 55.1, covering four kinds of
dentistry only — orthopedic, therapeutic, surgical, orthodontic; no X-ray. It is quoted in the footer, and the
services must stay within it. Its old site is stom-brest.com. The site is in Russian (`lang="ru"`). Until 2026-11-03 the
site was made for another clinic, VestMedServis; its staff, reviews, blog, documents and vacancies were
then removed (in git history) until the new clinic has its own. The original Claude Design export is commit `ffa5378`; on 2026-10-20 it was rewritten
as plain HTML/CSS/JS (no React, no CDN) and made responsive — see `docs/knowledge.md`. Some content
from the design is still missing (open task 1).

**Temporary English copy (2026-11-24):** `en.html` with its own `assets/js/{main,data,form,header}-en.js`, made only to
show the site to a PM by link — https://danilchukv.github.io/stomatologia-landing/en.html. Not linked from `index.html`,
`noindex`, nothing of the Russian site was changed for it. It is a frozen copy: changes to the Russian site are not
mirrored there unless the user asks. To remove it, delete those five files (the Pages workflow copies root `*.html`
automatically, nothing else refers to them).

## Stack

None. A static `index.html` plus the `assets/` folder. No build step, no dependencies, no npm, no
frameworks, no CDNs at runtime (fonts, icons and libraries are self-hosted in `assets/`).

## Git

Repository: **public** https://github.com/DanilchukV/stomatologia-landing, branch `main` (public since
2026-10-21 — everything committed is visible to anyone, so never commit private data). `gh` is
logged in as DanilchukV. Commits use the GitHub noreply address — never the real email: the
account has email privacy protection and a push with it is rejected (GH007). The global
`user.email` on the Mac is the real address, so this repo has a local
`26150007+DanilchukV@users.noreply.github.com`; don't reset it. Every new clone needs it too (see below).

After every finished change — a commit with a clear message **in English** and `git push`. The
user wants to be able to roll back "N changes", so don't squash changes into one commit.

## Setting up on a new computer

The project is worked on from the Mac and from the Windows PC that also has Nitowska
(`nitowska-landing`); the clone goes into the same parent folder, next to `nitowska-landing`.
On Windows, in PowerShell, from the folder that contains `nitowska-landing`:

```powershell
gh repo clone DanilchukV/stomatologia-landing
cd stomatologia-landing
git config user.name "DanilchukV"
git config user.email "26150007+DanilchukV@users.noreply.github.com"
code .
```

`gh` must be logged in as DanilchukV (for pushing). Phone preview over Wi-Fi on Windows
needs `tools\lan-setup.ps1` once (asks for admin rights; Nitowska's setup covers port 8080 only).

## Structure

```
index.html                 the home page
assets/css/style.css       all styles
assets/js/header.js        header burger menu, on every page
assets/js/main.js          home page behaviour (state → render, click actions via data-act)
assets/js/form.js          name/phone validation of the booking form
assets/js/data.js          content the scripts use: clinic, services, staff, reviews, symptoms, tooth map
assets/img/                images (WebP; JPEG only where WebP saves under ~5%)
assets/fonts/              self-hosted woff2 + OFL.txt (licences, keep with the fonts)
assets/icons/              favicon (svg + 32 px png), apple-touch-icon, og-image (1200×630)
tools/                     dev scripts: dev, serve, shot (.sh for macOS, .ps1 for Windows), lan-setup.ps1 — NOT DEPLOYED
docs/knowledge.md          knowledge base: how the sections work and why — NOT DEPLOYED
.github/workflows/pages.yml  publishes index.html + assets/ to GitHub Pages
```

**Repository text is English only** — code, comments, tool messages, docs, commit messages. The
site copy is in whatever language the site is in. Only the chat with the user is in Russian.
**CSS is grouped by component** (`/* ===== Name ===== */` sections in page order; inside — base
rules, then media blocks wide → narrow). Put a new rule into its component's section, not at the
end of the file.
**Code comments — short**, and only where something breaks easily without them (a browser-bug
workaround, a "magic" number, non-obvious logic). Design decisions and change history go to
`docs/knowledge.md`, not into the code.

## Rules that are easy to break

**Asset paths are relative** (`assets/img/…`, never `/assets/img/…`). GitHub Pages serves the site
under a subfolder, `https://danilchukv.github.io/stomatologia-landing/`, so a root-absolute path
points to `danilchukv.github.io/assets/…` and 404s — while locally it works, because the local
server serves from the root. Inside `style.css` paths are relative to the CSS file: `../img/…`,
`../fonts/…`. Check before committing:

```bash
grep -rnE '(src|href)="/[^/]|url\(["'\'']?/[^/]' index.html assets/css
```

**Everything the site needs lives in the root `*.html` pages and `assets/`.** The Pages workflow
copies only those; any other new top-level file (`robots.txt`, `sitemap.xml`, …) must be added to its
`cp` line. A new page reuses the header and footer markup of `index.html` (shared CSS and `header.js`)
and gets its own small script.

**Page zoom on phones is disabled on purpose** (user, 2026-11-23, twice): `maximum-scale=1, user-scalable=no` in the
viewport meta, `touch-action: pan-x pan-y` on every element for touch screens (on `html` alone a pinch inside a
scrolling box — the helper — still zoomed on an iPhone), and the pinch blocking in `main.js` (iOS
ignores the meta). Don't "fix" it. The helper's «Приблизить» on the tooth map is a different feature and stays.

**Bump `?v=` on CSS/JS links after changing them.** GitHub Pages lets browsers cache files for 10
minutes, and a normal reload re-fetches the page but not its scripts, so the user saw old behaviour
with new markup. `index.html` links `style.css` and the scripts as `…?v=YYYYMMDDx`; in a commit that
changes anything in `assets/css` or `assets/js`, set a new value on all of them (same value everywhere).

## Preview

```bash
tools/dev.sh             # macOS: server + desktop tab + Chrome mobile window (~390 px, iPhone user agent)
tools/dev.sh -NoOpen     # server only
tools/dev.sh -Stop       # stop the server (it has no window, it runs in the background)
```

```powershell
powershell -ExecutionPolicy Bypass -File tools\dev.ps1           # Windows: the same
powershell -ExecutionPolicy Bypass -File tools\dev.ps1 -NoOpen   # server only
powershell -ExecutionPolicy Bypass -File tools\lan-setup.ps1     # once: allow phones on the Wi-Fi (UAC)
```

**"Start the site" / "run the site" / "open the preview"** means `tools/dev.sh` (macOS) or
`tools\dev.ps1` (Windows). The address is `http://127.0.0.1:8081/` (`http://localhost:8081/` on
Windows) — port **8081**, because Nitowska uses 8080 and both may run at once. The server prints the
phone link for the same Wi-Fi. If a server is already running, a second one doesn't start. On
Windows the server runs in a minimised PowerShell window — close it to stop the server.

Opening via `file://` doesn't work for self-hosted fonts (browsers block them from `file://`).

## Checking changes

Claude can't see the site — it checks with screenshots via `tools/shot.sh` (headless Chrome, opens
no windows, starts the server itself):

```bash
tools/shot.sh                                       # 1440 and 390, top of the page
tools/shot.sh -Target "#services" -Width 1440,1024,390
tools/shot.sh -Target ".hero h1" -Width 1440 -Height 200 -Scale 3
tools/shot.sh -Target "#services" -Js "ov('#services .card')" -NoShot
```

`-Page <file>.html` shoots another page (default `index.html`). `-Target` is a CSS selector: the
page scrolls to it (`-Offset`, 100 px from the top by default).
`-Js` is an expression evaluated in the page, with helpers `ov(sel)` (horizontal overflow) and
`box(sel)` (coordinates and size). `-Do` is a JS action before scrolling and the shot (fill fields,
press a button). Screenshots: `$TMPDIR/stomatologia-shots/shot-<width>.png` — view them with Read.
On Windows: `powershell -ExecutionPolicy Bypass -File tools\shot.ps1` with the same parameters;
screenshots go to `%TEMP%\stomatologia-shots\`. `-Touch` (Windows only so far) shoots as a touch screen
(`hover: none`, `pointer: coarse`), as the mobile preview window reports — the header's call button and the
touch-only rules show only then.
The harness is `tools/shot.html` (index.html in an iframe, animations off). If the page hides
blocks until they scroll into view, add that class to the harness's style override, or shots of
lower sections come out blank.

Order: change → screenshot of **both desktop (1440) and phone (390)** → commit. Small details
(icons, alignment) — with `-Scale 3` and a `box()` measurement; they can't be judged by eye at
scale 1.

**"No check"** (the user writes it in Russian, "bez proverki") — for small changes (colour,
spacing, text): change → commit → push, no screenshots. They look at the open preview themselves.

## Publishing (GitHub Pages)

**Live: https://danilchukv.github.io/stomatologia-landing/** (since 2026-10-21).
`.github/workflows/pages.yml` deploys on every push to `main`, so **a push is a release** (live in
about a minute): it copies the root `*.html` pages and `assets/` into `_site/` and publishes that, so
`tools/`, `docs/` and this file never go live (checked: they answer 404). GitHub Free serves Pages only
from public repos; the job's `if: !github.event.repository.private` would skip deploys if the repo were
made private again.

## Open tasks

### 1. Form delivery — the live forms send nothing

The booking form only shows "отправлено"; requests go nowhere. The user chose on 2026-10-21 to publish the site anyway. Agree where
they go (Web3Forms to email as in Nitowska — needs the clinic's address and the access key Web3Forms
mails to it; or Telegram) and add the sending to the `SiteForm.bind` callback in `main.js`.


### 2. Grevitident content still missing

The site was switched to Grevitident on 2026-11-03 with only what stom-brest.com gives. Waiting for the
user: opening hours, legal entity and УНП for the footer, social links, reviews, the real price list (the site
shows none: an invented one, «от N руб.», is in `data.js prices`, hidden by `PRICES = false` in main.js) and
figures for "О клинике"; the surgeon's and the orthopedist's real names, all four doctors' photos (Алексей Сайко has initials, Марина
Сайко a stock photo) and real bios (the two real doctors show none: no invented facts on real people); the nurses and
administrators are off the site since 2026-12-05. The clinic photos are stock from the user (2026-11-17) — replace them
when the real ones come. The services catalogue (`cats`, `serviceText`, `serviceMore`, `recommend` in
`data.js`) is still VestMedServis's list — it includes CT (КЛКТ), microscope work, aligners and other
items the new clinic may not offer; check it against the clinic's real price list.
