# Subtitle Resync

A one-page web app that fixes the timing of an out-of-sync subtitle (for example a Sinhala `.srt`). Only the timings change. The text is never translated or replaced.

1. **Your movie file:** choose the video, or type its file name.
2. **Out-of-sync subtitle:** choose the `.srt`, or the `.zip` it came in.
3. **Reference subtitle:**
   - **Find reference subtitle** looks inside the video first (if it's an MKV), then searches SubDL and OpenSubtitles in every language, and shows everything in one list. The best match is marked.
   - **Choose reference subtitle** uses a file from your device instead.
4. Press **Sync subtitles**. Every line is matched to its own reference line and takes that line's start and end time, using the timing plus clues in the words (names, numbers, questions, dialogue dashes; whole words when both files are in the same language).
   Copies of the same film are often cut differently (a longer intro, scenes trimmed or removed, a scene in another place). The app works out the time difference line by line, so every part of the film gets its own shift. Lines for scenes that aren't in your copy at all are left out and listed under **lines left out**.
5. Check it on the timeline: the After row should line up with the Reference row. **Jump at** buttons take you to the places where the two copies differ.
   If you chose the movie file in step 1, **Play with subtitles** plays the movie in the page with the fixed subtitle on top (see *Watching here* below).
6. If it's still a little off, use **Fine-tune the timing**: enter minutes, seconds and milliseconds, then press **Delay** (lines show later) or **Bring forward** (lines show earlier). **Reset** goes back to the automatic timing.
7. Press **Download .srt**. The file gets the movie's exact name. Replace the old subtitle next to the movie with it (players and TVs often keep showing an old file with the same name), and reset any subtitle delay set in the player.

Works in any modern browser on a PC or a phone. The video is never uploaded. The app reads its name, its size and a 128 KB fingerprint, and for MKV files it reads the subtitle tracks inside it, all on your device.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | Lets phones add it to the home screen like an app |
| `icon-192.png`, `icon-512.png` | App icons |
| `libav/` | Sound decoder for the player (only downloaded when a movie needs it; see `libav/NOTICE.txt`) |

## Publish on GitHub Pages

1. Upload everything to the root of your repository, replacing the old files. Keep the `libav` folder as a folder.
2. In **Settings → Pages**, deploy from the **main** branch, **/ (root)** folder.
3. The site is live at `https://<your-username>.github.io/<repository>/` after a minute.

On a phone, open that address in Chrome and choose **Add to Home screen**.

## Watching here

The player plays the movie straight from your device. The video is never uploaded and never sent anywhere, so it uses no data.

Browsers can only play AAC, MP3, Opus, Vorbis and FLAC sound, and when a file has several sound tracks (Tamil, Telugu, Hindi…) they pick one by themselves. Most movie downloads use Dolby Digital (AC3) or Dolby Digital Plus (E-AC3), so the picture used to play with no sound. Now, for those files, the page decodes the sound track you choose from the file on your device and plays it in step with the picture. The decoder (`libav/`, about 2.3 MB to download) loads only the first time it's needed, then the browser keeps it.

- Choose the language in the player's sound menu (below the player on a phone).
- DTS and TrueHD sound can't be played in a browser; the picture and the subtitle still play.
- HEVC (x265) video may not show a picture in some browsers. Check those in your own player.
- Keys: Space or K play/pause, ← → move 5 s, ↑ ↓ volume, M mute, C subtitle on/off, F full screen.

If the `libav` folder is missing on your site, the page loads the same decoder from jsDelivr instead.

## API keys

Two keys are built into `index.html` (search for `BUILT_IN`): one for OpenSubtitles and one for SubDL. GitHub Pages sites are public, so anyone who opens the page source can read them.

To keep them private, set both to `''` before uploading, then open **Settings → Use different API keys** in the app and paste your keys once on each device. They're stored only in that browser.

- OpenSubtitles keys: opensubtitles.com → API consumers
- SubDL keys: subdl.com → account → API

## Daily limits

- **Inside your video:** no limit, no internet needed.
- **SubDL:** about 2,000 searches a day on a free key; downloads have their own daily allowance.
- **OpenSubtitles:** a few downloads a day per internet connection.

Any reference you've already downloaded is saved in the browser, so using it again doesn't count.
