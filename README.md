<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-theme.svg">
    <img src="assets/logo-light-theme.svg" alt="beatLOM logo" width="120">
  </picture>
</p>

<h1 align="center">beatLOM</h1>

<p align="center"><b>Song in. Markers on the beat.</b><br>
Beat markers for <b>DaVinci Resolve (Free)</b>, on the right frames.</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a> ·
  <a href="https://laithmh.github.io/beatlom-app/">Website</a> ·
  <a href="USER_GUIDE.md">User guide</a> ·
  <a href="../../issues/new/choose">Report a bug</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <img src="assets/beatlom-demo.gif" alt="A song goes into beatLOM, beat markers fill its waveform, and they stay on the exact frame at any frame rate" width="720">
</p>

Open a song, and beatLOM finds its beats, the start of each bar and the instrument hits: kick, snare,
hi-hats, bass and more. Fix anything by hand, then put the markers on your Resolve timeline in one click.
Cut your edit to the music instead of hunting for beats by ear. beatLOM is free to use, for personal and
client work. It is a public beta (0.9.x).

## How it works

1. **Song.** Open an MP3, WAV, FLAC, M4A or video file, or download one from a link you may use.
2. **Markers.** beatLOM finds the beats and bars. Fix the tempo with ×2, ÷2, Tap or the BPM field, pick
   which beat is "1", and add hit markers for the instruments you want. Double-click to add a marker,
   Delete to remove one.
3. **Resolve.** Pick your timeline's frame rate and click **Add to Resolve**.

## Works with DaVinci Resolve Free

1. In beatLOM, click **Add to Resolve**.
2. In Resolve, put the playhead over the song on your timeline and run **Workspace → Scripts → Add beat
   markers**. The markers land on the timeline, lined up with the song's clip.
3. Run it again after a change: beatLOM replaces only its own markers. Your own markers are not touched.

Tick **Add 'Add beat markers' to DaVinci Resolve** when you install. Don't want a script? **Export EDL…**
gives a marker file you import in Resolve (Media Pool → right-click the timeline → Timelines → Import →
Timeline Markers from EDL).

## What you get

- **Beats and bars:** one steady grid for most music (Grid), or every detected beat for live or changing
  tempo (Free). Downbeats are red, other beats blue.
- **Accurate beats (Beat This!):** finds beats and bar starts more reliably, about 15 s slower.
- **Hits:** kick, snare, hi-hats, bass, chords & melody or every sound, each with its own colour and
  amount slider.
- **Separate instruments:** splits the song into drums, bass, guitar, piano, vocals and other, and marks
  each from its own part. About 2 minutes for a 4-minute song.
- **Audio tools:** export the whole song or a part as audio, and download a song or video from a YouTube,
  Instagram or Pinterest link you may use.
- **Projects:** save your work as a `.beatlom` file and fix it later.
- English and Arabic.

## What you need

- Windows 10 or 11 (64-bit). No graphics card needed: everything runs on the processor.
- About 1 GB of free disk space (the installer is about 300 MB)
- DaVinci Resolve Free (tested with Resolve 21), for the script. The EDL works in any recent version.

## Install

1. Download `beatLOM-Setup-<version>.exe` from [Releases](../../releases/latest) and run it. No admin rights
   are needed.
2. **Windows may say "Windows protected your PC" (unknown publisher).** The installer is not code-signed
   yet. Click **More info → Run anyway**. Only download beatLOM from this page.
3. Tick **Add 'Add beat markers' to DaVinci Resolve** if you use Resolve, then start beatLOM.

Each release lists the installer's SHA-256, so you can check the file you downloaded.

Then follow the [user guide](USER_GUIDE.md).

## Privacy

beatLOM finds beats and hits on your computer. It sends no usage data and no music anywhere. It goes
online only when you ask it to: to download a link you paste, to get the YouTube helper (Deno) on your
first YouTube download, and to check for a downloader (yt-dlp) update.

## Downloads

Download only what you own or have permission to use. beatLOM gives you no rights to any music or video,
and downloading can break a site's terms: you are responsible for what you download.

## Problems

[Open a bug report](../../issues/new/choose): say what you did and what happened, and copy the exact
message if there was one. The [user guide](USER_GUIDE.md#when-something-goes-wrong)
covers the common problems.

## Licence

beatLOM is free but not open source: see the [EULA](EULA.txt). It uses the Beat This! model (MIT), Basic
Pitch by Spotify (Apache 2.0), Demucs htdemucs_6s by Meta (weights treated as CC BY-NC 4.0, which is one
reason beatLOM stays free), FFmpeg (LGPL 3.0), yt-dlp (Unlicense) and other open-source software, listed
in `THIRD_PARTY_NOTICES.txt` in the install folder. Each release also includes the source of the FFmpeg it
ships.

This repository holds the releases, the user documentation and the website (`docs/`); there is no source
code of the app here.

From the maker of [rotoLOM](https://laithmh.github.io/rotolom-app/), AI rotoscoping for Resolve Free.

Made by Laith MH · laithmhwork@gmail.com
