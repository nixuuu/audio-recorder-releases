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
  <a href="https://github.com/nixuuu/audio-recorder-releases/releases">Releases</a> ·
  <a href="#install">Install</a> ·
  <a href="#your-first-recording">First recording</a> ·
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

1. Open [Releases](https://github.com/nixuuu/audio-recorder-releases/releases). If the list is empty, the first public build is still in preparation.
2. Under **Assets**, download the ZIP ending in `-macos-arm64.zip`. GitHub’s **Source code** archives contain this guide and its images.
3. Unzip the download, move **Audio Recorder.app** to **Applications** and open it.

Allow **Microphone** access for hardware inputs and **Screen & System Audio Recording** access for app or system audio. You can revisit both in **System Settings → Privacy & Security**.

## Your first recording

Choose **New session**, add an **Input** and a **File Recorder**, then drag a connection between their ports. Select the recorder to choose a format and folder. Press **Start**, speak a few words, then press **Stop** and open **Takes**.

<p align="center">
  <img src="assets/sessions.png" width="700" alt="Light Sessions window with five saved setups and individual Start buttons">
</p>

Use **Sessions** to switch between setups or run several at once. Choose **… → Export session…** to share a setup, then **Import…** on the other Mac. The JSON file includes modules, connections and settings. It excludes recordings, but may contain app names, device names and folder paths. Review it before sharing.

## Updates

Stop active sessions and wait for the last take to finish saving. Choose **Audio Recorder → Check for Updates…** to look for a new version. The app checks GitHub when you ask. Your recordings and sessions stay on your Mac.
