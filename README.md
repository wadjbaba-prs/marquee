<img src="images/icon.png" width="96" alt="">

# Marquee

Turns your folders of films and TV shows into a library you can browse and play, for Windows.

**[Download the setup](https://github.com/wadjbaba-prs/marquee/releases/latest/download/Marquee-Setup.exe)** · [Portable version](https://github.com/wadjbaba-prs/marquee/releases/latest/download/Marquee-Portable.zip) · [All versions](https://github.com/wadjbaba-prs/marquee/releases)

![The Home page: a large picture of the show you are watching, and below it the list of what to continue](images/home.png)

Point Marquee at the folders where you keep your videos. It reads the file names, finds posters, summaries and episode names, and remembers where you stopped. It never renames or changes your files.

## Install

1. Install the 64-bit version of [VLC](https://www.videolan.org/vlc/) if you don't have it. Marquee uses VLC's engine, so it plays what VLC plays.
2. Download [Marquee-Setup.exe](https://github.com/wadjbaba-prs/marquee/releases/latest/download/Marquee-Setup.exe) and run it. The file is not signed, so Windows may show **Windows protected your PC**. Choose **More info**, then **Run anyway**. To check your download first, compare its SHA-256 with the one on the [release page](https://github.com/wadjbaba-prs/marquee/releases/latest).
3. Choose **Install**. It installs for your account only and needs no administrator password.
4. Open Marquee from Start and choose the folder with your videos.

To update, run a newer setup. Your library, history and settings stay. To remove it, go to Windows Settings, Apps, Installed apps, Marquee.

To use it without installing, get [Marquee-Portable.zip](https://github.com/wadjbaba-prs/marquee/releases/latest/download/Marquee-Portable.zip) and extract it. It keeps everything in its own folder.

**Tested so far** on 64-bit Windows 11 with a preview of VLC 4. It is written to work with the current VLC 3 as well, and should also run on Windows 10 with .NET Framework 4.8, but neither has been tried yet. If something doesn't work there, please [say so](https://github.com/wadjbaba-prs/marquee/issues).

![The Movies page with a grid of posters](images/movies.png)

## What it does

- **Keeps your library up to date.** New files appear on their own, and an unplugged drive keeps its titles until it comes back.
- **Skips intros, recaps and credits.** A button appears when there is something to skip, or it happens by itself if you prefer.
- **Shows a picture of each moment** when you rest the mouse on the progress bar. This needs VLC 4, which is still in development.
- **Plays while you do something else**, in a small window that stays on top.
- **Finds subtitles** on OpenSubtitles.com, and searches the dialogue for words you remember.
- **Names the song that's playing.**
- **Bookmarks, a sleep timer, chapters and a queue.**
- **Tells you which episodes are missing** and when the next one airs.
- **Frees up space** by listing what you have watched, largest first.
- **Looks the way you like.** Choose the order of the lists on the Home page, the colours, the size of the posters and your own keys.

Finding subtitles and naming songs need a key of your own from OpenSubtitles and AudD. Settings, Online services has a place for them. Sharper posters for films need a free key from TMDB.

![A show's page with its seasons and episodes](images/show.png)

## Keys worth knowing

| Key | Action |
| --- | --- |
| Space | Play, pause |
| Left, Right | Back 10 seconds, forward 30 seconds |
| F | Full screen |
| I | Skip the intro, recap or credits |
| R | What did they say? Goes back 10 seconds with subtitles on |
| D | Search the dialogue |
| B | Bookmark this moment |
| W | What song is this? |
| T | Picture in picture |
| U | Minimal player: only the picture and your keys |
| Z | Sleep timer |

All of them, and more, are in Settings, Playback shortcuts, where you can change them.

## What leaves your computer

There is no account and no tracking. To look things up, Marquee sends the title and year from the file name to TVmaze, Wikipedia, Wikidata or TMDB. You can turn that off in Settings.

About the video you are playing:

- TheIntroDB gets the title's number in a film database, the season and episode, and the running time, to know where the intro is. You can turn this off as well.
- ChapterDB, only if you add a key, also gets the title, the file size and a fingerprint of the file.
- OpenSubtitles, only when you search, gets the title or its number, the season and episode, the language and a fingerprint of the file.
- AudD, only when you ask for a song, gets 12 seconds of the sound, without the title or file name. The cover then comes from Apple or Spotify.

Your videos and your history stay on your computer, unless you share a video yourself.

## Something wrong?

[Open an issue](https://github.com/wadjbaba-prs/marquee/issues) and say what you did and what happened. The log helps: `%APPDATA%\Marquee\marquee.log`. It can contain names of your files, so have a look before you share it.

## Credits

Show data from [TVmaze](https://www.tvmaze.com) and film text from [Wikipedia](https://en.wikipedia.org), both under CC BY-SA. Subtitles from [OpenSubtitles.com](https://www.opensubtitles.com), intro and credits times from [TheIntroDB](https://theintrodb.org), chapter data from [ChapterDB](https://chapterdb.net), song names from [AudD](https://audd.io). Playback by [VLC](https://www.videolan.org), which is not part of this download. This product uses the TMDB API but is not endorsed or certified by TMDB.

The films, shows and posters in the pictures are made up.

This repository holds the download. The source code is not published.
