# XY MIDI Pad

A touch pad for Elektron devices (built and tested around the **Syntakt**) that runs in the Chrome browser on Android,
plus a small **Manager** to record, trim and send samples and to back up projects and sounds over the same USB cable.
No installation of extra software, no account, nothing is uploaded anywhere.

## Pad

- XY touch pad for the **FX track** of the Syntakt: analog filter, reverb send and pan. It never touches the overdrive, the volume, the delay, the reverb settings or your tracks
- No delay on purpose: delay feedback can run away into an endless loop, a reverb always dies away
- While your finger is down the effect is on, when you let go it is off: filter OFF, reverb send 0 (the reverb rings out), pan in the middle
- 10 presets in a dropdown, made for free tekno, tribe and acid:
  - Filter: Highpass (bass cut on the kick), Lowpass 24 dB, Lowpass 12 dB (acid resonance), Bandpass, Notch
  - Filter + Reverb: Highpass + Reverb, Lowpass + Reverb, Bandpass + Reverb
  - Reverb: Reverb + Pan
  - Build-up: hold to build (the bass goes, the reverb swells), let go to drop
- Hold keeps the effect on after you let go
- **Spectrogram** above the pad to watch the sound while you play, made for **sidechain pumping**: frequency up the side (log scale, Full or Bass range), time to the left (4 seconds), and a strip with the level of three bands. Tap the picture to freeze it. It listens to the phone's audio input: the microphone, or a USB audio input if Android offers one for your device (choose it in Settings, Audio input)
- Other Elektron devices are detected, but the pad supports the Syntakt only for now

## Manager (Syntakt only for now)

- **Record** from the phone microphone or the chosen audio input (max. 5 seconds, with a level meter), or open an audio file (WAV, MP3, M4A ...)
- **Trim**: two handles, Trim, Undo, Reset. Nothing else, on purpose.
- **Send** to any of the 64 sample slots (converted to 48 kHz, mono, 16 bit)
- **Samples**: list the samples on the device, edit one again, save as WAV, save all as ZIP, delete
- **Backup**: save projects and sounds as files and restore them

> **Please read:** the transfer protocol was reverse-engineered by the Elektroid project and is ported here.
> It is checked byte by byte against Elektroid's code and against a simulated device, but it has **not been tested on every
> device and OS version**. Overwriting a slot cannot be undone: the app always asks first, but **save your projects before you
> restore or overwrite anything**. Use at your own risk.

## Use it on your phone

You need an Android phone with Chrome, a USB-C cable (or OTG adapter) and the device in USB MIDI mode.
iPhone / Safari has no Web MIDI and does not work.

1. Open the page of this project (GitHub Pages) in Chrome on the phone.
2. Chrome menu, **Install app** (or **Add to Home screen**). The app gets its own icon and also starts offline.
3. Connect the device, open the app and allow MIDI access. In the Manager, tap **Connect** and allow "system exclusive" access.

## Put it on GitHub Pages

1. Create a repository, upload all files of this folder.
2. Settings, Pages, "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute the app is at `https://YOURNAME.github.io/REPOSITORY/`.
4. When you change the app: raise the version number in `sw.js` (`xy-midi-pad-v11` to `v12`) so phones fetch the new files.

Files: `index.html` (the whole app in one file), `sw.js` (offline support), `manifest.webmanifest` and `icons/` (installable app),
`privacy.html` (privacy policy, put your e-mail address in place of `CONTACT_EMAIL`).

## License and credits

GNU General Public License v3 or later, see `LICENSE`. The file transfer code is a JavaScript port of the protocol work in
[Elektroid](https://github.com/dagargo/elektroid) by David Garcia Goni (GPL-3.0), which is why this app is GPL-3.0 as well.
Not made or approved by Elektron; "Elektron" and "Syntakt" belong to their owners.
