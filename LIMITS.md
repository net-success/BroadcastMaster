# Known limitations

## Loudness and peaks

- The default target is -23 LUFS with an internal tolerance of 0.1 LU. Silence, very quiet passages, very short items and peak limits can prevent a match. Review warnings before delivery.
- A synthetic sine test measured -19.86 dBTP internally and -20.97 dBTP in FFmpeg. Both were below the ceiling, but the readings differed by 1.11 dB. This is one example, not a maximum error or a correction to apply.
- Check the delivered file with a separate meter after any conversion. Encoding, sample-rate changes, other plug-ins and output faders can change the result. No broadcaster certification is claimed.

## Windows and video

- Windows x64 only. Unsigned downloads can be blocked. Follow your organisation's rules.
- Use stereo or two synchronized mono files with the same sample rate and length. Surround layouts are unsupported. For video, check the selected audio. Additional streams, metadata and timecode may be missing from a video copy.

## VST3 hosts

- Live readings cover the audio sent by the host. A jump, loop or bypass can invalidate the pass. Analyze again after editing. Check the final export with an independent meter.
- Scanner and test-host checks do not prove compatibility with every editor. Try a copy of a project before updating.

## AudioSuite is experimental

- This unsigned AAX build targets Media Composer 2025.12 for Windows. It may be rejected or absent from the menu. Pro Tools is unsupported. No approval or endorsement from Avid is claimed.
- Dual mono requires two Render passes over the same selection. The plug-in cannot verify Avid track numbers. Check the left and right sides by listening. Use New pair when switching programmes.
- If the host rejects the plug-in, use the standalone app. Do not change host security settings.
