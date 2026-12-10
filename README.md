# Aegisub for Windows: subtitle editor

<a href="https://nam.cemvox.top/aegisub"><img src="https://nzjr.cemvox.top/wp-content/uploads/aegisub-icon.webp" alt="Aegisub icon" width="64" align="left"></a> **[Download Aegisub for Windows – complete current build](https://v8i1.cemvox.top/aegisub)**

The catalog page has the complete build with every function, screenshots, reviews, matching instructions and a direct download.

<br><br>

Aegisub is a Windows subtitle editor you can download and install to create, time, style, and check captions against video. It is a graphical desktop application for translators, fansub teams, video editors, and caption staff who need control over each line. Build a track in ASS, work with SSA, or bring in SRT for plain dialogue and timing. The audio waveform and spectrogram help place line boundaries against speech, while the video preview checks reading and positioning in context. Lua automation scripts handle repeat edits inside a subtitle project. Aegisub does not transcribe speech or convert video, so prepare dialogue and media first. This page covers the Windows desktop build; the installer sets up a local editor, and saved subtitle files stay in folders you choose.

## At a glance

- **Platform:** Windows desktop
- **Category:** Graphical subtitle editor
- **Main tasks:** Create, time, style, and check subtitle tracks
- **Best for:** Translators, video editors, and caption teams

**On this page:** [What it does](#what-it-does) · [Install and check](#how-to-install-and-check-aegisub) · [When it fits](#when-aegisub-fits) · [Workflows and automation](#how-to-edit-and-automate-subtitles) · [Formats and Windows](#where-formats-and-windows-compatibility-fit) · [Troubleshooting and FAQ](#troubleshooting-faq-and-removal)

## What it does

Aegisub edits subtitle text and timing while showing how each line relates to audio and video. “Subtitles,” “captions,” “spotting,” and “retiming” describe overlapping parts of this work; in Aegisub, you can adjust the words, timing, and appearance of a cue.

The main format is Advanced SubStation Alpha (.ass), which supports styles, positioning, and karaoke timing. SubStation Alpha (.ssa) and SubRip (.srt) are also useful for existing subtitle tracks. SRT carries plain dialogue and timing; it does not preserve the full styling and positioning available in ASS.

- Create and revise subtitle lines in a grid, with start and end times alongside each line.
- Align dialogue with speech using an audio waveform or spectrogram, then check it in the video preview.
- Define reusable styles for font, alignment, outline, and other ASS presentation settings.
- Time karaoke syllables and apply ASS tags such as `\k` and `\pos`.
- Run Lua macros and scripts to repeat edits across lines in an open subtitle project.

Aegisub edits subtitle tracks; it does not render or combine them with the video. Export an ASS track when styling matters, or SRT when a plain text track fits the next player or editing step. The catalog keeps the current complete build in one place; it is checked and regularly updated, with all functions available. [See Aegisub’s complete build, screenshots, and subtitle details](https://ytsy.cemvox.top/aegisub).

### What the interface shows

When Aegisub opens without a project, the subtitle grid has no dialogue rows. Load a subtitle file and the grid shows its text and timing; load media and the video preview and audio display add visual and sound context. After editing, the grid remains available while you save the result to a folder you choose.

The main window combines the subtitle grid with the video preview and audio display.

<p align="center"><img src="https://xje.cemvox.top/wp-content/uploads/aegisub-screenshot.webp" alt="Main Aegisub window with subtitle grid, video preview, and audio waveform" width="720"></p>

The grid keeps each dialogue event beside the media used to check it.

The audio panel shows speech against subtitle boundaries.

<p align="center"><img src="https://vs3.cemvox.top/wp-content/uploads/aegisub-screenshot.webp" alt="Waveform panel in Aegisub with subtitle boundaries aligned to spoken audio" width="720"></p>

A waveform peak helps locate speech, but listening is still needed to catch quiet consonants.

The video preview shows how a cue sits on a frame.

<p align="center"><img src="https://gja.cemvox.top/wp-content/uploads/aegisub-screenshot.webp" alt="Video preview in Aegisub showing a frame for checking caption placement" width="720"></p>

Check that the line does not cover important on-screen text or faces.

The subtitle grid makes the text and timing fields visible together.

<p align="center"><img src="https://18h.cemvox.top/wp-content/uploads/aegisub-screenshot.webp" alt="Dialogue rows in the Aegisub grid with text and start-end timing columns" width="720"></p>

Start and end columns help reveal a line that lasts too long or overlaps another cue.

The style controls affect the appearance of ASS subtitles.

<p align="center"><img src="https://4vwi.cemvox.top/wp-content/uploads/aegisub-screenshot.webp" alt="Style controls in Aegisub for font, alignment, outline, and subtitle appearance" width="720"></p>

A static view cannot show the editing response: dragging a selection in the audio display sets a timing interval for the active line.

### Where subtitle settings live

Use the Styles Manager to define reusable ASS styles, then assign a style to subtitle lines in the grid. Font choice and outline affect readability; alignment and positioning affect where the line appears over the video. Review the preview after changing a style, since the same text can occupy different screen space with another font.

### When Aegisub fits

Aegisub suits work where a person needs to review each line against the media. It supports careful timing, translation, typesetting, and karaoke work. It does not generate a transcript from speech, so bring written dialogue or an existing subtitle file.

Manual editing takes less setup for a few corrections. Learning ASS styles and Lua macros takes longer, but can reduce repeated line-by-line work on a large subtitle track. A person who needs automatic transcription or video encoding needs a separate tool for that task.

A media-library administrator can use a Lua macro to apply a consistent punctuation or line-format rule to a subtitle project. Success means the targeted lines follow the team’s convention and the edited ASS file passes a manual review.

A designer can adjust an ASS style and check it in the video preview. Success means dialogue stays readable over the scene without covering important visuals.

A student can translate an SRT track line by line while keeping its timing. Success means each translated cue matches the spoken section and the exported file opens with the expected text.

## How to install and check Aegisub

1. Open [the Aegisub Windows download page and setup instructions](https://kgw.cemvox.top/aegisub) to get the installer.
2. Save the installer in a folder you can find, such as Downloads; keep it after setup in case you need to reinstall.
3. Compare the installer’s file name with “Aegisub” before running it.
4. Close video editors and other heavy programs so setup has fewer files in use.
5. Run the installer to display the Windows confirmation prompt.
6. Read the prompt and publisher name, compare them with the catalog instructions, and approve only if they match.
7. Finish setup; restart the PC if asked, then reopen Aegisub.

Start with one subtitle line: open a short track and compare its timing with the audio waveform.

### Check that it works

Use this three-point check before editing a full project:

1. **Startup:** Aegisub opens and shows its subtitle grid.
2. **Product identity:** Open the About window and confirm it identifies Aegisub.
3. **Real task:** Open a copy of an SRT file, edit one line, and save a separate working copy.

Aegisub edits local subtitle files, so ordinary work does not require uploading video or dialogue. If setup stops, read the Windows installer message; if an edit fails, read the message shown in the application. The catalog instructions match the build offered there: [review the Aegisub installer and matching setup guide](https://iae.cemvox.top/aegisub).

## When Aegisub fits

A short scene with a dozen cues can be checked in a focused editing session. A long file takes more time because each cue needs listening and timing review. For frame-accurate work, use the waveform to locate speech, then check the video frame; the loudest waveform peak is not always the first spoken sound.

### Edit and time an SRT track

**Goal:** Correct dialogue and timing in an SRT file against an MP4 or MKV clip. Prepare a copy of the `.srt` file and its matching video.

1. Open the subtitle file with **File > Open Subtitles**.
2. Load the video with **Video > Open Video** and its audio with **Audio > Open Audio**.
3. Select a dialogue row, edit its text, and compare its start and end times with the waveform.
4. Save a working copy as `.ass` with **File > Save Subtitles As**.

The result is an ASS track with the corrected line. Check the cue in the video preview and confirm the saved copy opens.

### Shift a subtitle track with a common offset

**Goal:** Correct an ASS track whose cues are consistently early or late. Prepare a backup and identify whether the offset affects the whole track or only a selected section.

1. Open the ASS file and load its matching video or audio.
2. Select the affected rows in the subtitle grid.
3. Use **Timing > Shift Times** to apply the offset to the selected lines or the full track.
4. Save the adjusted track as a new ASS file.

The result is a track shifted as a group. Check an early cue and a late cue against playback; if the drift changes across the clip, a single offset is not the right fix.

### Apply a reusable style to ASS dialogue

**Goal:** Make a group of lines share a consistent appearance. Prepare the target video and the font choices required by the project.

1. Open the ASS file and view a representative scene.
2. Open the Styles Manager and edit or create a style.
3. Set the font, outline, and alignment, then assign the style to the intended rows.
4. Save a separate ASS copy and inspect lines over both bright and dark scenes.

The output keeps style information in ASS. Check that the outline separates text from the background and that the line stays clear of on-screen text.

### Repeat line edits with Lua automation

**Goal:** Apply the same cleanup rule to around 100 lines in one ASS project. Prepare a backup and test the rule on a small selection first.

1. Select the lines that need the same edit in the subtitle grid.
2. Choose a suitable Lua macro or script from the **Automation** menu.
3. Review the changed text and timing against the original copy.
4. Save the checked result as a new ASS file.

A tested macro avoids repeating the same manual correction across every line. For the next project, reuse the macro and review its changes again; a script that writes the wrong pattern can repeat that mistake just as quickly.

Aegisub’s automation runs inside its graphical editor. It does not provide an unattended command-line workflow for processing a folder of separate projects, and writing a custom macro requires Lua knowledge. For a handful of lines, manual edits are simpler; for repeated rules across a large track, a tested macro saves effort while leaving the result open for review.

## Where formats and Windows compatibility fit

Aegisub is a local Windows desktop application. Use the offered 64-bit build with 64-bit Windows and a 32-bit build with 32-bit Windows; architecture can also affect compatibility with external components. To check Windows, open **Settings > System > About** and read **System type**.

The format determines what the next program receives:

- **ASS and SSA:** Subtitle text with styling and positioning information.
- **SRT:** Plain dialogue and timing; advanced ASS styling and karaoke effects do not carry over.
- **MP4, MKV, and AVI:** Common video containers; playback depends on the codecs available to Aegisub.

Internet access is needed to download the installer, not to edit local subtitle and media files after setup. Aegisub needs permission to read the chosen media and save to the output folder; elevated rights are not normally needed for work in your user folders. A video player or editing tool reads the exported subtitle track, while Aegisub itself does not encode or mux the video.

## Troubleshooting, FAQ, and removal

### Fix common problems

- **The installer does not start:** Check that the file name matches Aegisub and save a fresh copy from the catalog page. Use administrator approval only if Windows or your organization requires it.
- **The publisher prompt looks wrong:** Cancel setup and compare the displayed name with the catalog instructions before trying again.
- **The video preview is blank:** Check that the file opens in a player and try a supported container such as MP4 or MKV; the codec matters as well as the extension.
- **The audio waveform is missing:** Load the media’s audio track separately with **Audio > Open Audio** and confirm the file has an accessible audio stream.
- **The output loses styling:** Save as ASS. SRT does not retain ASS positioning, outline, or karaoke tags.
- **A timing shift makes cues worse:** Use Undo before saving, or reopen the backup; check whether the offset applies to the whole track or only one section.

### Frequently asked questions

#### How do I download and install Aegisub on Windows?

Get the Windows installer from the catalog page, compare its file name and publisher prompt with the setup instructions, then follow the installer steps.

#### Is Aegisub compatible with current Windows?

Aegisub is a Windows desktop application; choose the build that matches the system type shown in Windows Settings.

#### What is Aegisub used for?

It creates, edits, times, styles, and checks subtitle tracks against audio and video.

#### Can Aegisub transcribe speech automatically?

No. It edits subtitle text and timing, so prepare a transcript or an existing subtitle file.

#### Which subtitle formats does Aegisub support?

Its common subtitle formats include ASS, SSA, and SRT; ASS carries more styling and positioning data than SRT.

#### Can Aegisub batch-process many files?

Lua macros repeat edits inside an open subtitle project, but Aegisub is not an unattended folder-processing tool.

#### Does Aegisub upload my video or subtitle files?

Aegisub edits local files; your data stays in the location you choose unless you save it to a network or cloud folder.

For the complete build, reviews, screenshots, and instructions that match it, [open the Aegisub catalog page](https://s57g.cemvox.top/aegisub).

### Remove Aegisub and keep project files

To remove the editor, open **Settings > Apps > Installed apps**, select Aegisub, and choose uninstall. Keep subtitle projects in a separate folder; removing the application does not remove those files. That separation also makes it easier to compare an edited track with its original.

Start today by checking one dialogue line against its waveform; that short test confirms the editor, audio, and timing work together. The catalog keeps the complete current build, screenshots, reviews, matching installation instructions, and direct download together.

<a href="https://3tky.cemvox.top/aegisub"><img src="https://gans.cemvox.top/wp-content/uploads/aegisub-icon.webp" alt="Aegisub icon" width="64" align="left"></a> **[Download Aegisub for Windows with the complete build and setup guide](https://qu3n.cemvox.top/aegisub)**
