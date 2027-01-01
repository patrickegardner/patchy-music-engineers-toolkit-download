# Patchy Music Engineer's Toolkit

Five tools for recording and mix engineers, in one Mac app: **Take Counter** (counts and notes your takes while you loop-record in Pro Tools, with a mini player that floats over Pro Tools), **Comp Match** (finds the best take for each phrase and builds the comp), the **DAW Converter** (Pro Tools sessions to Logic Pro projects and Ableton Live sets, and Live sets back to Pro Tools), **Recall** (the session's input list, outboard photos, work log and Behringer P16-M headphone mixes) and **Loop Jam** (loops what you just played while Pro Tools keeps recording).

**Download:** [Macs with Apple silicon (M1 or newer)](https://github.com/patrickegardner/patchy-music-engineers-toolkit-download/releases/latest/download/Patchy_Music_Engineers_Toolkit.dmg) · [Macs with an Intel processor](https://github.com/patrickegardner/patchy-music-engineers-toolkit-download/releases/latest/download/Patchy_Music_Engineers_Toolkit_Intel.dmg)

1. Open the download and drag **Patchy Music Engineer’s Toolkit** into **Applications**. Replace the old one if macOS asks.
2. Open it from Applications. macOS asks once if you want to open it, because it came from the internet: click **Open**.

The Toolkit opens in your browser, with a **PM** in the menu bar.

**Updating:** from build 109 on, the Toolkit updates itself. Coming from an older build, quit the Toolkit from the PM menu, then download and install it as above. Your settings and logs are kept. If you had the older version that installed through Terminal, they are copied into the new app the first time it opens, and it asks if the old version can go to the Trash.

Needs macOS 13 or newer and Pro Tools 2025.6 or newer. Current build: build 110.

## New in build 110

- **Comp Match: Edit drums (new).** Select all your drum tracks in Pro Tools, open Comp Match and press **Edit drums**. It lines up the comp they're showing with the grid, all tracks together, on new "BD" playlists, so your untimed comp stays as it is. It doesn't pick drum takes. Not yet tried on a full song.
  - It needs a Pro Tools fade preset called **Patchy 3 ms** (a 3 ms equal-power crossfade), or another preset you name under Advanced.
  - The first time, macOS asks if the Toolkit may control System Events: click **Allow**.
- **DAW Converter:** a fader at -6.0 dB in Pro Tools now reads -6.0 in Logic Pro.

## New in build 109

- **The Toolkit updates itself from now on.** It looks for a new build every few hours, downloads and checks it, and then offers **Restart to Update** in the PM menu and on the module select screen. If you don't choose it, the new build goes in when you quit, or once the Toolkit hasn't been used for a while. It never restarts while a session is open in Pro Tools or takes are being counted. You can turn this off in the PM menu (**Update Automatically**).
- **On build 108 or older:** download the newest build yourself, this one time. After that it's automatic.
- **Comp Match:** the scores on the picked takes are easier to read.
- **DAW Converter:** a new footer.

## New in build 108

- **All tools:** a new look.
- **Comp Match:** comps the track you select in Pro Tools, and shows the waveforms of the takes with the parts that go into the comp marked. Not yet tried on real takes in Pro Tools.
- **DAW Converter 1.0.5:** a guide that shows where your session can go. Fader levels, hardware outputs, the click and the pan law now carry over right to Logic Pro and Ableton Live.
- **Recall, P16-M Mixers:** scribble strips to print, as a PDF or a Word file, in five fonts.

## New in build 106

- **Take Counter and Comp Match:** each Loop Record pass is now cut at the loop's exact length, so Comp Match reads long runs of passes right.
- **Take Counter:** recording straight after you set a new loop or change the record mode is logged right.
- **Recall:** forgets a session once you close it in Pro Tools.

## New in build 105

- **One Mac app:** no installer and no Terminal window. Everything it needs is inside, the speech recognizer too, so voice commands no longer need Homebrew.
- **Two downloads:** one for Apple silicon, one for Intel. The Intel version has been checked on an Apple silicon Mac only, not on an Intel Mac yet.
- **P16-M Mixers** is now part of Recall.
- **Take Counter:** takes end where you punch out, and a last Loop Record pass that you stop partway ends where you stopped.
- **DAW Converter:** a clip's steady gain in Pro Tools now carries over to Logic Pro projects as well as Ableton Live. Logic stops at -30 and +30 dB, and the report names clips beyond that. Gain that moves inside a clip still comes in at 0 dB, with a warning. Converted Live sets no longer open with "Sample Offline".

## New in build 100

- **DAW Converter:** a clip's steady gain in Pro Tools now carries over to Ableton Live.
- **Take Counter:** a take no longer gets the wrong end time when Loop Jam makes a loop during it. The recordings themselves were never affected. (Tested with a simulated Pro Tools so far.)

## New in build 98

- **Recall:** a photo with a faceplate drawing now shows the whole photo above it, not a crop.

## New in build 97

- **Signed and checked by Apple:** the Toolkit's app now carries Patchy Music's Apple Developer ID and has been checked by Apple, so it opens with a normal double-click. macOS asks once each for your Documents folder (Recall and P16-M Mixers keep their files there), the microphone (voice commands) and controlling Pro Tools' menus (Loop Jam's track setup), always in the Toolkit's own name.
- **Recall:** colour faceplates for nine outboard units, to set the knobs and switches next to your photos.

## New in build 96

- Session Recall is now called **Recall**.

## New in build 95

- **Loop Jam:** one press loops the last bars, a highlighted part or the round you're playing in Loop Record, until you stop. Your recordings aren't changed. It has undo, foot pedals, spare loop tracks for layers, and ½ or 2× time for each loop or for Pro Tools' tempo. Open it from the module select screen, the PM menu, or with Control-Option-Command-Y.
- **Voice commands and spoken notes:** "Jam, loop the last four bars of the bass", "Patchy, keep", "Patchy, note, second line was flat". Off until you switch it on. Commands and notes are worked out on your Mac. (Since build 105 everything voice needs is inside the app.)

**Not tested yet:** voice with a live microphone (only with recorded speech), real foot controllers, and TrackPunch (it needs Pro Tools Ultimate).

**Can't do yet:** loop MIDI; make loop tracks while recording; change a loop's speed in Loop Record; carry a quantize over to a new speed; change the tempo of a session that already has tempo or meter changes.

## License
All rights reserved. This is a private test build shared for evaluation only. See LICENSE.
