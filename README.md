# Freestyle Gym

A freestyle and songwriting training game. You get a 30-day plan where each day has a booth drill (rap into the mic over a built-in beat) and a pen task (write bars in the notebook). XP, levels, streaks, daily missions and badges keep you honest.

## Features

- **Difficulty:** Rookie, Pro or Elite, and each drill levels itself up (6 levels) when you crush it. Prompts never repeat within a session and avoid your last ~400 prompts.
- **Booth:** live mic transcription, rhyme and prompt highlighting, a flow streak timer, recorded takes with the beat mixed in, and a "steal your best lines" picker.
- **Beats:** Rage, Jerk / digi, Plugg, Dark trap, Bounce and Boom bap. Every sound is synthesized in the browser, so there are no audio files. You can set any BPM from 60 to 180, with quick buttons for 104, 114, 120, 140 and 150.
- **My beats:** load your own instrumentals (MP3, WAV, M4A). They loop under the drill, get saved into your recorded takes, and the BPM is detected automatically (or tap it in). You can also paste YouTube type beat links, which play in the YouTube player.
- **Pen:** a song notebook with a live rhyme map (AABB letters, syllables per bar, flags on bars whose rhythm is off). It also has study mode for breaking down other rappers' verses, a rhyme bank, a line bank, and .txt export.
- **Studio:** producer ear training. It has six drum levels (kick only up to full patterns with rolls, open hats and percs), 808 ear, 808 tuning (find the root under a loop in a random key), melody ear, timed speed rounds, and a Beat ID quiz for style and BPM.
- **Sketch pad:** program drums, 808 and melody on a 16-step grid. Load lane starters, choose chord loops, and export MIDI.
- **Cookbook:** recipes for rage, jerk / hoodtrap, plugg / pluggnb and dark trap, with Serum, Purity, Omnisphere, FL Studio and mixing steps.
- **Cook-up:** a daily FL Studio challenge with a lane, BPM, key, rules and a timer.
- **Lessons:** 12 short theory lessons with playable examples.
- **Progress:** the 30-day plan, badges, session history, and backup export/import.

## Put it on GitHub Pages

1. Create a new public repo on GitHub, for example `freestyle-gym`.
2. Upload every file in this folder to the repo root: `index.html`, `rhymes.json`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Go to **Settings → Pages**. Under "Build and deployment", pick **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Wait about a minute. Your app will be live at `https://YOUR-USERNAME.github.io/freestyle-gym/`.

## Install it on your phone

- **Android (Chrome):** open the link, tap ⋮, then **Add to Home screen**, or tap **Install app**.
- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.

## Using the MIDI files in FL Studio

Every MIDI file has a Drums track (channel 10: kick 36, snare 38, clap 39, closed hat 42, open hat 46, perc 37), an 808 track and a Melody track, looped 4 bars. Drag the .mid into FL's playlist, or use File → Import → MIDI file, then assign your kit, your 808 and a Serum, Purity or Omnisphere sound to each channel. On iPhone, the file saves to the Files app first. AirDrop it or use iCloud Drive to get it onto your computer.

## Good to know

- **Where the mic works:** live transcription uses the browser's built-in speech recognition. It works best in Chrome on Android or a computer. Safari on iPhone works on recent iOS versions. Firefox has no speech recognition, so it falls back to honor mode.
- **Use headphones** so the mic hears you, not the beat.
- **Where your data lives:** everything is saved in the browser on that device. Progress, songs and banks go in localStorage, and audio takes go in IndexedDB. Use **Progress → Export backup** to move to a new device. Audio takes aren't included in backups, so download any you want to keep.
- **Rhyme bank:** uses the built-in dictionary in `rhymes.json` (14,000 words, works offline), and falls back to the free [Datamuse API](https://www.datamuse.com/api/) for rare words.
- **YouTube beats** play through YouTube's own player, so they aren't in your recorded takes. Download free-for-practice type beats as MP3 if you want them in takes.
- **Rhyme detection is a rough sound match.** It's a hype meter, not a judge.

## Updating

Edit `index.html`, then bump `VERSION` in `sw.js` (it's at `fgym-v9` now, so use `fgym-v10` next) so phones pick up the new version.
