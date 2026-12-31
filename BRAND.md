# Cryndal brand guidelines

Last updated: 31 December 2026
Owner: **Cryndal Software**
Website: https://cryndal.xyz
GitHub: https://github.com/cryndal-software
Contact: contact.cryndal@gmail.com

Read this before changing an app name, icon, colour, screenshot, README banner, or web page. It is the central brand guideline. `TRADEMARK.md` explains trademark usage and `LICENSE` sets the brand asset terms.

## 1. Brand and names

- Brand and wordmark: **Cryndal**
- Developer and publisher: **Cryndal Software**
- Official website: https://cryndal.xyz
- Official GitHub organisation: https://github.com/cryndal-software
- Based in Bangladesh
- Official applications: **Cryndal Browser**, **Cryndal Tube**, **Cryndal Files**, **Cryndal PDF**, **Cryndal Code**, **Cryndal Chat**, **ButtonX**

Naming rules:

- Write app names exactly as listed. Use `Cryndal Browser`, not `CryndalBrowser` or `Browser by Cryndal` in user-facing text.
- Never use `CryndalApp`, `Cryndal1`, `Cryndal Official`, or `Cryndal Software Browser`.
- Do not add a legal suffix (Ltd, Inc, LLC) until a company is actually registered.
- A fork that ships to users must use its own distinct app name, icon and artwork. See `TRADEMARK.md`.

## 2. Applications, IDs and icons

| App | Application ID | Gradle namespace | Repository | Source code licence | Brand icon |
| --- | --- | --- | --- | --- | --- |
| Cryndal Browser | `com.cryndal.browser` | `com.cryndal.browser` | [cryndal-browser](https://github.com/cryndal-software/cryndal-browser) | MPL-2.0 | `icons/browser.png` (192×192) |
| Cryndal Tube | `com.cryndal.tube` | `com.skyble.tube` (legacy namespace, retained) | [cryndal-tube](https://github.com/cryndal-software/cryndal-tube) | GPL-3.0-or-later | `icons/tube.png` (512×512) |
| Cryndal Files | `com.cryndal.files` | `com.cryndal.files` | [cryndal-files](https://github.com/cryndal-software/cryndal-files) | MPL-2.0 | `icons/files.png` (512×512) |
| Cryndal PDF | `com.cryndal.pdf` | `com.example` | [cryndal-pdf](https://github.com/cryndal-software/cryndal-pdf) | MPL-2.0 | `icons/pdf.png` (512×512) |
| Cryndal Code | `dev.cryndal.code` | `com.celoext` | [Cryndal-Code](https://github.com/cryndal-software/Cryndal-Code) | MIT | `icons/code.png` (1024×1024) |
| Cryndal Chat | `com.cryndal.chat` | `com.cryndal.chat` | [Cryndal-Chat](https://github.com/cryndal-software/Cryndal-Chat) | No source licence file present | `icons/chat.png` (512×512) |
| ButtonX | `com.cryndal.buttonx` | `com.example` | [ButtonX](https://github.com/cryndal-software/ButtonX) | No source licence file present | `icons/buttonx.png` (192×192) |

The Android **application ID** is the installed app identity. The **Gradle namespace** is a code/package namespace and is not necessarily the same. Keep them separate. Application IDs are permanent: changing one breaks updates for installed users. A legacy Gradle namespace is kept where it exists and is not a reason to rename a working application ID.

Icon sources (synced 31 December 2026): Browser from `cryndal-browser` `app/src/main/assets/icon.png`, Tube from `cryndal-tube` `app/src/main/res/drawable/cryndal_icon_prism.png`, Files from the current 3.0.0 app icon. The old Skyble-era and pre-3.0 icons are retired.

## 3. Legacy branding: Skyble

**Skyble is retired branding.** Do not use it in new UI, icons, documentation, release names, or marketing.

Some technical references are preserved for backward compatibility and existing namespaces, such as the Gradle namespace `com.skyble.tube` in Cryndal Tube and old release filenames. These are technical identifiers, not current branding. Do not change a working application ID only to remove a legacy reference.

## 4. Logo and artwork

- Master logo: `logo/logo.png` (512×512 PNG, blue orbit mark on transparent background).
- Small and web exports: `logo/logo-96.png`, `logo/icon-512.png`, `logo/apple-touch-icon.png`, `logo/og.png` (1200×630).
- App icons: `icons/browser.png`, `icons/tube.png`, `icons/files.png`, `icons/pdf.png`, `icons/code.png`, `icons/chat.png`, `icons/buttonx.png`.
- The old flat S-mark `logo.svg` is retired and removed. Do not use it.
- Clear space around the mark: at least 25% of the mark height on every side.
- Minimum size: 24 px tall on screen, 8 mm in print.
- Use on the ink background `#0B1020` or on a plain light background. Do not place it on busy photos.
- Do not stretch, rotate, outline, add shadows or glow, or change its colours. The PNG files are the source of truth; do not recreate the gradient by hand.

## 5. Colours

Website tokens (dark theme, from `cryndal.xyz/assets/style.css`):

| Token | Hex | Use |
| --- | --- | --- |
| Ink | `#0B1020` | Page background, icon background |
| Ink 2 | `#0E1428` | Alternate background |
| Panel | `#111A2E` | Cards |
| Panel 2 | `#16203A` | Raised surfaces, hover |
| Line | `#22304D` | Borders |
| Text | `#E8ECF6` | Body text |
| Muted | `#93A3C4` | Secondary text |
| Blue | `#4F8CFF` | Primary accent |
| Cyan | `#22D3EE` | Gradient end |
| Gradient | `135deg, #4F8CFF → #22D3EE` | Brand accent |

Light theme tokens: Ink `#F4F6FB`, Panel `#FFFFFF`, Panel 2 `#EEF2F9`, Line `#CFD8E6`, Text `#101828`, Muted `#475569`, Blue `#1F4FD8`, Cyan `#0E7490`.

UI shape: radius 16 px for cards, 10 px for small controls. Font stack: system UI (`system-ui`, `-apple-system`, `Segoe UI`, `Roboto`, `Noto Sans Bengali`, sans-serif).

App icons are fixed artwork with their own palettes. Do not recolour them or apply the website gradient to them. General colour cues only:

- Browser: blue
- Tube: red and black
- Files: blue and cyan on dark navy
- PDF: navy with cyan glow
- Code: dark navy with cyan
- Chat: teal on dark navy
- ButtonX: green and dark grey

The old Skyble flat accent colours are retired. The files in `icons/` are authoritative.

## 6. Icon rules

- Use the exact PNG from `icons/` for README, website, release notes, and app listings.
- Do not edit, crop, add text to, or re-export a launcher icon without updating this repository.
- Adaptive icons: 108 dp canvas, 66 dp safe zone centred, background plus foreground layers.
- Same icon shape in every release of an app; change only when there is a real redesign, and update `icons/` in the same change.
- When a new app icon is approved, export the largest available master (preferably 512×512 or larger) and put it in `icons/`.
- Launcher label follows the app name in `strings.xml`; short labels like `Browser` under the icon are fine only if the full name does not fit.

## 7. Writing

- Plain sentence case. No exclamation marks.
- Say what the app does in the first line.
- Avoid hype words: revolutionary, seamless, powerful, next-gen, best ever.
- English UI in English; Bengali UI in Bengali script, never transliterated.
- Privacy claims must stay true: no analytics, no telemetry, no ads, no account. Do not claim this for an app that adds tracking.
- Feature lists state the feature and what it does, not adjectives.

## 8. Copyright, licences and trademarks

- Brand assets in this repository: **Copyright © 2026 Cryndal Software. All rights reserved.** See `LICENSE`.
- Names, logos, icons and application IDs: see `TRADEMARK.md`. The marks are not registered yet; do not use ®.
- Source code licences are separate and live in each app repository:

| Repository | Source code licence | Notes |
| --- | --- | --- |
| [cryndal-browser](https://github.com/cryndal-software/cryndal-browser) | MPL-2.0 | Optional plugin GPL-3.0-or-later; bundled components credited in `NOTICE` |
| [cryndal-tube](https://github.com/cryndal-software/cryndal-tube) | GPL-3.0-or-later | Links NewPipeExtractor; see `NOTICE` |
| [cryndal-files](https://github.com/cryndal-software/cryndal-files) | MPL-2.0 | |
| [cryndal-pdf](https://github.com/cryndal-software/cryndal-pdf) | MPL-2.0 | |
| [Cryndal-Code](https://github.com/cryndal-software/Cryndal-Code) | MIT | Copyright 2026 mistqkw and Cryndal Software |
| [Cryndal-Chat](https://github.com/cryndal-software/Cryndal-Chat) | No source licence file | Default all rights reserved |
| [ButtonX](https://github.com/cryndal-software/ButtonX) | No source licence file | Default all rights reserved |
| `brand` | Proprietary brand asset licence | See `LICENSE` |

Brand assets are **not** covered by any source code licence. A fork that ships to users must rename the app, replace the icon and artwork, and use its own application ID where separate installation requires it. Full terms are in `TRADEMARK.md`.

## 9. Security and things that never change

- Release signing keys and credentials must remain private, securely backed up, and outside public repositories. Never commit keystore files, signing passwords, or private credentials.
- Application IDs in the table above.
- `versionCode` always increases.
- `NOTICE` and source code licence files stay with redistributed code.
- Brand assets stay under the terms in `LICENSE` and `TRADEMARK.md`.
