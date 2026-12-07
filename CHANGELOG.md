# SensDial patch notes

SensDial was called Sens Lab until v1.8 and briefly TrueSens until v1.9.

Every update, newest first. Also on the site: https://officialgbnbhg.github.io/SensDial/patch-notes.html

## v1.15.1: Clearer leaderboard ties (December 7, 2026)
- Leaderboard tie check: pooled run-to-run SD (floored at 3% of the average, since 3 runs underestimate day-to-day swings); a sens with 3+ runs is "tied" with the leader when the gap is under 2 standard errors. Tied rows are tagged and listed in the note; otherwise the note says the leader is clearly ahead.
- Fixed FOV parsing of leaderboard keys: the game id "fn" was read as a FOV, showing "FOV n" and making Play clear a custom Fortnite FOV.

## v1.15: Converter tab (December 4, 2026)
- New Converter tab in the app (`#convert`): source game, sens and DPI → same-feel sens for all 13 games plus cm/360. Click a row to convert from that game (exact value kept via `x`/`xg`). Score this sens / Practice at this sens / Copy all buttons. Settings saved as `convCfg`; starts from the latest saved Sens finder result if there is one.
- The phone notice's "convert your sens" link now opens the in-app Converter.

## v1.14.1: Exact sens when switching games (December 4, 2026)
- Sens finder, Sens scorer and Practice now keep the unrounded sens (`x`, with the game it belongs to in `xg`) and convert from it when you switch games, instead of from the rounded value in the box. Fixes drift across several switches (e.g. Valorant 0.2 → CS2 → Arena Breakout → Destiny 2 → Valorant came back as 0.207; now 0.2).
- A typed value still becomes the new base. Older saved settings work unchanged.

## v1.14: Arena Breakout: Infinite added (December 2, 2026)
- Arena Breakout: Infinite in the Sens finder, Sens scorer, Practice and converter (13 games). Sens scale 0.1024 degrees per count at sens 1 (hipfire Mouse Sensitivity, 0.10 to 4.00, 2 decimals), standard target profile, weights 40% flicks / 30% micro-adjusts / 30% tracking.
- Field of view: horizontal, 60 to 110, default 90.
- Note in the guide: the game's vertical speed is about 75% of horizontal.
- New arena-breakout-infinite-sensitivity.html guide page, added to the home page, every other guide and the sitemap.

## v1.13.1: Privacy-friendly visit counter (December 2, 2026)
- The website counts page visits with GoatCounter (sensdial.goatcounter.com): no cookies, no personal data. It only loads over https, so downloaded copies and other copies of the app don't count anything.
- Results, scores and settings still stay in the browser. FAQ and README updated to say so.

## v1.13: Destiny 2 added (December 2, 2026)
- Destiny 2 in the Sens finder, Sens scorer, Practice and converter (12 games). Sens scale 0.0066 (same as Overwatch 2 and Call of Duty), standard target profile, weights 40% flicks / 20% micro-adjusts / 40% tracking.
- Field of view: horizontal, 55 to 105, default 85. First-person view is drawn at 96% of the configured value to match the game.
- New destiny-2-sensitivity.html guide page, added to the home page and sitemap.

## v1.12: Game guides and a better phone experience (December 2, 2026)
- New guide page for each of the 11 games (`*-sensitivity.html`): converter, sens table for common DPIs, quick conversion multipliers, and how SensDial tests that game. Linked from the home page and added to the sitemap.
- `app.html?game=<id>` opens the app with that game selected in the Sens finder, Sens scorer and Practice.
- Phones: a clear "needs a computer and mouse" card with Send to my PC (share), Email it to me and Copy link, on the home page, the guides and the app. The converter and guides work on phones.

## v1.11.1: Update alerts for the downloaded app (December 2, 2026)
- The downloaded SensDial.html checks version.json on the site when opened online and shows a banner with a download link and patch notes when a newer version exists. It can be hidden until the next update.
- The installed app and the website already update automatically.
- Copies downloaded before v1.11.1 can't check, so download once more to get alerts.

## v1.11: More accurate results on slower computers (December 2, 2026)
- Fixed the flick analysis being thrown off at low frame rates: the "mouse stopped" check now adapts to how often the mouse reports, and SensDial uses full-rate pointerrawupdate events where the browser supports them. In testing, a run sampled at 30 fps now lands within 1% of a full-speed run (it was 18% off). Re-run the test if a recent result looked wrong.
- Frame-rate check on every Sens finder test, scored run and practice session, with a warning below 50 fps. A Sens finder result below 40 fps is marked Low confidence. The details view shows the frame rate.
- Recommendations extrapolate at most about 22% past the tested range (was 49%).
- Faster drawing: the range grid draws in 3 passes instead of about 60, and text around the range only updates when it changes.

## v1.10.1: Converter keeps your feel (December 1, 2026)
- Switching games now converts your sens so cm/360 stays the same (0.25 Valorant becomes 0.795 CS2) instead of keeping the same number. Applies to the home page converter and the Sens finder's game picker (the Sens scorer and Practice already did this).
- Home page converter: "Your game" renamed to "Converting from", and clicking any game in the list converts from its value.
- Reported by Next_Signal_AI on X.

## v1.10: Practice mode and progress tracking (December 1, 2026)
- New **Practice** tab: an endless range at any sens. Pick Mixed (rotates 10 flicks, 8 micro-adjusts and 12 seconds of tracking), Flicks, Micro-adjust or Tracking, and play for 1, 2 or 5 minutes or until you stop.
- Live stats while you practice, then a session summary: targets hit, click accuracy, median time to hit, clean first movements, overshoot vs undershoot, and time on target while tracking. Each session is compared with your last one at the same sens, drill and length.
- Recent practice sessions are listed under the summary. One click loads your latest Sens finder result, and "Score this sens" takes a practiced sens straight to the scorer.
- New **progress chart** in the Sens scorer: every scored run for a game over time, colored by sens, with a last-5 average line. Once you have 10 runs it compares your first 5 with your latest 5.
- Backups now include practice sessions and settings.

## v1.9: Final name: SensDial (December 1, 2026)
- Renamed from TrueSens to SensDial: another mouse-sensitivity project already uses the TrueSens name. Checked GitHub, the web, Steam, itch.io and app stores first this time.
- New address: https://officialgbnbhg.github.io/SensDial/ (repo: officialgbnbhg/SensDial). Old Sens Lab and TrueSens links forward automatically.
- Saved data carries over on the same browser.

## v1.8.1: New address (December 1, 2026)
- Moved to https://officialgbnbhg.github.io/TrueSens/ (repo: officialgbnbhg/TrueSens). Old Sens Lab links forward automatically.
- Saved data carries over on the same browser.

## v1.8: Sens Lab is now TrueSens (December 1, 2026)
- Renamed from Sens Lab to TrueSens because another sensitivity tool already uses the Sens Lab name.
- Same address and saved data; nothing for players to do.

## v1.7: Five new games (December 1, 2026)
- Added Apex Legends (yaw 0.022), Overwatch 2 (0.0066), Rainbow Six Siege (0.00572958 per slider unit at the default 0.02 multiplier), The Finals (0.001) and Deadlock (0.044) to the finder, scorer, converter and leaderboard. 11 games total.
- Per-game FOV (Apex 4:3-based, Siege and The Finals vertical, converted automatically), target profiles and skill weights.
- Hipfire conversions; Siege rounds to whole numbers; Deadlock FOV approximate.
- Share images list five other games.

## v1.6.1: Support SensDial (December 1, 2026)
- Added a Ko-fi link (https://ko-fi.com/officialgb) to the results, the app footer and the homepage. SensDial stays free.

## v1.6: Easier to read, easier to share (December 1, 2026)

### New
- **Simpler results.** Your sens, range and one next step up front; full breakdown behind a button (remembered).
- **Share images** for results, combined results and scores, with conversions or score breakdown. Uses the share menu where supported, otherwise saves the image and copies a message with the link.
- **Send feedback** links (results and footer) that open a GitHub issue with version, browser, raw input, game and FOV filled in.

### Changed
- Copied results and scores include the link to SensDial.

## v1.5: Feels like your game (December 1, 2026)

### New
- **Field of view per game.** The range renders at your game's FOV: fixed for Valorant (103) and CS2 (about 106); from your settings for Call of Duty, Fortnite and Marvel Rivals; Rust's vertical FOV converted automatically. Saved per game and shared by finder and scorer.
- **Game-specific targets.** Smaller targets and shorter flicks for Valorant and CS2, bigger targets and wider turns for Fortnite and Marvel Rivals, in between for Call of Duty and Rust.

### Changed
- New scorer course: older scores are labelled "old course" and kept separate; non-default FOV scores are kept separate and labelled.
- Targets always spawn inside your view, even at narrow FOVs.

## v1.4: Results you can trust (December 1, 2026)

### New
- **Sens ranges.** Results show a likely range (for example "0.158 – 0.171") next to the best guess, worked out from how much your own flicks varied. Any sens inside it aims essentially the same.
- **Combine saved runs.** Tick two or more saved runs and press Combine to merge them into one estimate with a tighter range. Other games and DPIs are converted automatically. Disagreeing runs widen the range.
- **Raw input check.** Warns on the range, results and score when the browser isn't giving raw mouse input, with how to fix it.
- Version number and patch notes link in the app footer.

### Changed
- Confidence is now based on the range: High is within about ±5%, Medium within about ±12%, Low is wider.
- Saved runs and copied results include the range.

### Fixed
- If the browser briefly refused to capture the mouse, the run could silently continue without raw input. It now waits for another click.

## v1.3: Auto fullscreen (November 30, 2026)
- The range goes fullscreen when a test or scored run starts and exits when it ends.

## v1.2: Bug fixes for runs (November 30, 2026)
- Fixed Space or Enter restarting a run.
- Fixed sets being skipped, repeated, or jumping back.
- Fixed double-clicks skipping the start of a set.
- More reliable pause and resume; Quit fully resets.
- The Sens Scorer course is identical every run.
- Starting a new run during one asks for confirmation.

## v1.1: Rust (November 30, 2026)
- Added Rust to the finder, scorer and converter.

## v1.0: Launch (November 30, 2026)
- Sens Finder, Sens Scorer with leaderboard, five games with conversions, crosshair editor with Valorant and CS2 import and export, installable app and download.
