# SensDial

Find and compare your mouse sensitivity for Valorant, CS2, Call of Duty, Fortnite, Apex Legends, Overwatch 2, Marvel Rivals, Rainbow Six Siege, The Finals, Deadlock, Rust, Destiny 2 and Arena Breakout: Infinite.

_Formerly Sens Lab (and briefly TrueSens). Renamed because other sensitivity tools already use those names._

**Play it here:** https://officialgbnbhg.github.io/SensDial/

- **Sens finder:** five blind sets of flicks, micro-adjusts and tracking that recommend a sens for your game.
- **Sens scorer:** a 90-second scored run to compare sens values head to head, with a progress chart over time.
- **Practice:** an endless range at any sens to warm up or get used to a new sens, with live stats and a summary of each session.
- **Converter:** enter your sens in one game and get the same feel in all the others, with cm/360. Click any game to convert from it, or send the result straight to the Sens scorer or Practice.
- Works in Chrome or Edge on a computer with a mouse. Install it as an app from the site, or download the single-file version to play offline.

Everything runs in your browser. No accounts, and your results never leave it. The website counts page visits with [GoatCounter](https://www.goatcounter.com/) (no cookies, no personal data); downloaded copies don't count anything.

**What's new:** see the [patch notes](https://officialgbnbhg.github.io/SensDial/patch-notes.html) or [CHANGELOG.md](CHANGELOG.md).

## Files
- `index.html`: landing page
- `app.html`: the app (also the offline download)
- `patch-notes.html`, `CHANGELOG.md`: patch notes for every update
- `*-sensitivity.html`: a guide page for each game (converter, sens table by DPI, quick conversions), also listed in `sitemap.xml`
- `manifest.webmanifest`, `sw.js`, `icon.svg`: make it installable and offline-capable
- `version.json`: the latest version number; downloaded copies check it to offer updates

For every release, set the new version in `version.json` and `VER` in `app.html`. If you change `app.html` or `index.html`, also bump `CACHE` in `sw.js` (for example `sensdial-v18`) so installed copies update.
