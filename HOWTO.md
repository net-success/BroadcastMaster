# Broadcast Master | Quick start

## Start here | Windows x64 ZIPs

Right-click the ZIP you need and choose **Extract All**. Open the extracted folder. Keep your original media and work on a copy.

### Portable app

1. Extract the **Portable** ZIP into a folder you can write to, such as Documents or a USB drive.
2. Keep **BroadcastMaster.exe**, **ffmpeg.exe** and **ffprobe.exe** together. Double-click **BroadcastMaster.exe**. No installer is needed.
3. Choose an output folder each time you open the app. Settings and saved presets travel in **Data** next to the app. Close the app before moving it. Windows may also use temporary storage.

### VST3 and AAX | Copy the whole folder

Close the editor first. If you previously installed the same plug-in with the MSI, use **Installed apps > Broadcast Master Suite > Modify** to remove that component before copying a replacement. Back up your presets first. The portable app can run separately without removing your installed app.

Open File Explorer. Paste **one** destination below into its address bar. Press Enter. Copy the complete folder named in bold from the extracted ZIP into that destination. Keep the Contents folder and everything inside it.

**VST3 for Resolve / Fairlight** — copy **Broadcast Master.vst3** to one location only.

- All users (recommended) — `C:\Program Files\Common Files\VST3`
- Current user, if your editor scans it — `%LOCALAPPDATA%\Programs\Common\VST3`

**AudioSuite for Media Composer** — copy **Broadcast Master.aaxplugin** to `C:\Program Files\Common Files\Avid\Audio\Plug-Ins`.

If Windows is installed on another drive, use `%CommonProgramFiles%\VST3` or `%CommonProgramFiles%\Avid\Audio\Plug-Ins`. Writing to Program Files usually requires administrator approval. Reopen the editor and rescan plug-ins if necessary. The unsigned AAX build may be rejected.

**Check the result.** The plug-in folder should contain **Contents** directly. Avoid a second nested folder with the same name. Never copy just the file inside x64 or x86_64-win.

### Update or remove

- App — extract the new version into a fresh folder. With the app closed, copy your old **Data** folder into it. If migrating from the installed app, copy only Settings05.xml and Presets from `%APPDATA%\Broadcast Master` into **Data**. Keep the original files. To remove the portable app, save your presets and exports elsewhere, then remove its extracted folder.
- Plug-ins — close the editor. Move only the manually copied Broadcast Master bundle outside the scan folder. Copy in the new bundle for an update. Restart the editor. Keep the old bundle until your projects have been checked.

**Which tool should I use?** For a finished file, use the Windows app. For a stereo mix in Fairlight, use VST3. For two mono tracks in Media Composer, go to the AudioSuite steps below.

## 1. Windows app | Master a file

1. Open **Broadcast Master**. Click **Import media** and choose a WAV or video. For two matching mono WAVs, choose dual mono and load left and right in that order.
2. Keep **Magazine / Reportage** for a first try. Choose **EBU Only** if you just want loudness adjustment and peak protection.
3. Click **Preview**, then **Play**. Use the menu showing **B Master** to compare the original and the master. Delta lets you hear the difference alone.
4. Choose **Output folder**, then **Master & Render**. Open the new WAV and check the **QC report**. QC means quality control.

![Windows app after Preview. The playback menu is below the waveform and Master and Render is at the bottom right.](Studio.png)

FFmpeg and FFprobe are included in the Portable ZIP. The TAR files are optional source downloads.

## 2. VST3 | Finish a mix in Fairlight

1. Open the **Fairlight** page. In the mixer, add **Broadcast Master** as the last effect on the stereo output bus. Use one instance for the mix.
2. Stop at the start of your programme. Choose a preset and click **Analyze**.
3. Play the entire programme once. Do not skip, loop or bypass the effect. Stop at the end.
4. Click **Apply gain**. Return to the start and play the full programme again. Check **After**.
5. If **Refine gain** is available, click it and play through again to check. Export with the effect enabled. Leave any extra loudness normalization off.

![VST3 after applying gain. The middle button now says Refine gain.](VST3.png)

If playback was interrupted, start a fresh analysis. If the plug-in is missing, check the folder location above, restart your editor and rescan plug-ins.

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
