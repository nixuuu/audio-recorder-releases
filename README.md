<p align="center">
  <img src="assets/icon.png" width="116" height="116" alt="Audio Recorder app icon">
</p>

<h1 align="center">Audio Recorder</h1>

> **Audio Recorder has moved to [itsoltech/audio-recorder](https://github.com/itsoltech/audio-recorder).**
> Get the [latest download](https://github.com/itsoltech/audio-recorder/releases/latest), [user guide](https://github.com/itsoltech/audio-recorder/blob/main/docs/guide.md) and [source code](https://github.com/itsoltech/audio-recorder) there. This repository stays online for updates from version 0.6.1 and earlier.

<p align="center">
  Record one app, your microphone, or the system mix on Mac or Windows.<br>
  Save separate tracks and a mix in a single take.
</p>

<p align="center">
  <strong>macOS 15+ (Apple silicon) · Windows 11 (x64)</strong><br>
  <a href="https://github.com/itsoltech/audio-recorder/releases/latest">Download the latest release</a> ·
  <a href="#install">Install</a> ·
  <a href="#your-first-recording">First recording</a> ·
  <a href="#recordings-library">Recordings library</a> ·
  <a href="#edit-a-recording">Edit a recording</a> ·
  <a href="#startup-and-background">Startup and background</a> ·
  <a href="#updates">Updates</a>
</p>

![Dark session editor with separate microphone and FaceTime paths feeding two WAV recorders and a shared FLAC recorder](assets/studio-interview.png)

### Inside a session

In the **Studio interview** example above, the host’s microphone passes through noise reduction, EQ and compression. The guest’s voice comes from FaceTime on a separate path. Each voice goes to its own mono WAV file, and both feed a stereo FLAC mix. You can listen to the mix right away and still edit either voice later.

- **Choose your sources.** Capture a single app, system audio or a hardware input.
- **Shape the sound.** Adjust gain, tame peaks with a limiter and check levels with a meter.
- **Choose a format.** Record mono or stereo WAV and FLAC at 16 or 24 bits, or Ogg Opus at 16–256 kbps.
- **Review a take.** Open the session’s Takes panel to see the waveform and play back the recording.

## Install

Open the [latest release](https://github.com/itsoltech/audio-recorder/releases/latest) and choose the ZIP for your computer under **Assets**.

| Platform | Download | Installation |
| --- | --- | --- |
| macOS 15 or later, Apple silicon | `-macos-arm64.zip` | Unzip the file, move **Audio Recorder.app** to **Applications** and open it. |
| Windows 11, x64 | `-windows-x64.zip` | Extract the whole ZIP to a writable local folder. Keep **Licenses** beside **Audio Recorder.exe** and run the app as a standard user. |

**Windows** may show an unknown publisher warning because the EXE has no Authenticode signature. The standalone EXE, XML and JSON assets serve the in-app updaters. GitHub’s **Source code** archives in the new repository are for developers.

On **macOS**, allow **Microphone** access for hardware inputs and **Screen & System Audio Recording** for app or system audio in **System Settings → Privacy & Security**. On **Windows**, allow desktop apps to access the microphone in **Settings → Privacy & security → Microphone**.

## Your first recording

### Quick Record

On Windows, open **Sessions → Quick Record**. On Mac, click the waveform in the menu bar or choose **Audio Recorder → Quick Record…**. Select **Microphone**, **System Audio**, **Microphone + System Audio** or a running **Application**. Recording starts immediately using the format and folder in Settings.

Choose **Pause** to leave a break out of the file. Inputs, meters and monitoring stay live. **Resume** continues the same take. Choose **Stop** to save, then open the session in **Sessions** to play it back.

![Paused Quick Record session with the microphone and system audio connected to a limiter and a stereo WAV recorder](assets/quick-record.png)

On Mac, the menu bar shows elapsed time for one session or the number of active sessions. Closing the windows leaves recording active. Enable **Open Menu with ⌃⌥⌘R** to open the menu from another app.

<p align="center">
  <img src="assets/paused.png" width="700" alt="Paused session with a frozen timer and Resume and Stop controls">
</p>

### Custom sessions

Choose **New session**, add an **Input** and a **File Recorder**, then drag a connection between their ports. Select the recorder to choose a format and folder. Press **Start**, speak a few words, then press **Stop** and open **Takes**. On Mac, choose **… → Add to Favorites** on a session card to start that setup from the menu bar.

<p align="center">
  <img src="assets/sessions.png" width="700" alt="Light Sessions window with five saved setups and individual Start buttons">
</p>

Use **Sessions** to switch between setups or run several at once. Choose **… → Export session…** to share a setup, then **Import…** on the other computer. The JSON file includes modules, connections and settings. It excludes recordings, but may contain app names, device names and folder paths. Review it before sharing.

## Recordings library

Press **⌘L** on Mac or **Ctrl+L** on Windows, or click the cassette icon in **Sessions**. Search by recording title, session, app, tag or marker note. Click a star to save a favorite. Use **…** to edit tags, rename a recording or show it in Finder or File Explorer. Deleting a session keeps its recordings in the library.

![Recordings library playing a studio interview at 1.25× with numbered markers and a loop from 12 to 30 seconds](assets/recordings.png)

To review part of an interview, select the recording and press **Space**. Click the waveform where the passage starts and set **A**, then set **B** at the end. The player repeats the highlighted section until you click **×**.

- Use **−5 s** and **+5 s** to jump through a take. Zoom up to 64× and scroll across the waveform.
- Click **+ Marker** to bookmark a position, add a note with the pencil and click a numbered flag to jump back.
- Adjust playback speed from 0.5× to 2×. This changes pitch too. Click the speed value to reset it to 1×.

## Edit a recording

Select a take in **Library** and press **E**. Drag across the waveform to select a passage. Press **L** to loop it and **Space** to play or pause.

- **Trim** keeps the selection. **Cut** removes it. To silence a cough without changing the timing of the interview, use **Mute**.
- Add a fade or normalize the peak to −1 dBFS. Press **F** to add gain, a limiter, a compressor, 5-band EQ or speech denoise to the selection or the full recording.
- Adjust a VST3 effect while the passage plays. **Bypass** lets you compare the sound. Use **Pop out** for a separate window, **Dock** to bring it back and **Close & save** to keep the settings.

![Recording editor looping a passage with the Studio Gain example VST3 effect below the waveform](assets/recording-editor.png)

Studio Gain illustrates how an installed plug-in appears. Use trusted VST3 effects with stereo input and output at 48 kHz. Choose Apple silicon plug-ins on Mac and x64 plug-ins on Windows. Plug-ins have your file access.

The library saves your edits and keeps playing the original file. Keep that file available. To share the edited audio, press **⌘E** on Mac or **Ctrl+E** on Windows and export the full edit or the selection as a new WAV, FLAC or Ogg Opus file.

## Startup and background

Open **Sessions → Settings → Startup and background**. Both switches are off by default. Turn on the first to open Audio Recorder when you sign in. Turn on both to start with just the menu bar or system tray icon. Signing in never starts a recording.

- **Mac** — Turn on **Hide from the Dock when the last window closes**. Choose **Open Audio Recorder** from the waveform menu to bring back Sessions. macOS may ask you to approve **Open at login** in System Settings.
- **Windows** — Turn on **Keep running in the system tray when Sessions closes**. Click the tray icon to reopen Sessions or right-click it for Recordings and Quit. If you move the portable EXE, enable **Open at sign-in** again from its new folder.

Active sessions continue when you close the windows in background mode. Use **Quit** to exit the app completely.

## Updates

Open **Sessions → Settings → Automatically check for updates**. Choose **Hours** (use − and + to set 1–23 hours), **Daily**, **Weekly** or **Monthly**. Leave **Never** selected for manual checks only. Automatic checks run while the app is open, including in the background. A check due during recording or saving waits until the app is idle.

When a new version is available, choose **Update…** in Sessions or **Later** to hide the notice until the next launch. Automatic checks fetch signed release information from GitHub. You decide when to download and install. Your recordings and sessions stay on your computer.

Before updating, stop active sessions, wait for the last take to finish saving and close any recording editors. To check manually, choose **Sessions → Settings → Check for Updates…**. On Mac you can also use **Audio Recorder → Check for Updates…**. On Windows choose **Download and Restart** to confirm.
