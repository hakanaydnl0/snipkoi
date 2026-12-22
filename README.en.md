<div align="center">

[Türkçe](README.md) · **English**

# SnipKoi

**Need thirty seconds from a two-hour video? Type a word, select the sentence, get your clip.**

Free for Windows. No account needed, and your videos stay on your computer.

### [⬇ Download SnipKoi](https://github.com/hakanaydnl0/snipkoi/releases/latest/download/SnipKoi_Kurulum.exe)

Windows · about 236 MB · [All releases](https://github.com/hakanaydnl0/snipkoi/releases)

<img src="gorseller/snipkoi-en.gif" width="800" alt="Searching for a word in the transcript, selecting sentences and turning the clip vertical in SnipKoi">

</div>

## How it works

1. **Add your video.** Paste a link or pick a file from your computer.
2. **Find the moment.** Search for a word you remember, then select the sentences you want with your mouse. The start and end of the clip are set for you.
3. **Cut.** Choose a format and save your clip.

In a hurry? Press **⚡ Quick clip**. SnipKoi finds the best moments and prepares them with vertical framing and subtitles. You just watch and cut.

A built-in guide walks you through your first clip the first time you open the app.

## What it does

| Feature | What you get |
|---|---|
| **Searches speech** | Skip the rewatching. Type a word and jump to that moment. |
| **Goes vertical** | Makes 9:16 clips for Reels, Shorts and TikTok. It finds the speaker's face and frames it, and you can move the frame yourself. |
| **Burns in subtitles** | Includes Shorts styles that highlight each word. You can fix a wrong word before you cut. |
| **Removes silence** | Cuts the pauses out of your clip. |
| **Fits each platform** | For Shorts, Reels and TikTok, it shows the length limit and the areas the buttons cover, and lets you pick a cover frame. |
| **Queues clips** | Pick several clips and cut them one after another. You can open and adjust each one first. |
| **Works from your phone** | Scan a QR code and pick clips on your phone. Your computer does the cutting. |
| **Saves in different formats** | MP4 and MP3, in landscape, vertical or square. |
| **Suggests moments** | Points out the highlights. Connect your own AI for better suggestions, and see roughly how many tokens it will use. |

Word search, subtitles and Quick clip need a video that has captions. If there are none, you can set the start and end by hand on the timeline. If Whisper is installed on your computer, SnipKoi can also create the captions.

<img src="gorseller/select-sentences-en.jpg" width="800" alt="Sentences selected in the transcript, with the clip range">

<img src="gorseller/quick-clip-en.jpg" width="560" alt="Quick clip window with the moments it found, their scores and Prepare buttons">

<img src="gorseller/vertical-en.jpg" width="560" alt="Export screen with YouTube Shorts selected: length limit, vertical frame, face frame and the areas the platform covers">

<img src="gorseller/edit-subtitles-en.jpg" width="560" alt="Subtitle preview with editable subtitle lines below it">

## Installation

1. Download [SnipKoi_Kurulum.exe](https://github.com/hakanaydnl0/snipkoi/releases/latest/download/SnipKoi_Kurulum.exe) and run it.
2. If you see "Windows protected your PC", choose **More info → Run anyway**.

The warning appears because the installer is not digitally signed. Only download it from this page. To verify your download, compare it with the SHA-256 value in the [release notes](https://github.com/hakanaydnl0/snipkoi/releases/latest).

If you already have SnipKoi, install the new version over it. Your clips and settings are kept. Versions after 1.3.0 can also be installed from inside the app.

## Privacy

Your videos and clips stay on your computer. To see how many people use it, the app sends three things: a random installation ID, the app version and the number of clips cut. You can turn this off with the checkbox at the very bottom of the app. The app also checks GitHub for a new version of SnipKoi. Once a day it checks for a newer version of yt-dlp, its video download tool, and updates it automatically.

If you connect your own AI service, it only receives the spoken text and the video's title. The one exception is Antigravity (agy), which also watches videos you upload.

Connecting from your phone is off until you turn it on. On the same Wi-Fi, your phone connects directly to your computer. That connection is not encrypted, so only use it on a network you trust. Over the internet, traffic goes through Cloudflare's encrypted tunnel.

## Responsible use

Only use videos that you own or have permission to use. The terms of each video platform also apply.

## Licenses

The installer includes ffmpeg, yt-dlp and Node.js. License texts and source code links are in the `lisanslar` folder of the installation directory.

## Something missing?

If you found a bug or have an idea for a feature, [post it here](https://github.com/hakanaydnl0/snipkoi/issues/new) or write to snipkoiapp@gmail.com.
