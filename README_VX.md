# vx — YTDLnis Neon Dark

Redesigned UI of [YTDLnis](https://github.com/deniscerri/ytdlnis) (GPL-3.0). The yt-dlp engine, download
queue, formats, command templates, cookies, observed sources, backup/restore and updates are untouched:
the redesign is done through the theme, resources and a few small view-level changes.

## What changed
- New **Neon Dark** theme (`Theme.Neon`, default accent `neon`): deep black/violet background with neon
  waves, red/pink/violet roles, glass cards, glowing pill bottom navigation / navigation rail, pill tabs,
  rounded sheets. Colours live in `values/colors_neon.xml`, styles in `values/themes_neon.xml`.
- **More** screen rebuilt (logo pill, hero illustration, glass rows with icon tiles); all original IDs kept.
- **Home** welcome/empty state with illustration.
- `GroupedListUtil` draws glass rows for Settings and More while Neon is active.
- Other accents remain selectable in Settings → General → Accent colour.
- Bottom nav order (Home, Downloads, Queue, More) is the app's existing default.
- RTL and tablet/foldable layouts reuse the original resource qualifiers.

## Build
```
./gradlew assembleGithubDebug      # JDK 17
```
GitHub Actions (`.github/workflows/vx-build.yml`) builds on every push and uploads the APKs as an artifact.
Never commit keystores or `keystore.properties` (ignored).
