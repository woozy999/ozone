<p align="center"><img src="docs/images/logo.webp" width="100%" alt="Ozone"></p>

<p align="center"><b>A breath of fresh air for your music files.</b><br>Finds the fakes, cleans the names, evens out the loudness, and never touches an original without asking.</p>

<p align="center">
<a href="https://github.com/woozy999/ozone/releases/latest"><img src="https://img.shields.io/github/v/release/woozy999/ozone?style=flat-square&color=2783f4&label=release" alt="Latest release"></a>
<img src="https://img.shields.io/badge/Windows-10%20%2F%2011-2783f4?style=flat-square" alt="Windows 10 and 11">
<a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-86b5f7?style=flat-square" alt="MIT licence"></a>
</p>

<p align="center"><a href="https://github.com/woozy999/ozone/releases/latest"><b>Download</b></a> · <a href="#what-it-does">What it does</a> · <a href="#how-it-spots-a-fake">How it spots a fake</a> · <a href="#getting-it">Getting it</a> · <a href="#privacy">Privacy</a></p>

<p align="center"><img src="docs/images/film.webp" width="100%" alt="Three tracks go by. A messy file name turns into a clean one and the track is found genuine; the next is a fake lossless file; the last is raised from -18.2 to -9 LUFS"></p>

Ozone is a Windows app for DJs and collectors. Drop in a folder of downloads, and a moment later you know which files are
what they claim to be, every name reads the way it should, and the tracks are ready to export for your next set.

![Ozone in its dark theme: the track list with a verdict for each file, the tags of the chosen track, and the player](docs/images/main.webp)

## What it does

**It checks the real quality.** A 320 that was once a 128, a FLAC made from an MP3, "hi-res" that was only stretched: each file
gets a verdict in the list, *Genuine*, *Suspect*, *Fake* or *Unclear*. Click it to see the spectrogram and the reasons in plain words.
If your ears know better, mark the track as genuine and Ozone remembers.

**It cleans up names.** Beatport numbers, underscores, `[FREE DL]`, `www.site.com`, SHOUTING: gone, with a preview of every new name
before anything changes. The rules are yours to switch, add to, and save as presets.

**It edits everything else, too.** Artist, title, album, genre, year, BPM, key, label, rating and artwork, for one track or hundreds at once.

**It evens out the loudness.** Each track shows its LUFS and true peak. Pick a target, and quiet rips come up on export without
clipping. The number you see for *After export* is measured, not guessed.

![Three panels side by side: a fake 320 whose sound stops at 15.6 kHz, a genuine one that reaches 19.9 kHz, and the loudness of a track before and after export](docs/images/evidence.webp)

**It plays anything at once,** with a coloured waveform you can scrub and zoom, a VU meter, peak meters, live LUFS, a spectrum and a stereo scope.

**It exports the way you want.** Keep each format or turn it into MP3 320, sort into folders such as `{genre}` or `{quality}/{artist}`,
and choose what happens when a file is already there. Exporting always makes new files.

**It can tell whose copy leaked.** Give each person a copy with a hidden code after the end of the track. The music itself stays the same, byte for
byte, and if one turns up where it should not, Ozone tells you whose it was.

<table>
  <tr>
    <td width="50%"><img src="docs/images/names.webp" alt="Naming rules with a preview of the new file names"><br><sub><b>Naming rules</b>: see every new name before you apply it</sub></td>
    <td width="50%"><img src="docs/images/trace.webp" alt="The leak tracing window"><br><sub><b>Leak tracing</b>: one name per line, one copy for each</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/appearance.webp" alt="The appearance settings"><br><sub><b>Appearance</b>: theme, colour, glass, movement</sub></td>
    <td width="50%"><img src="docs/images/setup.webp" alt="The setup window with Update, Repair and Remove"><br><sub><b>Setup</b>: update, repair or remove, in one window</sub></td>
  </tr>
</table>

## It takes on the colours of your music

The window is glass over a slow field of colour, taken from the artwork of the track you play. Press play, and the new colours
spread out from the button. Prefer it calm? Choose one theme colour, a plain background, or no movement at all.

![The same window in green and in red, each time matching the artwork of the track](docs/images/colours.webp)

There is a light theme as well. Text stays readable on any artwork, and if Windows is set to show no animations, Ozone keeps still.

![Ozone in its light theme](docs/images/light.webp)

## How it spots a fake

An MP3 throws away the highest sounds, and saving it again at a higher bitrate, or as WAV or FLAC, does not bring them back.
Ozone looks for what is left behind:

| It looks for | Because |
|---|---|
| **Where the sound stops** | 128 kbps ends near 16 kHz, a real 320 near 20 kHz |
| **A wall** | a cliff at the same height all through the track; real music fades out gradually |
| **Traces of an earlier encode** | MP3 and AAC leave a pattern in the quiet details, even inside a perfect-looking WAV |

It is careful with old and dark recordings: where the highs were always soft, it says *Unclear* instead of *Fake*. And it does not know everything:
files made from Opus (YouTube, for example) leave no such pattern, so a hard stop there is only *Suspect*. For those, trust your ears.

| Files | Names, tags, artwork | Quality and loudness | Convert to MP3 320 |
|---|:---:|:---:|:---:|
| MP3, WAV, AIFF, FLAC | yes | yes | yes |
| M4A | names only, tags are read | yes | yes |
| OGG | names only | yes | yes |

## Your originals are safe

- Nothing in your files changes until you press **Update originals** and confirm. You see the full list of changes first.
- Writing tags never touches the sound, and each file is checked before it takes the place of the old one.
- Deleted files go to the Recycle Bin, never straight into nothing.
- Cue points, play counts and whatever else other programs keep in the tags stay where they are.

## Getting it

Download one of these from the [latest release](https://github.com/woozy999/ozone/releases/latest):

| | |
|---|---|
| **`Ozone-Setup-….exe`** | installs Ozone, with a Start menu entry and, if you like, a desktop shortcut. No administrator needed |
| **`Ozone-…-x64.zip`** | nothing to install: unzip it and run `Ozone.exe` |

Run the setup again, or choose *Modify* under *Installed apps*, to update, repair or remove Ozone.

> [!NOTE]
> The files are not signed yet, so Windows may say *Windows protected your PC* the first time. Click **More info**, then **Run anyway**.
> Only download Ozone from this page.

**Updates** come from inside. Ozone downloads a new version, checks that it is complete, and shows a button at the top. Nothing is installed until
you press it, and *Settings → About* has a switch to stop looking.

## Keys

| Keys | |
|---|---|
| <kbd>Enter</kbd> | play the chosen track |
| <kbd>Space</kbd> | play or pause |
| <kbd>←</kbd> <kbd>→</kbd> | skip 10 seconds; with <kbd>Shift</kbd> the previous or next track |
| <kbd>↑</kbd> <kbd>↓</kbd> | move through the list |
| <kbd>X</kbd> | mark for export |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | choose every track shown |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | update originals, after showing you what will change |
| <kbd>Ctrl</kbd>+<kbd>V</kbd> | paste artwork |
| <kbd>Delete</kbd> | take tracks off the list; with <kbd>Shift</kbd> move the files to the Recycle Bin |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | settings |

## Privacy

No account, no tracking. Your music is checked on your own computer and never leaves it. Ozone goes online for one thing: asking GitHub
whether there is a new version, and downloading it. You can switch that off.

## Licence

Ozone is free, under the [MIT licence](LICENSE). MP3s are made with LAME (LGPL), through [wasm-media-encoders](https://github.com/arseneyr/wasm-media-encoders) (MIT).

<sub>All artists, tracks and covers in the pictures are made up. Windows is a trademark of Microsoft; Ozone is an independent project.</sub>
