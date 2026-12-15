# Broadcast Master

**Audio mastering for television and documentary editors on Windows.**

Finish a stereo mix or a pair of mono tracks, compare the result at matched loudness and check the exported WAV. Audio stays on your computer. No subscription or account is required.

[Review the private release draft](https://github.com/net-success/BroadcastMaster/releases) · [Read the terms](TERMS.md) · [Support on Ko-fi](https://ko-fi.com/netsuccess)

![Broadcast Master showing a four-second synthetic test signal and measured loudness before and after mastering](Studio.png)

[Quick start with screenshots](HOWTO.md) · [Known limitations](LIMITS.md)

## Choose your workflow

Choose **App-VST3-AAX-UNSIGNED** for all three components, or **App-VST3** for the edition without AudioSuite. Run only one installer. Select the components you need during setup.

If you already have 0.13.0 installed, uninstall it before switching editions or installing this repackaged build. Your presets are preserved.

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

Read the [terms, safety guidance and liability limits](TERMS.md) before installation. Close your hosts, run the MSI with administrator rights and select your components. Windows may block unsigned software. Follow your organisation's security policy.

Use **Installed apps → Broadcast Master Suite** to change or remove components. Your personal presets are preserved.

This preview has no broadcaster certification. True-peak measurements can differ between meters. Keep the original media and verify timing, channel order and loudness after export.

## Support the project

If Broadcast Master saves you time in the edit suite, you can [support the project on Ko-fi](https://ko-fi.com/netsuccess). Contributions are optional. All features are free, including for professional use.


