# Skyble brand

Rules and assets for every Skyble app. Read this before changing an app icon, name or colour.

## Name

- Brand: **Skyble**
- Developer / publisher: **Skyble Software**
- Apps: `Skyble Browser`, `Skyble Tube`, `Skyble Files`, `Skyble Notes`, `Skyble Keyboard`
- Never: `Skyble Software Browser`, `SkybleApp`, `Skyble1`, `Skyble Official`
- No legal suffix (Ltd, Inc, LLC) until a company is actually registered.

## Colours

| Token | Hex | Use |
| --- | --- | --- |
| Ink | `#0B1020` | Background, icon background |
| Card | `#141B30` | Surfaces |
| Line | `#24304D` | Borders |
| Text | `#E8ECF6` | Body text |
| Muted | `#93A3C4` | Secondary text |
| Blue | `#4F8CFF` | Browser accent, primary |
| Cyan | `#22D3EE` | Gradient end |
| Red | `#F0564A` | Tube accent |
| Amber | `#F5A524` | Files accent |
| Green | `#3DD68C` | Notes accent |
| Violet | `#A78BFA` | Keyboard accent |

Logo gradient: `#4F8CFF` to `#22D3EE`, 135 degrees.

## Icon

- Adaptive icon, 108dp canvas, safe zone 66dp centred.
- Background: solid `#0B1020`.
- Foreground: the S mark, accent colour of that app.
- Same shape in every app. Only the accent colour changes.
- Launcher label: app name without the brand, e.g. "Browser" under the icon is fine if the full name does not fit, but the label string in `strings.xml` stays `Skyble Browser`.

## Writing

- Sentence case. "Fast, small, free" not "FAST, SMALL, FREE".
- No exclamation marks. No "revolutionary", "seamless", "powerful", "next-gen".
- Say what the app does in the first line.
- Bengali UI text is written normally, not transliterated.

## Things that never change

- Package name (`com.…`). Changing it breaks updates for installed users.
- Signing keys in `home/Keystores/skyble/`.
- `versionCode` always increases.

## Files

- `logo.svg` — master mark, 512x512.
- `icons/` — per app exports once produced.
