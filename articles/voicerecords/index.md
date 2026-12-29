# Record your Mac and microphone, then listen before you cut

> Halfway through a tutorial, you stop to find a file and repeat the last sentence. VoiceRecords lets you hear how the words on either side will sound together before you remove the false start.

- Author: [Emad Alhamou](https://hamou.de/), Founder & Product Builder
- Published: 2026-12-29 (updated 2026-12-29)
- Language: English
- Web page: https://hamou.de/articles/voicerecords/
- Other languages: [Deutsch](https://hamou.de/de/articles/voicerecords/index.md), [العربية](https://hamou.de/ar/articles/voicerecords/index.md)
- Tool: [VoiceRecords](https://github.com/Alhamou/VoiceRecords) · macOS 15 or later · Apple silicon or Intel · Microphone and system audio permissions · MIT license
- Source code: https://github.com/Alhamou/VoiceRecords (MIT license)

## Two tracks in one file

Imagine recording a tutorial about sound editing. You play an example in your browser and talk over it to point out a detail. When you listen back, the example drowns out the word you wanted to emphasize.

VoiceRecords saves what the Mac plays and what the microphone picks up as two tracks in one M4A file. Lower the system audio in the player to hear your explanation more clearly. Mute the microphone and you can check how the example sounded on its own.

![The VoiceRecords library with a sample podcast waveform and two volume sliders](https://hamou.de/oss/voicerecords/library.png?v=07e2a160 "In this example, the system track is at 62% and the microphone at 90%.")

## Where should the cut start?

Open the recording and choose **Edit** or press `⌘E`. Drag across the waveform to mark the repeated sentence. Place the pointer over the first word you want to remove and scroll with the mouse or pinch on a trackpad. The time under the pointer stays in place as you zoom, so you can move the handle to the edge of the word.

**Zoom to Selection** brings both ends into view. While zoomed in, you can adjust the start and end in steps of one hundredth of a second.

![A red selection on the waveform at 4× zoom, with Preview After Cut below it](https://hamou.de/oss/voicerecords/editor.png?v=242a47a6 "Preview After Cut skips the 6.48 seconds marked in red.")

- **Play Selection** plays the passage you marked. Listen for anything you want to keep.
- **Preview After Cut** starts up to three seconds before the cut, skips the selection and continues playing. If you lose the end of a word or a natural pause, move the handle and listen again.

The preview leaves the file untouched. When you confirm **Remove**, VoiceRecords cuts the same interval from every track, including muted tracks. It checks the new file before moving the original audio file to the Trash.

## What happens when the window closes?

Recording begins when you choose **Start Recording**. A red menu bar icon tells you the recorder is still running when the library window is closed. The icon turns amber when paused and blue after you stop and save.

![VoiceRecords showing the timer, Pause and Stop buttons and two input meters](https://hamou.de/oss/voicerecords/recording.png?v=c61f6993 "The blue meter shows system audio. The orange meter shows the microphone.")

VoiceRecords stores recordings locally in `~/Music/VoiceRecords` by default. Settings let you change the folder, retention period and storage limit. Star a recording to protect it from automatic cleanup.

## Download VoiceRecords

Open the DMG from [GitHub Releases](https://github.com/Alhamou/VoiceRecords/releases/latest) and drag VoiceRecords into Applications. Follow the setup prompts to allow the background recorder, microphone and system audio capture. Ask everyone involved before recording a conversation.

Emad Alhamou wrote VoiceRecords in Swift and published the [source code on GitHub](https://github.com/Alhamou/VoiceRecords) under the MIT license.


## Questions

### Can I export just my voice?

Yes. Choose the microphone track from the export menu to send someone the narration alone. You can also export the system track or mix both tracks into one file.

### Does VoiceRecords upload my audio?

Recording, previewing and cutting all happen on the Mac. VoiceRecords requires no cloud account or external audio processing service.

### Can I cut the microphone while keeping the system audio in that interval?

A cut removes the same interval from both tracks to keep them in sync. To edit one independently, export the tracks separately and open them in a multitrack audio editor.
