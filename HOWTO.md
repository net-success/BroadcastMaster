# Broadcast Master | Quick start

Close your editing apps. Run the Windows installer and tick the tools you want. Reopen your editor. Keep the original media and work on a copy.

**Which tool should I use?** For a finished file, use the Windows app. For a stereo mix in Fairlight, use VST3. For two mono tracks in Media Composer, go to the AudioSuite steps below.

## 1. Windows app | Master a file

1. Open **Broadcast Master**. Click **Import media** and choose a WAV or video. For two matching mono WAVs, choose dual mono and load left and right in that order.
2. Keep **Magazine / Reportage** for a first try. Choose **EBU Only** if you just want loudness adjustment and peak protection.
3. Click **Preview**, then **Play**. Use the menu showing **B Master** to compare the original and the master. Delta lets you hear the difference alone.
4. Choose **Output folder**, then **Master & Render**. Open the new WAV and check the **QC report**. QC means quality control.

![Windows app after Preview. The playback menu is below the waveform and Master and Render is at the bottom right.](Studio.png)

The two video tools install automatically with the app. You only need the MSI.

## 2. VST3 | Finish a mix in Fairlight

1. Open the **Fairlight** page. In the mixer, add **Broadcast Master** as the last effect on the stereo output bus. Use one instance for the mix.
2. Stop at the start of your programme. Choose a preset and click **Analyze**.
3. Play the entire programme once. Do not skip, loop or bypass the effect. Stop at the end.
4. Click **Apply gain**. Return to the start and play the full programme again. Check **After**.
5. If **Refine gain** is available, click it and play through again to check. Export with the effect enabled. Leave any extra loudness normalization off.

![VST3 after applying gain. The middle button now says Refine gain.](VST3.png)

If playback was interrupted, start a fresh analysis. If the plug-in is missing, check that VST3 was selected in setup, restart your editor and rescan plug-ins.

## 3. AudioSuite | Media Composer 2025.12

**One stereo track?** Leave **Auto** on and press Avid's **Render** once. Check the finished audio.

**A1 and A2 are the left and right sides of one mix?** Use the two passes below. Do not pair separate dialogue and music tracks.

1. Duplicate your sequence. Mark the same start and end for both tracks. Select **A1 and A2 together**.
2. Open **AudioSuite** and choose **Broadcast Master**. Use **Multi-Input** if offered. Leave **Auto / Stereo + Dual mono** selected. Choose your preset now.
3. Use the **Render** button in Avid's AudioSuite window. The pictures show the plug-in panel. The Avid button is outside this panel.

### First click | Capture both sides

![Step one. Left and right are waiting.](Step1.png)

Press **Render** once. Wait for **L Captured** and **R Captured**. The first pass leaves the sound unchanged. You are halfway there.

### Second click | Write the master

![Step two. Both channels are captured and ready for the second Render.](Step2.png)

Keep both tracks selected. Do not move the marks or change the settings. Press **Render** again.

### Finished | Check both channels

![Both sides say Rendered. Mastering Complete shows the final measurements.](Complete.png)

Look for **L Rendered**, **R Rendered** and **Mastering Complete**. Listen to both sides. Check that left and right are in the correct order.

**Only one side captured, or starting another programme?** Select **New pair** when available. Check both tracks and marks, then start again with the first click. If you cannot confirm both sides, use the Windows app with two mono WAVs instead.

## Before delivery

Listen to quiet scenes, speech and loud peaks. Check the first and last frames. Measure the final export independently. Default targets are -23 LUFS for overall loudness and -1 dBTP for peaks. Follow the delivery instructions you received.

Read the [known limitations](LIMITS.md) before relying on the result. The examples use synthetic test audio.
