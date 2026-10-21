# Subtitle Studio

Subtitle Studio turns what you say in a clip into karaoke-style subtitles that get burned
right into the video. Everything runs on your own PC - nothing gets uploaded.

## Before you start

1. **Get a speech model.** Open the Downloads tab and pick one. Large Turbo is the
   recommended one - good accuracy without being slow. Small is the quick option for clean
   audio, Large is the most accurate and the slowest. Your first model download also turns
   the Subtitle Studio tab on.
2. **Optional: GPU mode.** Got an NVIDIA card? Grab the GPU add-on in the Downloads tab too.
   It makes transcribing a lot faster. Without it, everything still works on the processor.

![The Downloads tab with the speech models, sizes, and the recommended Large Turbo](images/15_downloads.png)

## 1. Transcribe

Load a clip and make your cuts in the Clip Editor first. Subtitle Studio listens to the
finished cut, so the words line up with what's actually left in the video.

- **Model** and **Language** - Auto-detect is fine for most clips.
- **More options** - spelling hints for game terms (names, items, callouts) or a second
  language you mix in, plus quality and GPU settings.
- Hit **Transcribe clip**.
- **Auto-transcribe & keep in sync** transcribes new clips by itself and refreshes when you
  change the cuts. If you already fixed words by hand, it asks before replacing them.

![Subtitle Studio with a transcript, the timeline, and the 9:16 preview](images/13_subtitle_studio.png)

## 2. Fix the words

The transcript works like a text file:

- Click a word and type to fix it. The video jumps to that word.
- **Space** inside a word splits it in two, **Backspace** at the start of a word joins it to
  the one before, **Enter** starts a new row.
- Select across rows to delete or retype several words at once.
- **Ctrl+Z** / **Ctrl+Y** undo and redo.
- **Yellow** words are ones the model wasn't sure about. **Review flagged** walks you
  through them. **Green** words are ones you added yourself.
- **Shake** and **Pop** add emphasis to the selected word.
- **+ Non-speech** adds a label like `[laughs]`.

The timeline under the transcript shows each word over the audio waveform. Drag a word to
move it, drag its edges to change when it starts or ends, and right-click to add a word or
a non-speech label at that spot. Drag the grey bar at the bottom to scrub through the whole
clip - the view stays centred on the playhead, just like during playback.

## 3. Style it

In the **Style** tab:

- Start from a **preset**, then change the font, size, and color.
- **Outline**, **Active-word highlight**, and **Reveal & animation** fold out below.
  Reveal decides how words appear: one word at a time, building up a line, or the full line
  with the current word highlighted.
- Drag the subtitles in the preview to move them.
- Save looks you like as **slots**.

Each clip remembers its own style, and new clips start with the last one you used. Open an
older clip with a different style and HERMES asks which one to keep.

![The Style tab with presets, font, size, outline, and highlight options](images/14_subtitle_style.png)

## 4. Render

Hit **Apply & Render** (bottom left, always there). It turns subtitles on for this clip and
renders it in the Clip Editor. Later style changes reach that clip on their own. Want a plain
subtitle file too? Tick **Also save a .srt file**.

## Advanced

You usually don't need anything here:

- **Filter noise & silence** for loud gameplay or music.
- **Reduce made-up words in quiet parts.**
- **Flag shaky words below** - how unsure a word has to be before it turns yellow.
- **Karaoke timing offset** - if every subtitle shows up a little early or late, nudge them
  all at once.

## Something off?

- **Words show up a little early or late everywhere?** Use the karaoke timing offset in
  Advanced.
- **Changed your cuts after transcribing?** The transcript gets marked as out of date, and
  Render asks before burning in subtitles that no longer line up. Transcribe again, or render
  without subtitles.
- **Found a bug?** Use "Report a bug" in the About tab. The "Open log folder" button there
  shows you the log file, which helps a lot if you send it along on
  [Discord](https://discord.gg/XhraUHSjSf).
