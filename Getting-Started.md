
# Getting Started

This walks you through installing HERMES and making your first Short, start to finish.

## 1. Get it

Head to the [Releases page](https://github.com/Saltydayn/hermes/releases) and grab one of two
options:

- **Portable zip** - unzip it anywhere (Desktop, a USB stick, wherever) and run `HERMES.exe`.
  Nothing is installed; your settings and clips live inside that folder. Delete the folder and
  it's completely gone.
- **Installer** - runs a normal setup, adds a Start Menu entry, no admin rights needed.

Either way, everything you need is already inside the download - including ffmpeg, which does
the actual video encoding under the hood. You never have to go find or install that separately.

Windows will probably show a "Windows protected your PC" warning the first time you run it,
since the app isn't code-signed yet. Click **More info -> Run anyway**. That's normal for small
apps like this one, not a sign anything's wrong.

## 2. Import a clip

Open the Import tab. You can either browse for a file already on your computer, drag a file
straight in, or paste a Twitch/YouTube/etc. URL and let HERMES download it for you.

![The Import tab with a URL field, file browser button, and recent clips list](images/02_import.png)

## 3. Edit it

Send the clip to the Editor. From here:

- Pick a **layout** - split your gameplay and cam feed, or use a single focused panel.
- Add a **highlight box** if you want a picture-in-picture moment (a boss fight, a reaction, etc.).
- **Cut** out any dead air with the timeline - press once to start a cut, again to mark the end.
- Adjust **audio** if a section is too loud or quiet.
- Add your **branding** - a logo, your name, a watermark - if you want one.

There's a `?` help button next to every section in the app if you get stuck, and a one-time
walkthrough that shows up the first time you open each tab.

![The Editor's Layout tab showing a game/cam split with a draggable seam](images/03_editor_layout.png)

## 4. Render and export

Hit Render in the Editor. Once it's done, head to Export - your finished file is ready to save,
and there's a one-click button to open YouTube's upload page with the file ready to drag in.

![The Export tab with the finished file ready to save and a one-click YouTube upload button](images/09_export.png)

That's it. Import, edit, render, export - repeat for your next clip.

## Something not working?

Check the [Editor In Detail](Editor-Guide) page for the deeper explanation of any feature, or use
the in-app feedback/bug-report buttons (About tab) to let us know directly.
