# Broadcast Master

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4) ![Architecture x64](https://img.shields.io/badge/Architecture-x64-0969DA) ![Freeware](https://img.shields.io/badge/Freeware-Free-238636) ![Version 0.13.0 Beta](https://img.shields.io/badge/Version-0.13.0%20Beta-D97706)

**Windows 10 (22H2) or Windows 11 · x64 only**

The portable app, VST3 plug-in and experimental unsigned AAX AudioSuite plug-in are Windows builds. macOS is currently unsupported.

**Audio mastering for television and documentary editors.**

Finish a stereo mix or a pair of mono tracks, compare the result at matched loudness and check the exported WAV. Audio stays on your computer. No subscription or account is required.

[Download the Windows beta](https://github.com/net-success/BroadcastMaster/releases/tag/v0.13.0-beta.1) · [Read the terms](TERMS.md) · [Support on Ko-fi](https://ko-fi.com/netsuccess)

![Broadcast Master showing a four-second synthetic test signal and measured loudness before and after mastering](Studio.png)

[Quick start with screenshots](HOWTO.md) · [Known limitations](LIMITS.md)

## Choose your workflow

The **Portable** ZIP includes the app, FFmpeg and FFprobe. The **VST3** ZIP contains the plug-in folder for your editor. The **AAX-UNSIGNED** ZIP contains the experimental AudioSuite plug-in for private testing in Media Composer 2025.12. Do not redistribute.

Right-click a ZIP and choose **Extract All**. Read the [folder and migration guide](HOWTO.md) before replacing any existing plug-in.

| Component | Workflow |
| --- | --- |
| Windows app | Import WAV or video, compare original and master, listen to the difference and export 24-bit WAV with a QC report. FFmpeg and FFprobe are included. |
| VST3 | Process a stereo mix in a compatible host such as DaVinci Resolve Fairlight. Play the full programme to measure loudness and verify the final export separately. |
| AudioSuite · experimental | For Media Composer 2025.12 on Windows x64. The unsigned AAX plug-in may be rejected by the host. Pro Tools is unsupported. |

## First mix

1. Back up your work. Open a stereo file or select two synchronized mono WAV files in the Windows app.
2. Start with **Magazine / Reportage** or choose **EBU Only** to skip creative dynamics processing. The default targets are −23 LUFS integrated and −1 dBTP.
3. Choose **Preview**, compare at matched loudness and listen to quiet scenes as well as dialogue.
4. Choose **Master & Render**. Review the report and independently check the final file against your delivery requirements.

For AudioSuite dual mono, work on a duplicate sequence. Select both tracks over the same range. The first capture pass is not the final master. Follow the step indicator and check both channels after the final render.

## Installation and safety

Read the [terms and safety guidance](TERMS.md). Run **BroadcastMaster.exe** from a writable folder. Keep its two video tools beside it. Windows may block unsigned software. Follow your organisation's security policy.

Close your editor first. Copy the entire **Broadcast Master.vst3** folder into `%CommonProgramFiles%\VST3` or the entire **Broadcast Master.aaxplugin** folder into `%CommonProgramFiles%\Avid\Audio\Plug-Ins`. Windows may request administrator approval. Restart the editor.

This preview has no broadcaster certification. True-peak measurements can differ between meters. Keep the original media and verify timing, channel order and loudness after export.

## Support the project

If Broadcast Master saves you time in the edit suite, you can [support the project on Ko-fi](https://ko-fi.com/netsuccess). Contributions are optional. All features are free, including for professional use.



