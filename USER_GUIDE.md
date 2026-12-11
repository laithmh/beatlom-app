# beatLOM user guide

beatLOM finds the beats in a song and puts them as markers on your DaVinci Resolve timeline, on the
right frames. It works in Resolve **Free**.

## What you need

- Windows 10 or 11 (64-bit). No graphics card needed.
- About 1 GB of free disk space (the installer is about 300 MB).
- DaVinci Resolve Free (tested with Resolve 21), if you want the markers added for you. The EDL file works
  in any recent version.

## Install

1. Run `beatLOM-Setup-<version>.exe`. Windows may warn that the publisher is unknown: click **More info →
   Run anyway**.
2. Tick **Add 'Add beat markers' to DaVinci Resolve** if you use Resolve. You can also let `.beatlom`
   projects open with beatLOM.
3. Start beatLOM. Everything it needs is inside the installer: nothing is downloaded on the first start.

## Your first markers

beatLOM walks you through three steps: **Song → Markers → Resolve**. Use **Back** and **Next** to move
between them.

### 1. Song

- Click **Open** and pick a song: MP3, WAV, FLAC, M4A or a video file. A saved `.beatlom` project opens
  the same way.
- Or click **Download** to get a song or video from a link (see [Downloading](#downloading)).

beatLOM finds the beats and draws the waveform. Press **Space** to listen.

### 2. Markers

**Tempo**

- **Grid** (the default) fits one straight grid at a steady tempo: best for most music. **Free** keeps
  every detected beat as it is, for live or changing tempo.
- If the beats are twice too many or too few, press **÷2** or **×2**. You can also tap along with **Tap**,
  or type the BPM.
- The arrows move the grid one frame earlier or later.
- **Accurate beats (Beat This!)** finds beats and the start of each bar more reliably. It takes about
  15 seconds longer for a 4-minute song.

**Bars**

- Choose **Beats per bar** (4 or 3) and which beat starts a bar (**Beat 1 is**). Downbeats are red, other
  beats blue.
- **Put a marker on** every beat, every bar, or no beats (hit markers only).

**Hits**

Tick **Also mark hits** to add markers on instrument hits next to the beats: kick, snare, hi-hats, bass,
chords & melody, or every sound. Each has its own colour and a slider that keeps its strongest hits.
**Skip hits on a beat** leaves out hits that fall on a beat marker.

Hits are found from how each instrument sounds in the mix. In busy songs some can be missed or come from
another instrument. For cleaner results, use **Separate instruments**: it splits the song into drums,
bass, guitar, piano, vocals and other, and marks each from its own part (about 2 minutes for a 4-minute
song).

**Fix markers by hand**

- **Double-click** the waveform to add a marker, or press **M** at the playhead. Your own markers are green.
- Click a marker to select it. **Delete** removes it; **←** and **→** move it one frame.
- **Ctrl+Z** undoes.

### 3. Resolve

1. Pick your Resolve timeline's frame rate and click **Add to Resolve**.
2. In Resolve, put the playhead over the song on your timeline.
3. Run **Workspace → Scripts → Add beat markers**.

The markers line up with the song's clip under the playhead. With no audio clip there, they start at the
playhead. Run the script again after a change: it replaces only beatLOM's markers and never touches your
own.

**Without the script (EDL):** click **Export EDL…** and set where the song starts on your timeline (**Song
starts at**). In Resolve, open the Media Pool, right-click the timeline and choose **Timelines → Import →
Timeline Markers from EDL**.

## Marker colours

| Colour | Marker |
|---|---|
| Red | Downbeat (beat 1 of a bar) |
| Blue | Other beats |
| Green | Markers you added |
| Fuchsia / Cyan / Mint | Kick / snare / hi-hats |
| Sand / Lavender / Purple | Bass / chords & melody / every sound |
| Rose / Sky / Pink / Cocoa | Guitar / piano & keys / vocals / other (Separate instruments) |

## Audio tools

- **Export audio** saves the whole song, or a part of it. Set the part with the yellow handles, or press
  **I** and **O** at the playhead.
- **Save** keeps your work in a `.beatlom` project (**Ctrl+S**). The project remembers where the song is:
  if you move the song, keep it next to the project file.

## Downloading

**Download** gets a song or video from one public YouTube, Instagram or Pinterest link at a time, as audio
or as video (.mp4).

- Download only what you own or have permission to use. beatLOM gives you no rights to any music or video,
  and downloading can break a site's terms: you are responsible for what you download.
- Private posts, logins, paywalls, whole channels, profiles and playlists are not supported.
- The first YouTube download also gets a small helper (Deno) from its official release.
- Above 1080p, video is VP9 or AV1, which Resolve may not open on every computer. 1080p and lower prefer
  H.264.
- Sites change often. If downloads stop working, open the download window and press **Check for update**
  to get the newest downloader (yt-dlp).

## Keyboard

The ⋮ menu → **Keyboard shortcuts** lists them all.

| Key | Does |
|---|---|
| Space | Play / pause |
| Double-click | Add a marker |
| M | Marker at the playhead |
| Delete | Remove the selected marker |
| ← / → | Move one frame |
| I / O | Part start / end at the playhead |
| Ctrl+Z | Undo |
| Ctrl+O / Ctrl+S | Open / save |

## When something goes wrong

- **No markers in Resolve:** check that you ticked the Resolve option when you installed, and that you
  clicked **Add to Resolve** in beatLOM before running the script. To add the script later, run the
  installer again.
- **Markers are off by a little:** check that the frame rate in beatLOM matches your timeline's.
- **Twice too many or too few beats:** press **÷2** or **×2**, or try **Accurate beats**.
- **A download fails:** press **Check for update**, then try again. Some posts can't be downloaded.
- **"The engine stopped unexpectedly":** restart beatLOM. If it happens again,
  [open a bug report](https://github.com/laithmh/beatlom-app/issues/new/choose) with the steps that led to
  it and the type of file you opened.

## Uninstall

*Windows Settings → Apps → beatLOM → Uninstall*. This also removes the Resolve script and beatLOM's own
downloaded tools and temporary files (in `%LOCALAPPDATA%\beatLOM`). Your songs, projects and exports stay
where they are.

## Licences

beatLOM is free to use, for personal and client work. It uses the Beat This! model (MIT), Basic Pitch by
Spotify (Apache 2.0), Demucs htdemucs_6s by Meta (weights treated as CC BY-NC 4.0), FFmpeg (LGPL 3.0),
yt-dlp (Unlicense) and other open-source software. The full list is in `THIRD_PARTY_NOTICES.txt` in the
beatLOM folder.
