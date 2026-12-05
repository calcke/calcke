# calcke

Mental math trainer. One repo -> website + Android APK + Windows app.

Push to `main` and GitHub Actions will:
1. Deploy the site to GitHub Pages
2. Build `calcke.apk` (Android)
3. Build `calcke-setup.exe` and `calcke-portable.exe` (Windows)
4. Publish all three in the **Releases** tab under "latest"

One-time setup: repo **Settings -> Pages -> Source: GitHub Actions**.

Site URL: `https://<your-username>.github.io/<repo-name>/`

## Two views, one app

- **Normal mode**: the full trainer (charts, history, session reports).
- **Calculator view**: a realistic calcke handheld. Tap **Calculator view** (top right) to switch.
- On the device, tap the tiny dot next to the "calcke" name to open the hidden guide. It also has the switch back to normal mode, a key-sound toggle, and a button that turns the device over to show the back (battery door and USB-C).
- The app remembers which view you used last.

## Report card export

The report card downloads as a **9:16** story (1080x1920) or a **3:4** Instagram post (1080x1440). Use the two buttons on the card, and pick a **Card style** first: Scoreboard, Mosaic, Pace curve, Paper, or the old Classic.

## Progress

Open **Progress** at the bottom of the page (it starts collapsed) to set up a long-term target (e.g. 10,000 h of multiplication). A goal tracks one mode (settings like digits can change freely; the mode is locked during a goal session). Pick the mode, then **Create & Begin** starts recording straight away. Time, attempts, accuracy and session count accumulate on the goal and are saved on the device. While a goal session runs, mode and settings are locked. If the app is closed mid-session, the session is recovered on the next launch. **Export goal sessions (CSV)** gives you the full record.

## Wrong answers (normal mode)

A wrong answer is held silently for 3 seconds so a mistyped digit can be fixed; nothing on screen changes during that time. Fix it and submit within 3 s and it counts as correct, otherwise it is recorded as wrong. Fast mode is unchanged.

## Ruth mode

The **Ruth** mode (formerly Cube root) lets you pick the degree, from 2nd to 50th root, and the number of root digits. Long numbers wrap onto several lines and shrink to fit. Saved cube-root history and goals are carried over as 3rd-degree Ruth.

## Pausing

Pause during a session with the Pause button. You can pause twice in any 2-hour window; a third pause ends the session. Paused time is not counted.
