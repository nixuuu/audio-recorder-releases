<p align="center">
  <img src="assets/icon.png" width="116" height="116" alt="Audio Recorder app icon">
</p>

<h1 align="center">Audio Recorder</h1>

<p align="center">
  Record one app, your microphone, or everything playing on your Mac.<br>
  Save separate tracks and a mix in a single take.
</p>

<p align="center">
  <strong>macOS 15 or later · Apple silicon</strong><br>
  <a href="https://github.com/nixuuu/audio-recorder-releases/releases/latest">Download for macOS</a> ·
  <a href="#install">Install</a> ·
  <a href="#your-first-recording">First recording</a> ·
  <a href="#recordings-library">Recordings library</a> ·
  <a href="#edit-a-recording">Edit a recording</a> ·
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

1. Open the [latest release](https://github.com/nixuuu/audio-recorder-releases/releases/latest).
2. Under **Assets**, download the ZIP ending in `-macos-arm64.zip`. GitHub’s **Source code** archives contain this guide and its images.
3. Unzip the download, move **Audio Recorder.app** to **Applications** and open it.

Allow **Microphone** access for hardware inputs and **Screen & System Audio Recording** access for app or system audio. You can revisit both in **System Settings → Privacy & Security**.

## Your first recording

### Quick Record

Click the waveform in the Mac menu bar or choose **Audio Recorder → Quick Record…**. Select **Microphone**, **System Audio**, **Microphone + System Audio** or a running **Application**. Recording starts immediately using the format and folder in Settings.

Choose **Pause** to leave a break out of the file. Inputs, meters and monitoring stay live. **Resume** continues the same take. Choose **Stop** to save, then open the session in **Sessions** to play it back.

![Paused Quick Record session with the microphone and system audio connected to a limiter and a stereo WAV recorder](assets/quick-record.png)

The menu bar shows elapsed time for one session or the number of active sessions. Closing the windows leaves recording active. Enable **Open Menu with ⌃⌥⌘R** to open the menu from another app.

<p align="center">
  <img src="assets/paused.png" width="700" alt="Paused session with a frozen timer and Resume and Stop controls">
</p>

### Custom sessions

Choose **New session**, add an **Input** and a **File Recorder**, then drag a connection between their ports. Select the recorder to choose a format and folder. Press **Start**, speak a few words, then press **Stop** and open **Takes**. Choose **… → Add to Favorites** on a session card to start that setup from the menu bar.

<p align="center">
  <img src="assets/sessions.png" width="700" alt="Light Sessions window with five saved setups and individual Start buttons">
</p>

Use **Sessions** to switch between setups or run several at once. Choose **… → Export session…** to share a setup, then **Import…** on the other Mac. The JSON file includes modules, connections and settings. It excludes recordings, but may contain app names, device names and folder paths. Review it before sharing.

## Recordings library

Press **⌘L** or click **Library** in Sessions. Search by recording title, session, app, tag or marker note. Click a star to save a favorite. Use **…** to edit tags, rename a recording or reveal it in Finder. Deleting a session keeps its recordings in the library.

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

Studio Gain illustrates how an installed plug-in appears. Use trusted Apple silicon VST3 effects with stereo input and output at 48 kHz. Plug-ins have your file access.

The library saves your edits and keeps playing the original file. Keep that file available. To share the edited audio, press **⌘E** and export the full edit or the selection as a new WAV, FLAC or Ogg Opus file.

## Updates

Stop active sessions and wait for the last take to finish saving. Choose **Audio Recorder → Check for Updates…** to look for a new version. The app checks GitHub when you ask. Your recordings and sessions stay on your Mac.
