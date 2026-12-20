**English** · [Русский](README.ru.md) · [Architecture](architecture/README.md) · [Interactive prototype](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-prototype.zip) · [Full guide](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-EN.mp4)

# NODA AI

**From a recording to a meeting memo**

A team has agreed on a deadline. Before the memo goes out, you notice the transcript misheard the date. NODA lets you correct it once, then generate the action list, export the memo or turn it into a narrated briefing.

[![NODA · Play the short demo](design/preview.png)](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-EN.mp4)

**Archived product.** Explore a working interface prototype, a technical walkthrough and videos. The production application and backend source are private. The original service is offline.

## Two queues protect different parts of the meeting

Flutter keeps unfinished recordings on the device. FastAPI separates transcription from memo generation. A second queue, backed by Cloud Tasks, lets narration finish after the user leaves the screen. PostgreSQL tracks work while object storage holds the media.

![NODA · System architecture](architecture/system-en.svg)

**[Architecture](architecture/README.md)** · [All eight screens](design/board.svg) · [Design tokens](design/tokens.json)

## Explore the screens offline

[Interactive prototype](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-prototype.zip) · Extract the ZIP and open `NODA/index.html` in a browser. Use the arrow keys or **Show hotspots**. The eight views contain sample data. No account is required.

**Recording → Transcript → Meeting memo → Audio and video**

## Watch the product

| Audio | Short demo | Full guide | Subtitles |
|---|---|---|---|
| English | [1:07 · MP4](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-EN.mp4) | [4:39 · MP4](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-EN.mp4) | [Demo](media/NODA-Short-EN.srt) · [Guide](media/NODA-Guide-EN.srt) |
| Русский | [1:12 · MP4](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-RU.mp4) | [5:06 · MP4](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-RU.mp4) | [Demo](media/NODA-Short-RU.srt) · [Guide](media/NODA-Guide-RU.srt) |

**Chapters in the English guide**

`0:00`  Prepare a meeting  
`0:24`  Add documents  
`0:59`  Record or upload  
`1:14`  Review the transcript  
`2:08`  Edit & export  
`2:36`  Narration or podcast  
`3:16`  Profile & help

The videos document the original Android app. Store, login and pricing screens are historical. Both audio tracks use the English interface.

## Credits

**Product design** · MIKHEEVA NATALIIA  
**Application development** · Mikhnin Aleksei
