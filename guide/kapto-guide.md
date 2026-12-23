---
title: Kapto user guide
description: Everything you need to download with Kapto, from installing it and adding the browser extension to videos, clips, playlists, live streams, radio, cameras, picture galleries, cloud links, torrents, subscriptions, settings and updates. Written for people who have never used a download manager.
---

# Kapto user guide

Kapto is a download manager for Windows and Linux. It keeps every kind of download in one list: ordinary
files, videos from web pages, live streams, internet radio, picture galleries and torrents. It downloads big
files over several connections at once, and a download that stops (because the PC restarted, the internet
dropped or the disk filled up) carries on from where it stopped instead of starting again.

Kapto has two parts that work together:

- **The Kapto app** on your PC. It does the downloading and keeps the list.
- **The Kapto browser extension** for Chrome, Edge, Firefox, Brave, Opera and Vivaldi. It is optional. It
  puts a **Download** button on videos and hands links from your browser to the app.

This guide takes you from installing Kapto to your first download, then explains every part of the app. If you
are new, read **Part 1** and the first sections of **Part 2**. The rest is there when you need it.

In the pictures, **blue numbered boxes** show what to click. The numbers match the steps under each picture.
Everything shown is demo content: the downloads, files, websites, channels and feeds are made up.

## Contents

**Part 1. Get started**
1. [What you need](#1-what-you-need)
2. [Install Kapto on Windows](#2-install-kapto-on-windows)
3. [Install Kapto on Linux](#3-install-kapto-on-linux)
4. [The first start](#4-the-first-start)
5. [A tour of the window](#5-a-tour-of-the-window)
6. [Add the browser extension](#6-add-the-browser-extension)

**Part 2. Download**
7. [Download a file from a link](#7-download-a-file-from-a-link)
8. [Download a video](#8-download-a-video)
9. [Download only part of a video](#9-download-only-part-of-a-video)
10. [Download a playlist or a whole series](#10-download-a-playlist-or-a-whole-series)
11. [Record a live stream](#11-record-a-live-stream)
12. [Start a download later](#12-start-a-download-later)
13. [Other ways to add a download](#13-other-ways-to-add-a-download)

**Part 3. Your downloads**
14. [The list and its groups](#14-the-list-and-its-groups)
15. [Pause, resume, retry and stop](#15-pause-resume-retry-and-stop)
16. [A download's details](#16-a-downloads-details)
17. [Find a download](#17-find-a-download)
18. [Finished files: open, drag, move and remove](#18-finished-files-open-drag-move-and-remove)
19. [When a download needs you](#19-when-a-download-needs-you)

**Part 4. Torrents**
20. [Add a torrent](#20-add-a-torrent)
21. [Choose the files in a torrent](#21-choose-the-files-in-a-torrent)
22. [Torrent actions in the list](#22-torrent-actions-in-the-list)
23. [Trackers and peers](#23-trackers-and-peers)
24. [Make your own torrent](#24-make-your-own-torrent)
25. [Feeds: new torrents by themselves](#25-feeds-new-torrents-by-themselves)

**Part 5. Follow channels**
26. [Subscriptions](#26-subscriptions)

**Part 6. Settings**
27. [How Settings works](#27-how-settings-works)
28. [Downloads settings](#28-downloads-settings)
29. [Video and audio settings](#29-video-and-audio-settings)
30. [Torrents settings](#30-torrents-settings)
31. [Privacy settings](#31-privacy-settings)
32. [Browser settings](#32-browser-settings)
33. [System settings](#33-system-settings)

**Part 7. The browser extension**
34. [The Download button on videos](#34-the-download-button-on-videos)
35. [The extension's toolbar button](#35-the-extensions-toolbar-button)
36. [The extension's options](#36-the-extensions-options)

**Part 8. Help**
37. [Updates](#37-updates)
38. [What needs the internet](#38-what-needs-the-internet)
39. [Keyboard shortcuts](#39-keyboard-shortcuts)
40. [Your data and backups](#40-your-data-and-backups)
41. [If something goes wrong](#41-if-something-goes-wrong)
42. [Uninstalling](#42-uninstalling)
43. [Words you will see](#43-words-you-will-see)
44. [Get help](#44-get-help)

**Part 9. More things Kapto downloads**
45. [Record internet radio](#45-record-internet-radio)
46. [Record a camera or a live feed](#46-record-a-camera-or-a-live-feed)
47. [Record what a page's player plays](#47-record-what-a-pages-player-plays)
48. [Picture galleries](#48-picture-galleries)
49. [Links to cloud storage](#49-links-to-cloud-storage)
50. [Several links at once](#50-several-links-at-once)
51. [Send downloads from your phone](#51-send-downloads-from-your-phone)
52. [Commands in a terminal](#52-commands-in-a-terminal)

**Part 10. Run things your way**
53. [Find any action](#53-find-any-action)
54. [Queues](#54-queues)
55. [Speed limits that change by themselves](#55-speed-limits-that-change-by-themselves)
56. [When downloads finish](#56-when-downloads-finish)
57. [Archives that unpack themselves](#57-archives-that-unpack-themselves)
58. [More torrent tools](#58-more-torrent-tools)
59. [Keeping downloads safe](#59-keeping-downloads-safe)
60. [Kapto in your language](#60-kapto-in-your-language)

**Part 11. More settings**
61. [Speed settings](#61-speed-settings)
62. [Recording settings](#62-recording-settings)
63. [Network settings](#63-network-settings)

---

# Part 1. Get started

## 1. What you need

- **A PC with Windows 10 or 11, 64-bit**, or a 64-bit PC with Linux: Ubuntu 22.04, Linux Mint 21, Debian 12,
  Fedora, or anything newer. There is no Mac version at the moment.
- **Room on your disk** for what you download. Kapto checks before a download starts and tells you if it won't
  fit.
- **An internet connection**, to download. Section 38 lists everything else Kapto uses the internet for.
- **Optional:** Chrome, Edge, Firefox, Brave, Opera or Vivaldi, for the browser extension.

Kapto is free. There is no account to make and nothing to sign in to.

## 2. Install Kapto on Windows

1. Download **KaptoSetup.exe** from [zylio.net/software/kapto](https://zylio.net/software/kapto).
2. Open it. Windows asks whether to let it make changes; click **Yes**. Kapto installs into Program Files,
   which needs that permission.
3. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. Windows shows
   this because Kapto's installer is not code-signed yet, so Windows does not recognise the publisher.
4. Choose whether you want a desktop shortcut, then follow the installer to the end. Leave **Launch Kapto**
   ticked and click **Finish**.

Kapto is now in the Start menu. From its first start, a new installation also starts with Windows, hidden in
the tray (the small icons next to the clock), so downloads from the browser always have somewhere to go. You can
turn that off in **Settings → System** (section 33).

If you used Kapto under its old name, **Downloader Pro**, the installer updates it in place. Your download list,
settings and the extension's pairing all come with you.

## 3. Install Kapto on Linux

1. Download **Kapto-x86_64.AppImage** from [zylio.net/software/kapto](https://zylio.net/software/kapto).
2. Make it runnable. In most file managers: right-click the file, open **Properties → Permissions** and tick
   **Allow executing file as program**. In a terminal: `chmod +x Kapto-x86_64.AppImage`.
3. Double-click it to start Kapto.

It starts on Ubuntu 22.04, Linux Mint 21, Debian 12 and everything newer, and on current versions of other
distributions.

An AppImage is the whole app in one file; nothing else is installed. Keep it somewhere it can stay, such as a
folder called Applications in your home folder: Kapto updates itself by replacing that file (section 37). To have
it open when you sign in, turn on **Start when I sign in** in **Settings → System**.

For Debian, Ubuntu and Linux Mint there is also a `.deb` package. It puts Kapto in your applications menu. Kapto
can't update a package by itself: it tells you when a new version is out, and you install the new package over the
old one.

## 4. The first start

The first time Kapto opens, a small window welcomes you.

![The welcome window: the browsers on this computer, each with one button, and the folder downloads go to](images/welcome.png)

1. **Your browsers.** Every browser Kapto finds on your PC, with a button to put the extension in it: **Add to Google
   Chrome**, for example. Nothing opens until you press one. A tick and **Connected** say that a browser is ready
   (section 6).
2. **Downloads go to** shows the folder and the free space there. **Change…** picks another folder.
3. **Start using Kapto** closes the window. It closes by itself when a browser connects, and it doesn't come back.

Behind it is Kapto's own window, with an empty list.

![Kapto with an empty list: the link bar at the top, and the place to drop a link](images/first-run.png)

1. The **link bar**. Paste a link here and press **Enter** to start your first download (section 7). It takes a
   file link, a video page, a magnet link, a radio station or a camera address.
2. The empty list tells you the other way in: drop a link anywhere on the window. Under it, **Install the browser
   extension** opens **Settings → Browser**, where your browsers are listed.
3. This chip says **Waiting for the extension** until your browser gets in touch, and **Extension not connected**
   if the link to it is switched off in Settings. Click it to open **Settings → Browser**. Without the extension
   Kapto works perfectly well; you just paste links yourself.

Kapto saves into your **Downloads** folder and sorts finished files into folders by type: Video, Music, Pictures,
Documents, Programs and Compressed, and Fonts and 3D Models if you download any. A type Kapto doesn't know stays in
the Downloads folder itself. You can change that in **Settings → Downloads** (section 28).

Kapto speaks the language your PC is set to, if it is one of the thirteen it knows (section 60).

## 5. A tour of the window

![The Kapto window: the side menu, the link bar, the list grouped by what each download needs, and the status strip](images/window-tour.png)

1. **The side menu.** **All downloads**, then the list by state: **Downloading**, **Needs you**, **Queued**,
   **Paused** and **Finished**. Below them, **Live and radio** (live recordings, radio and cameras, with a dot
   while one is recording) and **Torrents**, then **Categories** (Video, Music, Pictures, Documents, Programs,
   Compressed, Other), each in its own colour. **Fonts** and **3D models** stand there too while the list has
   some. The number beside each says how many are in it. Lower down are the speed of
   the last two minutes, the free space on the disk your downloads go to, **Support Kapto** and **Settings**.
   When an update is ready, its button stands here too (section 37).
2. **The link bar.** Paste a link, a magnet link, a video page, a radio station or a camera address here. The
   **Ctrl K** keys at its end are a reminder: **Ctrl+K** finds any action (section 53).
3. **Download** adds what is in the link bar. Beside it, the moon (a sun in dark) switches between light and
   dark, and **⋯** opens the menu shown below.
4. **The title and the summary.** Two small chips say how many downloads are running and about how long until
   everything is done. Further along, a green chip says **Extension connected**; click it for **Settings →
   Browser**.
5. **Filter by name or link.** Type part of a name or address to show only the downloads that match. Press
   **/** or **Ctrl+F** to jump here. It appears once there is something in the list.
6. **Pause all** pauses everything that is running or waiting. When nothing is running it becomes **Resume all**.
7. **Each download carries its next step in words**, on its own button: here **Show folder** and **Retry** for
   a download that stopped because the disk is full. Downloads that need you sit together in the red card at
   the top (section 19). **⋯** at the end of a row opens all the actions for that download.
8. **The status strip** shows Kapto's version. It also names what holds your downloads back: a speed limit
   (**Limited to 2 MB/s**, and why), the network your torrents are tied to (section 63), what happens when the
   downloads finish (section 56), and whether the phone page is on (section 51).

The icon at the start of each row says what the download is: a film for a video, a note for music, a zip for an
archive, a sheet with lines for a document, and so on, with the format under it (**MP4**, **JPG**, **PDF**,
**ZIP**…) and in the format's own colour. A video from a site shows its icon at once, and the letters as soon as
Kapto knows the format. A live recording says **LIVE**, a radio station **FM**, a camera **REC**, a picture gallery
**IMG** and a torrent of many files **TOR**. Under the bar, a download's line ends with how far it has got
(**32%**). A small badge after the name says **LIVE**, **ON AIR** or **REC** while something is recording, and
shows your tags (section 58).

On a small screen, the side menu folds into a column of icons. Point at an icon to see its name. The speed and the
number of downloads then move to the status strip, and a red chip beside the title says how many need you.

The **⋯** key at the top right holds everything that is not about one download:

![The ⋯ menu: find an action; add a link, several links, a playlist, a TV channel list, a whole site or a torrent; subscriptions, feeds, queues, creating a torrent and the list; the speed limit and what to do when downloads finish; settings, the extension, updates, About and Quit](images/more-menu.png)

1. Click **⋯**.
2. The menu, from the top:
   - **Find an action…** (section 53).
   - Under **Add**: **A link…**, **Several links…** and **Every file on a site…** (section 50), **A playlist or
     channel…** (section 10), **A TV channel list…** (section 46) and **A torrent…** (section 20).
   - Under **Tools**: **Subscriptions…** (section 26), **Feeds…** (section 25), **Queues…** (section 54),
     **Create a torrent…** (section 24), and **The list**, with **Import a list…** and **Export the list…**
     (section 40).
   - **Speed limit** and **When downloads finish** say what is set, and open to change it (sections 61 and 56).
   - **Settings…**, **Browser extension · connected** (or **Install the browser extension…** until one is),
     **Check for updates…**, **About Kapto** and **Quit**.

Closing the window does not stop Kapto: it keeps downloading in the tray, the small icons next to the clock. To
stop it completely, choose **Quit** from this menu.

**The tray icon.** Click it to open Kapto. Right-click it for a menu: what is downloading and how fast, **Show
Kapto**, **Download the copied link** (when you have copied one), **Pause all** or **Resume all**, **Speed
limit**, **When downloads finish**, **Recently finished** (your last files, and **Open the downloads folder**) and
**Quit**.

## 6. Add the browser extension

The extension is optional. It needs the Kapto app installed and running: the extension hands links over and
the app does the downloading, so on its own it does nothing.

1. In Kapto, open **Settings → Browser** and click **Add to Google Chrome** (or the name of your browser). Your
   browser's store opens at Kapto's page. You can also go there yourself:
   - Chrome, Brave, Opera and Vivaldi: the [Chrome Web Store](https://chromewebstore.google.com/detail/mpdlcdomklfjcenfahilmlgepnclabce)
   - Edge: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/gfdalimlekdfaccfomigdakfldondedk)
   - Firefox: [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/downloader-pro-integration/)
2. Add the extension there. With Kapto running, it finds the app by itself. There is no code or number to copy.
3. The chip in Kapto's window turns green: **Extension connected**.

What the extension does is in Part 7: a **Download** button on videos (section 34), a toolbar button that
shows what is on the page and can record what a page's player plays (sections 35 and 47), and, if you want it,
taking over the browser's own downloads (section 36).

**When other people use the same PC.** The extension only sends downloads to your own Kapto. If someone else's is
the one that is open, the toolbar button says **This browser isn't connected to this Kapto**. Check that it is
your Kapto, then press **Connect**.

---

# Part 2. Download

## 7. Download a file from a link

Copy the link to a file, such as an installer, a PDF or an archive. Click in Kapto's link bar, press
**Ctrl+V**, then **Enter**. The **Add download** window opens with the link already in it.

![The Add download window for a file: the link, the name and size, where it is saved with the free space, and Schedule](images/add-file.png)

1. **The link.** The tag beside the title says what Kapto takes it to be: **File**, **Video page**,
   **Stream**, **Torrent**, **Live stream** or **A page of videos**.
2. **The name** the file will be saved under, with its size beside it once the site has said. You can change
   the name.
3. **Save to**: the category. The category picks the folder: a program goes to Programs, a film to Video. The
   line beside it shows the full path the file will have. **Change…** picks another folder.
4. **The free space** on that disk, and whether the file fits. If it doesn't, you see how much it needs.
5. **Download** starts it now. With a start time set under **More options**, the key says **Schedule** instead,
   as here.

**Add, don't start** puts the download in the list without starting it. **More options** opens the rest:

- **Folder**: type a folder, or pick one you used before. **New category…** makes a category of your own, and
  **Remember this folder** uses the folder for that category from then on.
- **Start at**: a date and time to start later (section 12).
- **Note**: a note to yourself.
- **Other servers**: other web links to the same file, one per line. Parts come from all of them, so the file can
  arrive faster, and one server that stops doesn't stop the download.
- **Checksum**: the long number a site publishes beside a file (usually called SHA-256). Kapto checks the finished
  file against it.

If the link is in your list already, the window says so before you add it a second time.

You can also press **Ctrl+V** anywhere in the window, outside a text box, to put the copied link into the link
bar.

### Save a picture as JPG or PNG

Many sites send their pictures as WebP or AVIF, which some programs can't open. When the file is a picture, **Add
download** has **Save as**:

- **As it is (WebP)** keeps the picture the way the site sends it. The brackets say what kind of picture it is.
- **JPG** opens in every program. See-through parts become white.
- **PNG** loses nothing of the picture, and the file is larger.
- **WebP** makes a small file. **Other** has BMP and TIFF.

The name changes with your choice. Tick **Use this for all pictures from now on**, and Kapto saves every picture that
way: also those of a picture gallery (section 48), and those that start without this window. You can change it later
with **Save pictures as** in the settings (section 28).

A picture that moves, such as an animated GIF, stays as it is, because a JPG or a PNG would hold one moment of it. If a
picture can't be saved in the format you chose, you still get it the way the site sent it, and the list says why.

### Only some files of a ZIP

If the link is a ZIP archive, and its site can send a part of a file, **Add download** has **Files inside**. Choose
**Only some files**: a window lists what is in the archive before anything is downloaded. Tick the files you want and
click **Choose 3 files** (the number is how many are ticked). Only those are downloaded. They are taken out of the
archive into a folder named after it. **Choose files inside…** opens the window again.

### Files on an FTP server

A link that starts with `ftp://` or `ftps://` works like any other link. Kapto fetches the file over several
connections when the server allows it, and pauses and resumes it.

- **A folder.** If the link is a folder, the **Choose files** window lists every file in it, sub-folders included.
  All of them are ticked; untick what you don't want. The files keep their sub-folders on your disk.
- **A server that asks who you are.** Kapto asks for the username and password, and goes on. Tick **Remember for
  this site** if you don't want to type them again.

`sftp://` links are something else. Kapto doesn't download those, and says so.

### Metalink files

Some sites offer a small file that ends in `.metalink` or `.meta4`. It names one or more big files and every server
that has them. Paste its link, or drop the file on Kapto's window. Kapto downloads from the best servers at once,
moves on when one fails, and checks the finished file against the checksum in the Metalink. If it names several
files, you choose which ones.

## 8. Download a video

Paste the address of a page with a video on it (for example a video page on a video site) into the link bar
and press **Enter**. Kapto asks the site which qualities the video has, and how big each one is.

![Add download for a video: the qualities with their sizes, part of the video, where it goes, and the keys](images/add-video.png)

1. **The link** of the video page.
2. **The name.** Kapto names the file after the video's title.
3. **Quality.** One button for each quality this video really has, each with its size. **Best** is the highest
   one that plays on every TV and player, and says which that is, for example **1080p MP4**. **2160p** (4K) and
   **1440p** are there too when the video has them. **Audio only** saves just the sound. The sizes are estimates.
4. **Part of the video**: **Whole video**, or **Only some parts** to download just the minutes you want
   (section 9). It appears once Kapto knows how long the video is.
5. **Save to**: the category (Video) and its folder.
6. **Add, don't start** puts it in the list without starting it.
7. **Download** starts it.

**What "MKV" beside a quality means.** The biggest pictures come in newer formats, saved as an `.mkv` file. PCs and
new TVs play it; some older TVs don't. Sometimes a video has even 1080p only in a newer format. Then the list has
**1080p (MKV)** as a choice of its own: choose it to get the full 1080p for a PC or a new TV, or a smaller quality
without MKV for a TV that can't play it.

**Audio only** keeps the site's own sound as it is. To get MP3, Opus, M4A or FLAC instead, choose it under **Sound
only, saved as**, which appears when you pick **Audio only**. **Settings → Video & audio** sets it for every
download.

**More options** has these for a video, besides the folder, a start time and a note:

- **Audio language**: the soundtrack, on a video that has several. **Original** is the video's own.
- **Subtitles**: switch it on, then click the languages you want. Each says whether the subtitles are **from the
  uploader** or **automatic**. If the site doesn't list them, type the languages, for example `en, es`, or `all`.
- **Put them inside the file** keeps one file to share; players still let you turn the subtitles off. Off, they are
  saved beside the video, and **As SRT** saves them in the format every player and TV reads.

When the download finishes, Kapto joins the picture and the sound into one file. The list says **Joining video
and audio…** while it does that.

**A page that lists many videos**, such as a channel, is no problem: the button says **Choose videos…** and opens
the list (section 10). **A video that is copy-protected** can't be downloaded, and Kapto says so.

### A video inside another page

A news article, a course, a blog, a post: paste the address of the page. Kapto reads the page, finds the video its
player plays and names the file after the page. Most video sites work, from the big ones to Threads, Snapchat
Spotlight, Mixcloud, Substack or Aparat, and so do many pages of sites that are not about video at all. There is
no list to look up: paste the address and see. A post with several videos gives you all of them.

### When Kapto can't read the page

Some pages only play in a browser. The download then goes to **Needs you**. While a browser with the Kapto extension is
open, its row has **Find it with my browser**. Click it. Your browser opens the page in a tab behind the others, without
sound, and tells Kapto what plays there. The same download goes on, and the tab closes by itself.

- It can take a minute. The row says **Looking in your browser…** until then, and **Cancel** ends it.
- The page may want something from you first: to sign in, to say your age, or to see that you are a person. The row then
  says so and has **Open the page**. Do what the page asks, start the video, and press Kapto's **Download** button on it.
- If your browser finds nothing either, the row says so. **Open the page** takes you there, and the extension may still
  help: see section 41.

## 9. Download only part of a video

A two-hour talk, and you want ten minutes of it? Download just those minutes.

1. In **Add download** for a video, set **Part of the video** to **Only some parts**. The clip picker opens.

![The clip picker: a preview, Start here and End here, the timeline, and the list of clips](images/clips.png)

1. **Play preview** plays the video at 360p, from the playhead, so you can find the moments you want. It loads only
   when you press it. The download keeps the quality you chose. If your computer can't play the preview, type the
   times instead.
2. Move to where a clip should start and click **Start here** (or press **I**); move to where it ends and
   click **End here** (or press **O**).
3. **The timeline.** Click to move the playhead. Drag the edges of a clip to trim it.
4. **The clips**, with their start and end times. Click a time to type it exactly, for example `1:12:30`. The
   bin removes a clip.
5. **Add a clip at …** adds another clip where the playhead is.
6. **Save as**: **One video** plays the clips back to back in one file; **Separate files** makes one file per
   clip, numbered in timeline order, in one folder.
7. **Cut exactly on the frame.** Off, Kapto cuts without re-encoding, which is faster but may start a cut up to
   a couple of seconds early. On, every cut lands on the exact frame, and the clips are re-encoded to do it, which
   takes longer.
8. **Use 2 clips** (the number is how many you made) takes you back to **Add download**.

At the bottom of the picker, **Length** says how long your clips are together and how big they will be. The
keys along the bottom are shortcuts: **Space** plays and pauses, the arrow keys jump five seconds, **,** and
**.** move one frame, and **Del** removes the selected clip.

Back in **Add download**, your clips are shown small under **Part of the video**:

![Add download with two clips chosen: the clips on a small timeline, Edit clips, and Save as](images/add-clips.png)

1. **Only some parts** is selected.
2. Your clips, drawn on the video's length and listed with their times.
3. **Edit clips…** opens the picker again.
4. **Save as**: one video or separate files.
5. The key now says **Download 2 clips**. The sizes beside the qualities count only the time you keep.

Kapto downloads only those minutes (and a moment either side) where the site allows it. Where it doesn't, it
downloads the whole video and cuts it afterwards, and tells you that is what it did.

### A part of a broadcast that is still running

Many sites keep the last hours of a live broadcast, or all of it. Paste its address and choose **Only some parts**,
as for a video. The picker says how far back you can go, for example **Live · any part since the start can be
downloaded**, and has keys for the newest minutes, such as **Last 5 min**. If the streamer turned rewind off, only
the last few seconds are there.

## 10. Download a playlist or a whole series

Paste the link of a playlist or a channel into the link bar, or choose **⋯ → A playlist or channel…**.

![The Playlist window: a season with its episodes ticked, ways to pick them, the quality and the folder](images/playlist.png)

1. **The link.** Click **Show videos** if they are not listed already. The videos appear while Kapto reads the
   list, however long it is. **Stop** ends a long one early and keeps what is there.
2. **Show only titles with…** leaves the titles with your words in the list, which helps on a channel that has more
   than one show. **Select all**, **Select none** and **Invert** tick what you see.
3. **The videos**: number, title, episode (when the titles have episodes) and length. Click a row to tick it. To
   tick many, click the first, hold **Shift** and click the last. Private and deleted videos are grey and can't be
   ticked.
4. **By number** ticks videos by their place in the list: `1-10, 15, 20-` takes 1 to 10, 15, and 20 to the end.
   Click **Select**.
5. **By episode** picks by episode number instead, for example 1 to 7. **Single episodes only** leaves out uploads
   that hold several episodes in one video, and **Skip duplicates** takes one video for each episode when it was
   uploaded more than once. Click **Select**. This line is there only when the titles name episodes.
6. **Quality** and **Save to** apply to everything you add.
7. **Download 7** (the number is how many are ticked) adds them to the list.

When the link is a video that belongs to a playlist, **Only this video** takes just that one.

If the list can't be read, the window says why: there is nothing at the link, the site shows it only to people who are
signed in, or the site isn't answering. **Try again** beside the link asks once more. If the site stops answering
halfway, you keep the videos that are there already.

A playlist of songs can be saved as sound: set **Quality** to **Audio only** (section 29 has more about music). To
get a channel's next videos by themselves, subscribe to it (section 26).

## 11. Record a live stream

Paste the address of a live broadcast, the same way as a video. Kapto records it for as long as it runs.

In the list a recording shows **LIVE**, a level meter of the sound, and how long it has been recording. It also
appears under **Live and radio** in the side menu, with a dot while one is recording.

Where it starts is up to you, in **Settings → Recording → Start recording** (section 62): **From now**, **From
the start the stream keeps** (many broadcasts keep the last hours, so you can catch what you missed) or **From
minutes back**.

A recording ends when:

- the broadcast ends;
- you press its **Stop and save** key, which saves what was recorded as a normal video file;
- it is the time you chose for it; or
- it reaches the limit you set in **Settings → Recording → Stop recording after** (section 62).

**To have it stop at a certain time**, right-click it and choose **Stop recording at…**. Pick the time and click
**Save**. The row then says **until 21:45**. **Record until I stop it**, in the same window, takes the time away again.
For a camera, a TV channel or a stream's own address (`.m3u8`) you can also do this before the recording has started.

**When something goes wrong**, the recording waits instead of ending. It waits for as long as your PC has no
internet, and a quarter of an hour for a server that doesn't answer, then goes on in the same file; the list says
**reconnecting** meanwhile. It also goes on after your PC was asleep. If the PC restarts, or you quit Kapto, what was
recorded is kept: at the next start Kapto goes on if the broadcast still runs, and saves the file if it is over.

A recording needs room on your disk. About ten minutes before there is too little, its row says how much to free. On a
full disk it waits, and goes on once there is room. If a part of the broadcast was missed, the finished recording says how
much, for example **40 seconds are missing from this recording**.

With **Leave out ad breaks** on, the ad breaks a stream marks are left out of the file. To take only a part of a
broadcast, see section 9. Internet radio, cameras and the channels of your TV provider's list record the same way:
sections 45 and 46.

## 12. Start a download later

In **Add download**, open **More options**, tick **Start at**, pick the date and time, and click **Schedule**.
The download waits in the list and starts at that time.

Kapto has to be running at that time; it can be hidden in the tray. If it wasn't, the download starts when you open
Kapto. To pick another time, open the download's **⋯** menu and choose **Change the time…**. **Start now** starts it
straight away.

**A camera, or a stream's own address** (`.m3u8`), starts at the time you set, however many downloads are running. On
Windows, a sleeping PC is woken a minute before, if Windows allows wake timers (in its Power options). If Kapto was
closed at that time, the recording begins when you open Kapto, and its row says so, for example **Kapto was closed at
20:15; recording began at 20:40**. Other broadcasts, such as a radio station, some TV channels or a page on YouTube, wait
for a free place like any other download.

**Add, don't start** is the other way to wait: the download stays in the list, paused, until you start it yourself.

**Settings → Speed → Downloads at once** decides how many run together (3 at first). Downloads beyond that wait
in **Queued** and start as others finish. A live recording doesn't count while it runs. **Start now** on a queued
download starts it straight away. For downloads that should only run at night, or a few at a time, make a queue
(section 54).

## 13. Other ways to add a download

- **From the browser.** With the extension added, click **Download** on a video (section 34), use the
  toolbar button (section 35), or right-click a link and choose **Download with Kapto**. On a picture, right-click
  it and open **Save picture with Kapto** to save it **As it is**, as **JPG** or as **PNG**.
- **Drop it on the window.** Drag a link from your browser, or a `.torrent` or Metalink file from a folder, onto
  Kapto's window. It is added at once, without the **Add download** window. Drop a piece of text with several links
  in it and Kapto asks which ones you want.
- **Copy a file link.** When you copy a link that points straight at a file (one ending in `.zip`, `.mp4` and so
  on), Kapto opens **Add download** by itself. Copying an ordinary web page does nothing. You can turn this off:
  **Settings → Downloads → Watch the clipboard for file links**.
- **Open a torrent.** Double-click a `.torrent` file or click a magnet link in your browser, once Kapto is the
  app that opens them (section 58).
- **Many at once.** Paste a list of links, or a numbered pattern, in **⋯ → Several links…** (section 50).
- **Every file of a website**: **⋯ → Every file on a site…** (section 50).
- **From your phone**, on your home network (section 51), or **from a terminal** (section 52).
- **Subscriptions and feeds** add new videos and torrents by themselves (sections 25 and 26).

While a game or a film fills your screen, Kapto's own windows wait until you are done.

**A download only your browser can start.** Some sites give a file only to the browser that asked for it. If you
know your browser's developer tools: on the **Network** page, right-click the request, choose **Copy → Copy as
cURL**, and paste that into Kapto's link bar. Kapto sends the same request as your browser did.

---

# Part 3. Your downloads

## 14. The list and its groups

The list is grouped by what each download needs from you:

- **Needs you**: a download that stopped and needs you to do something. They sit together in a red card at the
  top of the list, each saying why in a plain sentence, with the button that fixes it beside it (section 19).
- **Downloading**: running now.
- **Queued**: waiting for a free slot, or for its start time. The one that starts next is at the top.
- **Paused**: paused by you, or by Kapto (on a metered connection, at your data limit, on a full disk, or when the VPN
  dropped; the badge says which).
- **Finished**: done.

![The list's own buttons: pause, start now, resume, retry and stop and save, each on the download it applies to](images/row-buttons.png)

1. A running download has **Pause**.
2. A queued one has **Start now**.
3. A paused one has **Resume**.
4. One that stopped has **Retry**, and here **Show folder**, because the disk is full.
5. A live recording has **Stop and save**, which saves what was recorded.

A finished download has **Open** and a folder icon that shows the file in its folder. If you deleted or moved the
file yourself, it says **File missing** and has **Download again**. Every row ends with **⋯**, which opens all the
actions for that download; a right-click on the row opens the same menu.

Under each name is where the download comes from and the one fact that matters for its state: the number of
connections, "joining video and audio", "starts when a slot frees up", the number of peers for a torrent, the
song playing on a radio station, how many files a gallery has so far. On the right are the progress bar, the size
done and the total, the speed and the time left.

**Several at once.** Hold **Ctrl** and click to choose more downloads, or **Shift** to choose everything in between.
Point at a group's heading and **Select all** takes the whole group. A bar at the bottom of the list then has
**Pause**, **Resume**, **Queue**, **Tags** and **Remove** for all of them, with only the ones that apply.

## 15. Pause, resume, retry and stop

- **Pause** stops a download and keeps everything downloaded so far. **Resume** carries on from there.
- **Retry** tries a download that failed again, from where it stopped.
- **Stop** (in the **⋯** menu) stops a download. On a live recording, **Stop and save** saves the recording.
- **Space** pauses the selected downloads, or resumes them if they are paused.
- **Pause all** / **Resume all** at the top right does it for everything, the ones that wait their turn included.

Kapto keeps a note of what each download has already got, beside the file. That is why a download carries on
after a restart, a crash or a power cut. When Kapto starts again it resumes what was running, unless you turned
that off (**Settings → Downloads → Resume unfinished downloads on startup**). A download that you paused or stopped
stays that way after a restart.

When the internet drops, downloads wait for it instead of failing, and carry on the moment it is back. The same goes
for a drive that is unplugged: the row says which drive it waits for. And when the disk is full, every download that
needs the room says how much to free (**Disk full: free 3.7 GB**) and goes on by itself once there is room.

**The first part of a video, now.** If a video isn't finished and you want to watch what is there, or its link died
halfway, choose **Save what's downloaded** in its **⋯** menu. Kapto makes a file that plays of the part it has. The
download itself stays as it is and can still go on.

## 16. A download's details

Click a download to open its details beside the list.

![A download's details: the percentage, a map of the file filling in across 8 connections, the speed, the state and the folder](images/details.png)

1. Click the download.
2. **The details**: the percentage, the size done and the time left, then a map of the file. Each square is a
   piece of the file: **done**, **now** (being downloaded) or **to go**. A big file is downloaded over several
   connections at once, each filling its own part. Below the map are the **Speed**, with a line of the last two
   minutes, the **State**, where it is **Saved to** and where it is **From**. At the bottom are the download's next
   step (here **Pause**), **Open folder** and a key that copies its link.

If the download stopped, a red card at the top says why, with the button that puts it right. A finished download says
when it finished, and anything Kapto had to do differently, such as cutting a clip out of the whole video.

The details fit what you are downloading:

- **A torrent** has three tabs. **Overview** says how healthy it is and has its **Speed limit**, its **Tags**, a
  **Web seed** and **First and last pieces first** (section 58). **Files** lists every file with its size, and
  **Choose files…** changes which ones you get. **Peers** says how many computers share it, and opens **Trackers and
  peers…** (section 23).
- **A radio station** has **Now** (the song playing) and **Songs** (every title so far).
- **A camera or a live stream** shows how long it has been recording.
- **A video** also says which quality it will have, and whether the subtitles go inside.

Click another download and the details follow it. **×** at the top, or **Esc**, closes them.

## 17. Find a download

- **The side menu** shows one group or one kind at a time: click **Needs you**, **Torrents**, **Video** and so
  on. **All downloads** shows everything again.
- **Filter by name or link** (or press **/**) shows only the downloads whose name or address contains what you
  type. Clear it with **×** or **Esc**. Type a tag, such as `#work`, to see the downloads you tagged (section 58).

If nothing fits, the list says so and offers **Clear the filter**, or **Look in all downloads** when you were looking
in one group only.

## 18. Finished files: open, drag, move and remove

- **Open** on a finished download opens the file in its usual program. **Open with…** (in **⋯**, on Windows) lets
  you pick another program. **Show in folder** opens the folder with the file selected.
- **Drag a finished download** out of the list onto a media player, a video editor or a folder. Double-clicking
  a finished download deliberately does nothing, so dragging never opens the file by mistake.
- **Rename…** (in **⋯**, or **F2**) gives the file another name, on your disk too. Its ending, such as `.mp4`, stays
  unless you type another one, and subtitles that came with a video are renamed with it. Kapto says so when a name
  is taken, or when it has a sign in it that Windows doesn't allow. A torrent's files keep their names, because the
  people you share with know them by these.
- **Save as** (in **⋯**, on a finished picture) makes a copy of the picture as JPG, PNG or WebP in the same folder. The
  picture you downloaded stays.
- **Copy link** (in **⋯**, or **Ctrl+C**) copies the address it was downloaded from.
- **Download again** (in **⋯**) appears when the file is gone from your disk, and fetches it again.
- **Remove from list** (or the **Delete** key) takes the download off the list and **leaves the file on your
  disk**. A bar at the bottom says so for ten seconds: **Undo** (or **Ctrl+Z**) puts it back as it was, and a download
  that wasn't finished goes on from where it stopped. A live recording that you remove ends there, and what was
  recorded is saved.
- **Delete file from disk…** (or **Shift+Delete**) removes the download and deletes its file, and the part
  of it already downloaded. Kapto asks first, because this can't be undone. If another program has the file open, the
  download stays in the list and Kapto says so.

With **Sort finished files into category folders** on (section 28), finished files go into Video, Music, Pictures,
Documents, Programs, Compressed, Fonts or 3D Models inside your main folder. A folder you chose yourself is left
alone.

With **Show a box when a download finishes** on (section 28), a small box offers **Open**, **Open folder** and
**Open with…** the moment a download is done.

## 19. When a download needs you

A download that can't carry on on its own goes to **Needs you**. It sits in the red card at the top of the list,
says why under its name, and has the button that fixes it beside it. The usual ones:

- **Your disk is full.** Free up some space, then click **Retry**. Nothing already downloaded is lost. (You seldom see
  this one: on a full disk, downloads wait under **Paused** and go on by themselves, section 15.)
- **This site shows the video only to people who are signed in.** When your browser with the Kapto extension is open
  and you are signed in to that site there, Kapto asks the extension for your sign-in for that one site and tries again
  by itself, wherever the link came from (your phone, a paste, the clipboard). If that isn't possible, click **Find it
  with my browser** (section 8). Or click **Open in browser**, play the video there with the extension on, and use its
  **Download** button.
- **Kapto couldn't read this page**, or **The app couldn't find a video on this page.** The video may still play in your
  browser: click **Find it with my browser** (section 8).
- **The file isn't at this link anymore.** Some sites hand out download links that only work for a while. Start the
  download again from your browser (or paste a fresh link) and it carries on where it stopped.
- **The site blocked this download.** Try again later, click **Find it with my browser**, or play the video in your
  browser with the extension on.
- **Can't save to that folder.** Kapto isn't allowed to write there. **Show folder** opens it, so you can see why.
  To save somewhere else, start the download again and pick another folder.
- **It doesn't match the checksum on its site.** Kapto checks a file against the checksum its site publishes, and
  downloads it a second time when it doesn't fit. If the second one is the very same file, the checksum on the site
  may simply be old, or the file may have been changed. **Keep it anyway** takes the file; the download goes on saying
  that it doesn't match. Do that only if you trust the site. For a checksum you typed yourself there is no such key: a
  file that doesn't match it isn't the file you asked for.
- **Your proxy could not be reached**, or asks for a password. Put it right in **Settings → Network** (section 63).
- **Kapto can't be sure this is the real site.** The site's security certificate isn't valid. First check your PC's
  date and time: a wrong date does this. An antivirus or a company network that looks into web traffic does it too.

With **Tell me when a download needs me** on (section 33), Kapto also shows a notification.

---

# Part 4. Torrents

## 20. Add a torrent

Paste a magnet link into the link bar and press **Enter**, drop a `.torrent` file on the window, or choose
**⋯ → A torrent…**. A web link to a `.torrent` file, or a bare info-hash, works in the link bar too.

![Add torrent: a magnet link pasted, with Add now and Next](images/torrent-add.png)

1. Paste a magnet link, or click **Browse…** to choose a `.torrent` file.
2. **Add now** starts it straight away with every file. You can still leave files out afterwards (section 22).
3. **Next** reads what is inside the torrent first, so you can choose the files before anything downloads
   (section 21).

Torrents are in the same list as everything else, under the same speed limit, with their own entry in the side
menu.

## 21. Choose the files in a torrent

After **Next**, Kapto shows everything inside the torrent.

![Choosing the files of a torrent: the folder, every file with a tick box, a size and a priority, and how much is chosen](images/torrent-files.png)

1. **Save to**: the folder the torrent's own folder is made in. **Files will be saved in** shows the full path.
2. **The files**, each with a tick box and its size. Untick what you don't want; skipped files are never
   downloaded. **Check all**, **Uncheck all** and **Invert** are below the list. Under **Priority**, **High** makes
   Kapto fetch a file before the others, and **Low** after them.
3. How many files are chosen, and their size out of the whole torrent.
4. **Add torrent** starts it.

A torrent with half its files skipped finishes at 100%, not 50%: skipped files don't count. You can change your mind
while it downloads, or after it finished: **Choose files…** in the details' **Files** tab (section 16) opens the same
list.

## 22. Torrent actions in the list

Right-click a torrent (or click its **⋯**) and open **Torrent** for the actions only torrents have.

![The Torrents view, and a torrent's actions in its right-click menu](images/torrent-menu.png)

1. **Torrents** in the side menu shows only your torrents.
2. The torrent's actions, under **Torrent**:
   - **Choose files…**: change which files are downloaded, while it runs.
   - **Play while downloading**: Kapto fetches the biggest file you chose (usually the video) from the start, and
     opens it in your media player as soon as enough has arrived.
   - **Trackers and peers…**: section 23.
   - **Why isn't it downloading?**, **First and last pieces first**, **Speed limit…**, **Add a web seed…** and
     **Complete from another torrent…**: section 58.
   - **Force re-check**: check the files already on disk against the torrent, for example after moving them
     back by hand.
   - **Move files to…**: move the torrent's files to another folder, and keep going from there.
   - **Save .torrent file…** and **Copy magnet link**: to give the torrent to someone else, or to keep it.

Further down in the first menu, **Tags…** groups torrents with tags such as `#linux` (section 58).

A torrent that stands still says why instead of sitting at zero for ever, for example **No one is sharing it at the
moment.**, and has a **Why?** button that offers the fixes. When a torrent finishes, Kapto stops sharing it, unless
you asked for more in **Settings → Torrents** (section 30).

## 23. Trackers and peers

**Trackers and peers…** opens the torrent's details.

![A torrent's trackers: each tracker's tier, status, peers and seeds, with Re-announce now and Check swarm size](images/torrent-trackers.png)

1. **Trackers** and **Peers**: two tabs.
2. **The trackers**: the servers that tell Kapto who else has this torrent, each with its **Status**
   (**Working**, **Contacting…** or **Not responding**) and how many peers and seeds it reported. Type a tracker
   address in the box below and click **Add**, or select one and click **Remove selected**.
3. **Re-announce now** asks the trackers for peers again. It is the usual fix for a torrent that has stalled.
4. **Check swarm size** asks how many seeds and peers exist, without joining.
5. **Download in order** fetches the pieces front to back (handy for watching while it downloads).
   **Share only (stop downloading)** keeps uploading to others but downloads nothing more, until you switch it off.
   **Super seeding** is for sharing a brand-new torrent of your own.

![A torrent's peers: each computer it is connected to, how much of the torrent it has, and the speeds](images/torrent-peers.png)

1. **Peers**: each computer the torrent is connected to, the program it uses, how much of the torrent it has,
   the speed in each direction, and how Kapto found it (a tracker, DHT or peer exchange).
2. A summary: how many are connected, how many have the whole thing, and how much has been received.

### What others can see

A torrent is shared in the open. While it downloads or shares:

- **Every peer sees your internet address**, and which torrent you are sharing. So does every tracker the
  torrent names. This is how BitTorrent works, in every program.
- **Your internet provider** can see that you use BitTorrent. Encryption (on at first, in **Network**) hides
  what is inside the traffic from simple shaping. It does not hide your address, and it is not anonymity.
- **Anonymous mode** (in **Privacy**) stops Kapto telling trackers and peers which program and version it is,
  and your computer's address on the home network. Your internet address is still seen.
- **A proxy or a VPN** is the only thing that hides your address. With a proxy set in **Network**, Kapto sends
  all torrent traffic through it, including the lookups of tracker names, and turns off everything that would
  go around it: finding peers on the home network, asking the router to open a port, and connections that
  others start to you. Through a proxy that cannot carry UDP (anything but SOCKS5), the DHT and uTP are off
  too. Tying torrents to your VPN in **Network** stops them altogether when the VPN drops.
- **The people on your own network** can see your computer looking for peers there (local peer discovery).
  It is off behind a proxy.

Kapto also protects you from the torrent itself:

- **File names.** A torrent names its own files. Kapto refuses a torrent, before anything is saved, when a
  name is a trick: one that would leave its folder (`..`), one with a drive in it (`C:`), or one that Windows keeps
  for a device (`CON`, `NUL`, `COM1`…). The row says which name it was. A name that Windows only can't write, such as
  `Part 1: Start.mkv`, is no reason to refuse it: that file is saved under the nearest name, `Part 1_ Start.mkv`.
- **Trackers on your own network.** A torrent can name a "tracker" on your computer or on a device at home,
  such as the router. Kapto leaves those out. Turn on **Allow trackers on this network** in **Privacy** if you
  run your own tracker at home.

## 24. Make your own torrent

Choose **⋯ → Create a torrent…** to share a file or a folder of your own.

![Create a torrent: the file or folder to share, where to save the .torrent, trackers, the format and private](images/torrent-create.png)

1. **Share**: click **File…** or **Folder…** and choose what to share.
2. **Save to**: where the `.torrent` file goes. Kapto suggests a name beside what you share; **Save as…** picks
   another.
3. **Trackers**, one per line (optional). Without any, people find each other through DHT.
4. **The format.** **Hybrid (v1 + v2)** works with every torrent program. **Comment** is optional.
5. **Private torrent** is only for private trackers that require it. On a public torrent it stops people
   finding each other without the tracker, so leave it off.
6. **Create.** Kapto reads every byte once, which can take a while on a big folder. The line above the keys says
   how many files, how big, and how many pieces.

## 25. Feeds: new torrents by themselves

**⋯ → Feeds…** watches RSS feeds you already use and adds new torrents that match your rules. Kapto does not
search for anything or suggest feeds; you paste the feed addresses.

![Feeds: checking automatically every 30 minutes, two feeds, and what one feed has right now](images/feeds.png)

1. Tick **Check these feeds automatically**, and choose how often (**every 30 min** at first).
2. **Your feeds.**
3. Type a feed address (it starts with `http://` or `https://`) and click **Add**. **Remove** removes the
   selected feed.
   A new feed takes only what appears in it after you add it. To take some of what it lists already, set
   **also take the last** before clicking **Add**.
4. **Test feed** fetches the selected feed now and shows what your rules would do, without adding anything.
5. **What this feed has right now**: a tick marks what a rule matches; the **Rule** column says which rule, and
   why a check would not take it now (listed before the feed or rule, the episode is already taken, it waits
   for a better copy). The line below sums it up.

Then make the rules on the **Rules** tab:

![Feed rules: each rule's name, what to include, what to exclude and where to save](images/feed-rules.png)

1. **The rules.** A rule takes an item when its name matches **Include** and does not match **Exclude**.
   Exclude always wins. **Save to** is the folder for what the rule takes. Untick **On** to pause a rule.
   Include and Exclude are patterns: `1080p` matches any name containing 1080p, `cam|sample` matches either word,
   and `ubuntu-.*-desktop` matches anything between the two parts.
   **Episodes** limits a rule to some episodes: `1x5-8` is season 1, episodes 5 to 8; `2x1-` is season 2 from
   episode 1 on; `3` is all of season 3. Leave it empty for any. Kapto reads the episode from the name
   (`S01E05`, `1x05`, `S01E05-E07`) and takes each episode **once**.
   **Quality order**, such as `1080p, 720p`: a copy that is not your first choice waits **Wait (min)** minutes
   for a better one, then the best copy seen is taken.
2. **Add rule** adds an empty rule to fill in. **Remove rule** removes the selected one.
3. **Save** keeps your feeds and rules. A new rule takes only what appears after it is saved.

Automatic checking with no rules takes nothing; Kapto says so. Each item is added only once. If a feed can't be read, its
row says in red since when, and why.

---

# Part 5. Follow channels

## 26. Subscriptions

**⋯ → Subscriptions…** follows a channel or a playlist and downloads its new videos by themselves. The address
of a podcast's feed works too.

![Subscriptions: three channels and a playlist, each with its quality and when it was last checked](images/subscriptions.png)

1. Paste the address of a channel or a playlist and click **Add**. **Quality** and **Save to**, below it, are for
   the one you add.
2. **Your subscriptions**: each one's name, its quality, and when it was last checked. The switch in front pauses
   one. The sliders icon opens its options, and the bin removes it (**Undo** at the bottom puts it back).
3. **Check now** checks them all straight away.

Kapto looks at a new subscription at once and notes what is already there. After that, only newer uploads are
downloaded. It checks by itself every three hours while it is running.

If its checks don't work, the row says so in red, under the name: since when, and why. Point at it to read all of it.
Kapto goes on trying, and the line goes away once a check works. When it is your own internet or proxy that is down, the
window says so once instead of in every row. **Waiting** under **Last checked** is no fault: YouTube answers only so many
questions an hour, and Kapto asks again at the next check.

### What to download from a channel

The sliders icon opens **Options for this subscription**:

- **Quality** and **Save to**, for this subscription alone.
- **Skip Shorts** and **Skip members-only videos**.
- **Longest** and **Shortest**: the length a video may have.
- **Only titles with any of** and **Skip titles with any of**: words, separated by commas.
- **New videos each check, at most**: when more come out at once, the newest are downloaded.
- **Download a video again if its file is deleted.**
- **Look for a better quality after** a number of days: a new video is often there in a lower quality first. Kapto
  looks once more later and downloads a better one if the site has it. The first file is kept.

---

# Part 6. Settings

## 27. How Settings works

Open Settings with the **Settings** key at the bottom of the side menu, **⋯ → Settings…**, or **Ctrl+,**. It opens
in the same window, in place of the list.

![Settings: Find a setting, ten pages down the side, Undo and Save at the bottom, and Back](images/settings-open.png)

1. **Find a setting**: type a word, such as `subtitles` or `proxy`, and Settings jumps to the first setting that has
   to do with it. **Enter** goes to the next one, and **Esc** clears the word.
2. **The pages**: **Downloads**, **Speed** (section 61), **Video & audio**, **Recording** (section 62),
   **Torrents**, **Network** (section 63), **Privacy**, **Browser**, **Remote** (sections 51 and 52) and **System**. A
   dot beside a page means that you changed something on it.
3. **Save** keeps your changes, and the line beside it counts them. **Undo** puts back what you haven't saved.
4. **Back**, or **Esc**, returns to your downloads. If something isn't saved, Kapto asks first.

Each switch says what it does as a sentence, with a line underneath when the result isn't obvious. Some switches show
more options below them once they are on. **Advanced**, at the end of a page, holds what few people need. Theme and
text size change as you pick them, so you can see them before you save. **Ctrl+K** can open any page directly: type
its name (section 53).

To take your settings to another PC, see section 40.

## 28. Downloads settings

![Settings, Downloads: the main folder, sorting into folders, the download box, keeping the PC awake, archives and behaviour](images/settings-downloads.png)

1. **Downloads.**
2. **Main folder**: where downloads go. **Change…** picks another.
3. **Sort finished files into category folders**: Video, Music, Pictures, Documents, Programs, Compressed, Fonts
   and 3D Models inside the main folder. Only files saved to your main folder; a folder you chose is left alone.
4. **Show the download box before starting**: on, a download from the browser opens **Add download** first, so
   you can check the name, the folder and the quality. Off, it starts at once.
5. **Keep the computer awake while downloading**: the PC doesn't go to sleep in the middle of a download. It
   sleeps as usual once nothing is downloading.
6. **Unpack archives when they finish**, and **Passwords** below it: section 57.
7. **Watch the clipboard for file links**: section 13.
8. **Resume unfinished downloads on startup.**

**Save pictures as**, under the category folders, is what a WebP, AVIF or HEIC picture is turned into once it is
downloaded: JPG, for example, which every program opens (section 7). **As they are** leaves them alone. Once you have
picked a format, **JPG, PNG and GIF pictures too** is there for turning those into it as well.

**Show a box when a download finishes**, below them, opens a small box with **Open**, **Open folder** and
**Open with…** as each download is done.

How many downloads run at once, connections and speed limits are on the **Speed** page (section 61).

## 29. Video and audio settings

![Settings, Video & audio: subtitles, what goes inside the file, the audio language, and songs](images/settings-video.png)

1. **Video & audio.**
2. **Download subtitles** (off at first). Switched on, it shows more:
   - **Languages**, the best first, by name or as a code: `English, Spanish`, or `all`.
   - **Use auto-generated when a video has none** takes the site's automatic subtitles if there are no others.
   - **Forced subtitles only** takes just the lines in another language, where a stream marks them.
   - **Put them inside the file, not beside it** keeps one file to share; players still let you turn them off. Off,
     there is also **Save them as SRT**, the format every player and TV reads.
3. **Inside the file**: **Title, uploader and date** and **Chapter marks** are written into the file, so a media
   library shows more than a file name. Chapter marks go into MKV files; an MP4 is kept to its picture and
   sound, so it plays on every TV and player. **Cover image** adds the video's picture when the file can hold one.
4. **Sponsored parts (YouTube)**: **Leave them in**, **Mark them as chapters** or **Cut them out**. Kapto asks
   SponsorBlock, a community service, which parts those are, and tells it which video it is.
5. **Audio language**: for videos with several soundtracks. Type a language, or several with the best first, such as
   `Spanish, English`. Empty means the video's own language. **Keep every language listed** keeps all of them in one
   file; your player lets you switch between them.

**Songs**, further down, is about downloads of the sound alone:

- **Save sound-only downloads as**: **Original quality** keeps the site's own sound. Or choose MP3, Opus, M4A or FLAC.
- **Make all songs equally loud**, so you don't reach for the volume between songs.
- **Add the cover, artist and album to songs.**
- **Split an album into its songs**: a whole album in one video is also saved as one file per song, in a folder.
- **Make a playlist file for music players**: a playlist saved as sound also gets a file that a music player opens as
  one list.

Live recordings have a page of their own: **Recording** (section 62).

## 30. Torrents settings

![Settings, Torrents: the upload limit, sharing back, torrents at once, opening torrents, and the watch folder](images/settings-torrents.png)

1. **Torrents.**
2. **Limit the upload speed**: pick a speed, or **Custom** to type one. It applies only to torrents; ordinary
   downloads never upload.
3. **Share back after downloading**: **Never** stops sharing the moment the download finishes (the default).
   **Once** shares until it has sent back as much as it took. **Always** keeps sharing for as long as Kapto runs.
   With **Custom** you say how many times. Unless it is **Never**, **Stop sharing after** appears below it, for a time
   limit; whichever comes first counts.
4. **Torrents at once** (5 at first). A few at once are faster than many.
5. **Use Kapto** makes Kapto the app that opens `.torrent` files and magnet links. The line beside it says whether
   it already is.
6. **Start any .torrent dropped into a folder**: switched on, choose the **Folder**, and what happens to the
   `.torrent` file **After adding**: **Rename it to .added** (the default), **Leave it alone** or **Delete it**.

How torrents connect (the port, encryption, DHT, a proxy, tying them to your VPN, a blocklist) is on the
**Network** page (section 63).

## 31. Privacy settings

![Settings, Privacy: anonymous mode, how sites are looked up, marking downloads and scanning them](images/settings-privacy.png)

1. **Privacy.**
2. **Anonymous mode** shares fewer details with trackers and peers. It is slower, and it is not a VPN.
3. **Look up sites through**: before a download, your PC asks a service for the address of the site.
   **Your network's own** is your internet provider's. **Cloudflare** or **Google**, encrypted, helps when your
   provider blocks a site, and hides from it which sites Kapto looks up. **Only through the encrypted service**, which
   appears below, never asks your provider, even when the other one can't be reached.
4. **Mark downloads as coming from the internet**: Windows then still warns before running or opening them, as
   it does for files your browser downloads. On at first. (Windows only.)
5. **Scan finished downloads for viruses**, with Windows Security, or with the program you put in **Scanner**
   (`{file}` stands for the downloaded file).

Under **Advanced**:

- **Verify TLS certificates** checks that each site is the one it says it is. Leave it on.
- **Allow trackers on this network** keeps trackers a torrent names on your computer or home network; they
  are left out at first (section 23, "What others can see").

## 32. Browser settings

![Settings, Browser, with Advanced open: the browsers on this PC, sites that need a login, YouTube's checks, the link with the extension](images/settings-browser.png)

1. **Browser.**
2. **Your browsers**: each browser on this PC and whether the extension is in it. One button puts it right:
   **Add to** the browser, **Turn it on** when it is turned off there, or **Open** the browser when it isn't running.
   **Connected** means that all is well.
3. **Use a browser's sign-ins**: for videos only you can see, when you don't use the extension. Kapto then reads that
   browser's sign-ins itself. **Off** at first. Chrome and Edge keep theirs locked from other programs, so this works
   best with Firefox. With the extension you don't need it: Kapto asks the extension for a site's sign-in when a
   download needs one (section 19).
4. **Get past the "not a bot" checks**: for YouTube. Fewer refusals and more qualities. On at first; a small helper is
   downloaded the first time it is needed.
5. **Let the browser extension send downloads**, under **Advanced**: how the extension hands downloads to the app.
   Leave it on.
6. **Bridge port**: where the extension finds the app. Leave it as it is unless another program needs that port.
7. **Pairing key**: the extension and the app agree on this by themselves. It stops other web pages from adding
   downloads.

**Cookies file**, the last line, takes a `cookies.txt` file with your sign-ins, for the rare site where nothing else
works.

## 33. System settings

![Settings, System: the four themes, text size, language, compact list, the tray, starting with Windows and notifications](images/settings-system.png)

1. **System.**
2. **Light**, **Dark**, **High contrast** (white and yellow on black, every text easy to read) or **Match
   Windows**, which also follows Windows' own contrast themes. On Linux it is called **Match system**.
3. **Text size**: **Small**, **Default** or **Large**.
4. **Language**: section 60.
5. **Compact list**: shorter rows, so more downloads fit.
6. **Close to the tray**: closing the window keeps Kapto running in the tray, and downloads keep going.
7. **Start with Windows** (on Linux, **Start when I sign in**), and below it **Start hidden in the tray**. A new
   installation on Windows has both on. Switched off in Task Manager? Turning it on here undoes that too.
8. **Tell me when a download finishes**, and below it **Tell me when a download needs me** (a failed download, a
   full disk, or a site that wants a login).

Further down the same page:

![Settings, System, further down: updates, crash protection, and the settings in a file](images/settings-updates.png)

1. **Check now** looks for a new version straight away.
2. **Check for updates automatically**: when Kapto starts, and every six hours while it is open.
3. **Download updates in the background**: a new version is fetched quietly and waits until you restart or quit
   Kapto (section 37). Never on a metered connection.
4. **Run downloads crash-protected**, under **Advanced**: each download runs on its own, so one bad file can't take
   Kapto down. Leave it on.
5. **Export…** and **Import…**: your settings in a file (section 40).

---

# Part 7. The browser extension

## 34. The Download button on videos

With the extension added and Kapto running, a **Download** button sits on the edge of each video player. It
shows the best quality there is, and hides when the video is full screen.

![The Download button on the top edge of a video player, with its menu of qualities and sizes open](images/video-button.png)

1. Click **Download**.
2. Choose a quality. Each one has its size; **Audio only** saves just the sound. The download goes to
   Kapto.

The **✕** on the button hides it on this page. **Never show this button on** and the site's name, the last line of the
menu, hides it on that whole site. The extension's options bring it back (section 36).

**The right mouse button** has more:

- On a link: **Download with Kapto**.
- On a video or a sound player: **Download this video/audio**.
- On an empty part of a page: **Grab video from this page**, and **Download all links with Kapto** (section 50).
- On text you selected: **Download selected links with Kapto**.

On sites that need you to be signed in, the extension passes Kapto what the site needs for that download. Kapto
doesn't keep it.

**From a private window**, a download uses that window's own sign-in, never your everyday one. Kapto writes nothing
about it down: it is in the list until you quit Kapto, and an unfinished one is deleted then. A finished file stays
where it was saved.

## 35. The extension's toolbar button

Click Kapto's icon in the browser's toolbar. (If you can't see it, click the browser's puzzle-piece button and
pin Kapto.)

![The extension's toolbar window: connected, the qualities of this page's video, Record what's playing, files found on the page, and what Kapto is downloading](images/ext-popup.png)

1. Kapto's icon in the toolbar. A number on it says how many videos and files this page has. A ring round it fills
   while Kapto downloads something from this browser.
2. **Connected** when the app is running.
3. **The qualities** of the video on this page, each with its size. If they aren't there yet, click **Look for a video on this page**.
4. **Download** with the quality you picked, and its size.
5. **Record what's playing**: for a video that can't be downloaded any other way (section 47). It shows on
   pages with a video player.
6. **Found on this page**: the other videos and files this page has, such as a PDF. Click one to
   download it. On a site that goes from one video to the next, the ones before are under **Played earlier in this
   tab**.
7. **In the app**: what Kapto is downloading, first what came from this browser. Pause, resume or open each one from
   here, or show it in its folder.
8. **Take over downloads**: on, files you download in the browser go to Kapto instead (section 36).

**Deep search on this site**, below the files, is for a page that plays a video Kapto doesn't list. Turn it on and
reload the page: the extension then also looks at what the player itself loads. It stays on for that site.

The sliders icon at the bottom opens the extension's options.

**When it isn't connected**, the window says why:

- **Kapto isn't running.** Click **Start Kapto**. Until then, downloads go to the browser as usual.
- **This browser isn't connected to this Kapto.** This happens on a PC that several people use, when the Kapto that is
  open is someone else's. Check that it is yours, then click **Connect**.

## 36. The extension's options

![The extension's options: taking over downloads, starting Kapto when it's closed, and which files Kapto takes](images/ext-options.png)

Every change is kept at once; **Saved** shows for a moment at the bottom.

1. **Take over downloads**: files you download in the browser go to Kapto instead. Off, the extension only takes what
   you ask it to: the toolbar button, the Download button, or right-click. It is the same switch as in the toolbar
   window.
2. **Start Kapto when it is closed**: a download opens Kapto for you, so it never waits for you to do it. The browser
   asks once whether the extension may do that.
3. **Choose by file type**: Kapto takes only the types you list, or all but them. The line below the switch says which.
4. **Leave small files to the browser**: files smaller than the size you write stay in the browser.

The other choices under **Files**:

- **Download a double-clicked file once**: a second click right after the first doesn't download it again.
- **Download PDF, MP4 and MP3 files**: a click on such a file downloads it with Kapto instead of opening it in the
  browser. Chrome and Edge ask once for permission.
- **Hold Alt to use the browser**: for the odd file you want in the browser.

Further down the page:

- **The Download button on videos**: show it **On every video that plays**, or **Only while the pointer is over the
  video**. **Never on these sites** lists the sites you hid it on; **✕** shows it there again.
- **Deep search**: the sites you turned it on for (section 35).
- **Who downloads from a site**: one line per site; the first that fits counts. **The browser downloads it** is for
  sites such as your webmail or your bank; **Kapto downloads it** always hands a site's files to Kapto.
  **+ Add site rule** adds a line; **✕** removes it.

At the end, click **Advanced** for the rest:

![The extension's options, Advanced: the connection and diagnostics](images/ext-options-more.png)

1. **Test connection** checks that the extension can reach Kapto. Pairing is automatic; **Port** and **Pairing key**
   above it are only for setting it by hand.
2. **Diagnostics**: what the extension decided for each recent download, and why. **Refresh**, **Copy** and
   **Clear**. The list is kept until you close the browser, and has nothing from a private window. Copy it into a
   message to us when a download from the browser doesn't do what you expect.

Also under **Advanced**:

- **Hide the browser's download bar** (Chrome, Edge and browsers like them) keeps the browser's own download bubble
  from flashing when a download goes to Kapto.
- **Download through the proxy the browser used** (Firefox): if an add-on sends a site through a proxy, Kapto uses the
  same one.

### When a download stays in the browser

Now and then the browser keeps a download that was meant for Kapto. The toolbar window then says **Your last download
stayed in the browser**, and why. The file is in the browser's own downloads. What to do next time:

- **Kapto wasn't running**: start it, or let the extension start it (3 above).
- **The browser wasn't connected to Kapto**: click **Connect** in the toolbar window.
- **Kapto took too long to answer**, or **didn't take it**: right-click the link and choose **Download with Kapto**.
- **It came from a form**: you filled something in, or sent a file, and the site answered with a download. Only the
  browser can ask for some of those again.
- **The page made this file itself**: only the browser has it.
- **The extension may only use this site when you click it**: in your browser's extension settings, let Kapto work on
  all sites.

---

# Part 8. Help

## 37. Updates

Kapto looks for a new version when it starts and every six hours while it is open. It downloads the new version
quietly once your own downloads are done, and checks that it is the real one. Nothing is installed until you say
so: when it is ready, a key appears above **Settings** in the side menu.

![An update waiting: Restart to update, above Settings](images/update-ready.png)

1. Click **Restart to update**.

![What's new in the new version: the release notes, and Skip this version, Open zylio.net, When I quit Kapto and Restart and update](images/update.png)

1. **What's new**: what changed since the version you have.
2. **Restart and update.** Windows asks for permission; click **Yes**. Kapto closes, puts the update in and opens
   again a few seconds later. Running downloads pause for it and carry on where they stopped.
3. **When I quit Kapto** leaves it until you quit Kapto yourself. The key then says **Updates when you quit**, and Kapto
   stays closed afterwards. Shutting down the PC doesn't count: the update waits for the next time.
4. **Skip this version** stops Kapto offering that version by itself. **Check for updates** still shows it.
5. **Open zylio.net** opens Kapto's website.

The next time Kapto opens, the key says **What's new in** and the version, and shows what the update changed. You can
read it again later with **What's new** in **⋯ → About Kapto**.

**While a live recording runs**, restarting would end it. **When I quit Kapto** is then the blue key, and the other one
says **Restart now anyway**. What is recorded so far is kept either way.

**When nothing is downloaded by itself.** With **Download updates in the background** off in **Settings → System**, or
on a metered connection, Kapto only tells you: the key says **Update to** and the version, and the window has
**Download and install** and **Later**.

**If an update doesn't go in**, Kapto puts everything back as it was and says so in this window: **The last try didn't
go in**. Your Kapto still works. Try again, or get the new version from [zylio.net](https://zylio.net) and install it
over the old one.

To check yourself, choose **⋯ → Check for updates…** or **Settings → System → Check now**. That also fetches the
newest support for websites.

**On Linux**, the AppImage updates itself in the same way, without asking for permission. A Kapto installed from
the .deb package tells you about a new version and has **Open download page** instead.

**A portable copy** (a Kapto that keeps its data in a folder called `data` beside the program) updates itself inside its
own folder. If it can't, it says so: put the new version's files over the old ones and keep the `data` folder.

**Support for websites** updates by itself, once a day. When a site changes, its downloads don't stay broken until the
next version of Kapto: the next download uses the new support, and there is nothing to restart.

The browser extension updates through your browser's store, on its own.

## 38. What needs the internet

Downloading needs the internet, of course. Apart from your downloads, Kapto connects to:

- **GitHub**, when Kapto starts and every six hours, to look for a new version and download it (you can turn off
  both in **Settings → System**), or **zylio.net** when GitHub can't be reached;
- **GitHub and the Python Package Index**, once a day, for newer support for websites, and GitHub once a week for
  picture galleries, if you use them;
- **The public tracker list**, at most once a day, when **Add public trackers to find more peers** is on;
- **The blocklist** you give it, when **Block addresses on a list** is on;
- **A port checker** (portcheck.transmissionbt.com), only when you click **Check** beside the torrent port or use
  **Why isn't it downloading?**;
- **Cloudflare or Google**, for the addresses of sites, when you choose one of them under **Look up sites through**;
- **SponsorBlock**, for videos you download from YouTube, when **Sponsored parts** is set to mark them or cut them out;
- **The sites you subscribe to and the feeds you add**, to check for new items;
- **Helper programs**, downloaded once, the first time you need them: one that joins picture and sound and records
  live streams, two that let YouTube downloads run at full speed and past its checks, one for picture galleries, and
  one that unpacks `.7z` and `.rar` archives. Each comes from its own project's official release and is checked before
  Kapto uses it.

The phone page (section 51) works on your home network only. Kapto has no account, sends no usage statistics and
shows no ads. The browser extension talks only to the Kapto app on your own PC.

## 39. Keyboard shortcuts

Anywhere in Kapto's window:

| Keys | What they do |
|---|---|
| **Ctrl+K** | Find any action (section 53) |
| **Ctrl+V** | Put the copied link into the link bar (anywhere outside a text box). With several links copied, it opens **Several links** |
| **Enter** | In the link bar: add what is in it |
| **Ctrl+N** | Open Add download |
| **Ctrl+Shift+N** | Several links (section 50) |
| **/** or **Ctrl+F** | Jump to Filter by name or link. In Settings: find a setting |
| **Ctrl+Z** | Undo: put back the downloads you just removed from the list |
| **Ctrl+,** | Settings |
| **Ctrl+Q** | Quit Kapto |

In the list, for the selected downloads:

| Keys | What they do |
|---|---|
| **↑** and **↓** | Go from one download to the next. With **Shift**, select several |
| **Ctrl+A** | Select them all |
| **Space** | Pause, or resume |
| **Enter** | Show the details |
| **F2** | Rename |
| **Ctrl+C** | Copy the links |
| **Delete** | Remove from the list (files stay) |
| **Shift+Delete** | Remove and delete the files (asks first) |
| **Esc** | Close the details, then select nothing |

In the clip picker: **Space** play and pause, **←** and **→** five seconds, **,** and **.** one frame, **I** start
here, **O** end here, **Del** remove the selected clip.

## 40. Your data and backups

Kapto keeps its list, settings and logs in one folder:

- **Windows**: `%LOCALAPPDATA%\Kapto` (paste that into File Explorer's address bar)
- **Linux**: `~/.local/share/Kapto`

In it are `downloads.db` (the list), `settings.json`, and a `logs` folder. A portable copy keeps them in its own `data`
folder.

Kapto does not make backups by itself. To keep a copy of your list and settings, quit Kapto and copy that folder.
Your downloaded files are not in it; they are in your Downloads folder (or wherever you chose).

### Take your settings to another PC

1. In **Settings → System**, open **Advanced**. Beside **These settings in a file**, click **Export…**.
2. If your settings hold anything secret, Kapto lists it: the passwords for archives, your proxy's password, a feed
   whose address has a key in it. Each is left out unless you tick it. Anyone who gets the file can read what you
   ticked.
3. Choose where to save the file.
4. On the other PC, open the same page, click **Import…** and pick the file. The settings change at once.

What ties Kapto to this PC, such as your paired phones or a virus scanner of your own, stays out of the file. A password
that isn't in the file keeps its value on the other PC. The download folder goes along when the other PC can use it. If it
can't, because it has no such disk for example, that PC keeps its own.

### Take your list to another PC

Choose **⋯ → The list → Export the list…** here, and **⋯ → The list → Import a list…** there. The downloads arrive on
hold: select them and press **Resume** when you want them. Ones already in the list there, and ones that were finished,
are left out. A plain text file of links imports too, and opens **Several links** (section 50).

## 41. If something goes wrong

- **The browser extension says Kapto isn't running, or Kapto says Waiting for the extension.** Click **Start Kapto** in
  the extension, or start Kapto yourself. If it is already in the tray, look in **Settings → Browser → Advanced**: **Let
  the browser extension send downloads** must be on. Then reload the web page.
- **A download failed.** Its row says why and has a button for the next step. Section 19 goes through them.
- **A download stays at 0%.** Click **Retry**. If it keeps happening, start it from the browser with the
  extension on, so Kapto gets what the site needs.
- **A page has a video, but Kapto doesn't find it.** Click **Find it with my browser** on the download's row (section 8).
  Or play it in your browser and use the extension: the Download button on the video, then **Deep search on this site**
  (section 35), and last **Record what's playing** (section 47).
- **A video download is slow, or stops with a message about the site limiting it.** Some sites limit how much one
  connection can take. Kapto waits and carries on by itself; leave it running.
- **A torrent finds no one.** Right-click it and choose **Torrent → Why isn't it downloading?** (section 58). It checks
  the usual causes and offers the fix for each.
- **The phone page won't open on your phone.** The phone and the PC must be on the same home network (not a guest
  Wi-Fi, and not mobile data). If Windows asked whether to let Kapto use the network, it needs **Private networks**
  allowed. Then open the page again.
- **"Windows protected your PC" when installing.** Click **More info**, then **Run anyway** (section 2).
- **"Kapto needs a repair."** Some of Kapto's own files are damaged or missing, most likely after a power cut. Click
  **Repair**: Kapto downloads the version you have, puts its files back and starts again. Your downloads, list and
  settings are kept.
- **"Kapto closed unexpectedly last time."** The window shows what Kapto wrote down about it. Nothing is sent anywhere.
  If you want to help us fix it, click **Copy report** and paste it into an email to us. Your name and folders are left
  out of it.
- **The window looks cut off on a small screen.** Make it bigger, or set **Settings → System → Text size** to
  **Small**.

When you write to us about a problem, please attach the log: the file `logs\downloader.log` in Kapto's data
folder (section 40).

## 42. Uninstalling

**Windows:** open **Settings → Apps → Installed apps**, find **Kapto**, click **⋯** and choose **Uninstall**. Or
use **Uninstall Kapto** in the Start menu. If Kapto is still open, or in the tray, it is closed first.

**Linux:** if Kapto starts with your computer, turn **Start when I sign in** off in its Settings. Then delete the
AppImage file. If you installed the `.deb` package, remove **Kapto** in your software app, or type
`sudo apt remove kapto` in a terminal.

Your downloaded files are not touched. Kapto's data folder (section 40) is left too, so a reinstall picks up your
list and settings; delete that folder yourself if you want them gone. Remove the browser extension from your
browser's extensions page.

## 43. Words you will see

- **Category**: the kind of file (Video, Music, Pictures, Documents, Programs, Compressed, Fonts, 3D models, Other),
  which decides its folder.
- **Checksum**: a fingerprint of a file. If a file's checksum is the one its site published, the file arrived exactly as
  it was sent.
- **Clip**: a stretch of a video you chose to download on its own.
- **Connection**: one line of download from a site. Kapto downloads a big file over several at once.
- **DHT**: a way torrents find each other without a tracker.
- **DRM**: copy protection. Video protected this way can't be downloaded or recorded.
- **FTP**: an old way to keep files on a server. Its links start with `ftp://` or `ftps://`.
- **Gallery**: a set of pictures (an album, an artist's page, a search on a picture site), downloaded as one
  folder.
- **Magnet link**: a link that names a torrent. It starts with `magnet:`.
- **Metalink**: a small file that lists every server a big file can be downloaded from.
- **Metered connection**: a connection that counts what you use, such as a phone hotspot.
- **MKV** and **MP4**: two kinds of video file. An MP4 plays on almost everything; an MKV holds the newer, bigger
  pictures, and some older TVs don't play it.
- **Peer**: another computer sharing the same torrent. A **seed** is a peer that has all of it.
- **Proxy**: a computer in between that your traffic goes through.
- **Queue**: a group of downloads with its own days, hours, speed and number at once.
- **Queued**: waiting for its turn, or for the time you scheduled.
- **Ratio**: how much of a torrent you have shared back, compared with what you downloaded.
- **RSS feed**: a list a website publishes of its newest items.
- **Tag**: a word you give downloads, such as `#work`, to find them together.
- **Torrent**: a file shared between many computers at once, each sending parts of it to the others.
- **Tracker**: a server that tells torrent programs who else has a torrent.
- **Tray**: the small icons next to the clock, where Kapto keeps running when its window is closed.
- **VPN**: a private network connection. Torrents can be tied to it, so they stop if it drops.
- **Web seed**: an ordinary web address that has the same files as a torrent.
- **WebP** and **AVIF**: newer kinds of picture file. They are small, and some programs can't open them.

## 44. Get help

**⋯ → About Kapto** shows your version, with links to our website and our support address. **What's new** there shows
what this version brought.

![About Kapto: the version, links to zylio.net and support, and What's new](images/about.png)

Write to [support@zylio.net](mailto:support@zylio.net). Tell us your Kapto version, what you did, and what
happened, and attach the log (section 41).

Download only what you have the right to download.

### Support Kapto

Kapto is free and has no ads, and nothing in it is locked. If it saves you time and you want to support it, the
heart above **Settings** opens our page in your browser. After your 20th download Kapto asks once, in a small card
below the list. **Not now** puts it away for at least 60 days, **Don't ask again** for good. It never comes while
something is downloading.

Kapto is made by a small team at zylio. If something in this guide doesn't match your screen, tell us
at [support@zylio.net](mailto:support@zylio.net).

---

# Part 9. More things Kapto downloads

## 45. Record internet radio

Paste a radio station's link into the link bar and press **Enter**: the stream's own address, or the file a station's
website offers as "Listen" (`.pls`, `.m3u`, `.asx` or `.xspf`). Kapto records it as it plays, for as long as you like.

- In the list the station shows **FM** and **ON AIR**, and under its name **Now playing:** with the song that is
  on, when the station sends titles.
- Its details have **Now** and **Songs**: every title played while you recorded.
- **Stop and save** ends the recording and saves it as one audio file. **Stop recording at…** in its **⋯** menu ends it
  by itself, at the end of a show for example (section 11).
- With **Settings → Recording → Split radio recordings into songs** on (section 62), the recording is saved as
  one file per song instead, named after each title, in a folder named after the station.
- If the connection drops, the recording waits and then goes on (section 11).

A podcast episode or a single song file is a file, not a station: it downloads the ordinary way.

## 46. Record a camera or a live feed

Paste an `rtsp://`, `rtmp://` or `srt://` address into the link bar: an IP camera, a home video recorder, or a
studio feed. Many live platforms also send their broadcasts as one endless video file (HTTP-FLV); Kapto spots
those by itself and records them the same way.

The recording shows **REC** in the list, under **Live and radio** in the side menu. It runs until you press **Stop
and save**, which turns it into an MP4 (or MKV) file, until the feed ends, until the time you set with **Stop recording
at…** (section 11), or until the limit in **Settings → Recording → Stop recording after** (section 62).

If the feed drops, the recording waits for it: for as long as your PC has no internet, and a quarter of an hour for a
camera that doesn't answer. Then it goes on.

### TV channels from your channel list

Many TV providers give their customers a **channel list**: a file, or a web address, that names every channel and where
it is broadcast. Its name often ends in `.m3u` or `.m3u8`. Kapto shows its channels and records the ones you choose. It
brings no list of its own: yours comes from your provider, and what you may record is between you and them.

Choose **⋯ → A TV channel list…**, paste the list's address and click **Open**, or click **Choose a file…**. You can also
drop the file on Kapto's window. If you paste the address into the link bar, Kapto sees that it is a list and offers
**Choose channels…**.

![The TV channels window: a list with its channels, one of them chosen, the search, the groups, and Record at… and Record now](images/channels.png)

1. **The list**: its address or its file.
2. **Find a channel** by a part of its name, or by its number. The menu beside it shows one group only, such as News.
3. **The channels.** Click the one you want. To choose more, hold **Ctrl** and click each of them, up to 20 at a time. One
   that says **Protected** is copy-protected and can't be recorded.
4. **Record now** begins at once, and so does a double-click on a channel. **Record at…** asks from when until when. Kapto
   has to be open then, and the computer awake.

The recording is named after the channel and its start, for example **Harbour News 2026-12-23 20-00**. How many channels
you can record together is up to your provider.

With an end time, the row says **until 21:45**. The recording ends by itself then, and the file is saved. **Stop recording
at…** gives it another end (section 11). If the channel isn't on the air yet, or falls silent in the middle, a recording
with an end time waits for it until then. If nothing came, its row says so. If Kapto was closed when it should have begun,
what is left of the time is recorded at the next start.

If the list doesn't open, the window says why. When the server refuses to give it, its address may have run out: ask your
provider for a new one.

## 47. Record what a page's player plays

Some sites play video in a way nothing can download: no file and no playlist, just pieces the player fetches
in its own way. For those, the extension can record what the player plays.

1. Open the page and start the video.
2. Click Kapto's icon in the toolbar and choose **Record what's playing** (section 35).
3. Let the video play. The toolbar icon shows **REC**, and the window shows how long it has been recording.
4. Open the toolbar window again and click **Stop and save**.

Kapto joins what was recorded into one video file and puts it in the list as a finished download, named after
the page's title.

Good to know:

- It records **in real time**, from the moment you click it, in the quality the player is showing. Leave the
  video playing until you stop.
- You can jump ahead, go back, or change the quality meanwhile: picture and sound stay together. What you skipped
  isn't in the file, and what you played twice is in it once.
- Closing the tab or leaving the page saves what was recorded so far. A recording that stops by itself is saved too.
- If Kapto is closed in the middle, it saves the recording the next time it starts.
- Now and then the parts can't become one file. Kapto then saves each part as a file of its own, and the list says so.
- **Copy-protected video (DRM) is never recorded.** Kapto says so and stops; there is nothing to save.
- Where a normal download works (the qualities show in the toolbar window), use that: it is faster and better.

## 48. Picture galleries

Paste the link to an album, an artist's page, a picture-site search or a manga chapter, the same way as any
link. Kapto downloads every file in it into one folder, named after the link (for example
`artstation.com - artist - name`), inside your main folder.

- Picture sites (ArtStation, Pixiv, DeviantArt, Danbooru and many more) go straight to galleries.
- On other sites, when a page has no video but its pictures can be downloaded, Kapto switches to downloading
  them by itself.
- The row shows **IMG**, and under its name how many files it has so far.
- **Pause** stops it; **Resume** carries on without fetching again the files it already has.
- If a few files in a big gallery are gone (deleted by the site), Kapto keeps the rest and finishes.
- With a format chosen in **Save pictures as** (section 28), its pictures are saved in that format once all of them are
  here.

The first gallery takes a moment longer: Kapto downloads a helper program for it once, and keeps it up to date
(section 38).

Sites that only show posts to people who are signed in need your sign-in. With the extension in your browser and
you signed in to the site there, Kapto asks for it by itself (section 19). An X post that X hides from people who
aren't signed in says so in the list.

Kapto does not download from sites that exist to re-post performers' and creators' paid or private work without
their consent. A link to one is refused.

### Google Photos albums

Someone shared an album with you by a link? Paste it. The **Choose files** window lists every photo and video in the
album, in their original size. All are ticked; untick what you don't want and click **Download**. They go into a folder
named after the album. If you paste the link of a single photo, you get that photo.

## 49. Links to cloud storage

Paste a sharing link from a cloud storage service and Kapto downloads the file itself, not the service's web
page:

- **Google Drive**, **Dropbox** and **OneDrive** share links: the file, at full speed, resumable.
- **Google Docs, Sheets and Slides** links: the document as a Word, Excel or PowerPoint file.
- **Mega** links: Kapto downloads the file, decrypts it and checks that it arrived exactly as it was shared.
- **Mediafire** and **Pixeldrain** links: the file.
- **Gofile** and **Terabox** only hand files to a real browser. Kapto says so: open the link in your browser and
  download it there, with the extension on to hand it to Kapto.

A Google link has to be shared with everyone who has the link. If it isn't, Kapto says so: ask the person who sent it to
change that, or open the link in a browser where you are signed in and download it there.

### A shared folder

Paste the folder's link, the same way. The files go into a folder named after it, with the same sub-folders inside.

- **Google Drive**: the **Choose files** window opens with everything in the folder, sub-folders included. All of it is
  ticked; untick what you don't want and click **Download**. Docs, Sheets and Slides come as Word, Excel and PowerPoint
  files, and Drawings as pictures. The window says what is left out because Google has no file for it, such as a form or
  a map.
- **Mega**, **Mediafire** and **Pixeldrain**: every file in the folder is added to the list. A link to one folder inside
  a Mega share brings only that folder.

In the **Choose files** window, untick a kind (**Images**, **Documents**…) to leave all of it out, or type in **Filter by
name or address** to find a file. Closing the window with **Cancel** adds nothing.

## 50. Several links at once

Choose **⋯ → Several links…** (or press **Ctrl+Shift+N**).

- **Paste a list**: one link per line, or a piece of text with links in it. Kapto shows how many it found, and leaves
  out the ones that are there twice.
- **Or type a numbered pattern**: `https://example.com/photos/img[001-100].jpg` makes a hundred links, img001.jpg
  to img100.jpg. `[a-z]` works for letters.
- Choose **Save to**, then **Download** (it says how many) or **Add, don't start**.

### Every link on a page

Right-click a page in your browser and choose **Download all links with Kapto**. Or select a part of the page first and
choose **Download selected links with Kapto**. The window **Links on this page** opens with what is there:

- **Tick the kinds you want** at the top: **Videos**, **Audio**, **Images**, **Archives**, **Documents**, **Programs** and
  **Other links**. **Only from this site** leaves out links to other sites. **Filter by name or address** finds one.
- **Tick the links** in the list, or use **Select all** and **Select none**.
- **Check links** asks each site whether the file is really there, and fills in its name and size. **Status** says
  **Online**, **Not found**, **Needs sign-in**, **Server busy**, **A web page, not a file** or **No answer**.
- **Archives** have a small list of their own below, with one line for all the parts of one archive. Type its password
  there if it has one. **Extract when done** unpacks it.
- Choose **Save to**, then **Download** or **Add, don't start**.

### Every file on a site

Choose **⋯ → Every file on a site…**. Kapto reads a page and the pages it links to, and lists every file it finds.

1. **Start page**: the address to begin at.
2. **How far**: **Only this page**, **This page and the pages it links to**, or pages up to two or three links away.
3. **Read at most**: how many pages Kapto reads before it stops. **Stay on this site** keeps it from following links to
   other sites.
4. Click **Grab**. **Stop** ends it early, and shows what was found so far.

The files then open in the same **Links on this page** window.

**To take your list to another computer**, see section 40.

## 51. Send downloads from your phone

Found something on your phone? Send it to the PC.

1. Open **Settings → Remote** and turn on **Let my phone send downloads**. Click **Save**.
2. Click **Pair a phone**. A QR code and a six-digit code appear. Point your phone's camera at the QR code and
   open the link: the phone pairs by itself. (Or open the address on the phone, type the code and press **Pair**.)
   The first time, the phone's browser warns that the connection's certificate isn't from an authority it knows:
   Kapto made it itself. Check that the fingerprint the browser shows matches **Certificate fingerprint** in
   Kapto's Settings, then continue to the page.
3. Bookmark the page that opens, or add it to your home screen.
4. Paste a link under **Paste a link** and press **Download**. It starts in Kapto on the PC. For a video, choose the
   quality first; **Qualities of this video** asks the site which ones it has.

The page answers each time: **Sent. It is in the list on your computer**, or that the link is in the list already, or
that Kapto can't be reached because the PC is off.

From the page you can also **Send a .torrent**, see your downloads with the free space left, pause, resume or
remove a download, and **Start the queue**. What is running comes first; a long list ends with how many more there are
in Kapto. The page speaks the language Kapto speaks.

It works on your home network only: the phone and the PC must be on the same Wi-Fi or router, and everything
between them is encrypted. The pairing code works once, for five minutes; each phone then has a key of its own, kept
in that phone's browser and never in the page's address. Under **Paired phones** Kapto lists them: **Remove phone**
cuts one off at once, and the others keep working. To let it in again, pair it with a new code. While the page is on,
the status strip says **Phone page: on**.

The first time, Windows may ask whether Kapto may use the network: allow it on **Private networks**.

## 52. Commands in a terminal

Kapto comes with a command-line program, `kapto-cli`, for scripts and for people who like a terminal. On Windows it
is in Kapto's folder: `"C:\Program Files\Kapto\kapto-cli.exe"`. On Linux, the Kapto program itself takes the same
commands. `add` starts Kapto if it isn't running; `get`, `channels` and `quit` don't need it running; the rest do.

| Command | What it does |
|---|---|
| `kapto-cli add URL [URL …]` | Add downloads. Patterns such as `img[001-100].jpg` work. Add `--dir FOLDER` to choose the folder, `--name FILE` to choose the file name (one link), `--hold` to add without starting, `--queue NAME` to put them in a queue. For a video, `--quality 720p` (or `best`, `1080p`, `1080p-mkv`, `audio`…) chooses what it gets, and `--audio-format mp3_320` saves only the sound, as MP3 (also `original`, `mp3_v0`, `mp3_256`, `mp3_192`, `mp3_128`, `opus`, `m4a`, `flac`). For a picture, `--picture jpg` (or `png`, `webp`, `bmp`, `tiff`, and `original` for as it is) chooses what it is saved as |
| `kapto-cli status` | List the downloads with their ids. `--active` shows only running and waiting ones |
| `kapto-cli pause ID …` | Pause downloads. `all` pauses everything |
| `kapto-cli resume ID …` | Resume downloads. `all` resumes everything |
| `kapto-cli stop ID …` | Stop downloads |
| `kapto-cli remove ID …` | Remove downloads from the list. `--delete-files` also deletes what they downloaded |
| `kapto-cli start` | Start a queue: everything waiting or held in it. `--queue NAME` for one of your queues |
| `kapto-cli wait [ID …]` | Wait until downloads finish (with no ids: every one not finished yet). `--timeout SECONDS` to stop waiting. Ends with 0 when all finished, 1 when some failed or were stopped, 3 when the time ran out, 4 when Kapto isn't running |
| `kapto-cli probe URL` | Look a link up without adding it: its name, size and type, and for a video every quality with its size |
| `kapto-cli get URL` | Download one link right here, in the terminal, without Kapto running. `--dir`, `--name`, `--quality` and `--picture` as for `add`. Prints the saved file's path |
| `kapto-cli channels LIST` | Show what is in a TV channel list (section 46), given its web address or its file: each channel's number, name, group and address. `--find WORDS` and `--group NAME` show only some, `--limit NUMBER` the first ones. `add` with a channel's address records it |
| `kapto-cli quit` | Close Kapto and wait until it is gone. Its downloads carry on the next time it opens |

A folder without a full path, such as `--dir films`, is a folder where your terminal is.

**For scripts:** add `--json` to any command and it prints one JSON object instead of text, such as
`{"ok": true, "ids": [12]}` for `add` or `{"ok": true, "downloads": [...]}` for `status`. A failure prints
`{"ok": false, "error": "..."}` and ends with a non-zero exit code.

### AI assistants (MCP)

Kapto can be controlled by an AI assistant that speaks MCP (the Model Context Protocol), such as Claude Desktop. It
is off until you turn on **Settings → Remote → Let AI assistants control Kapto** and click **Save**. The assistant
can then list, add, pause, resume and remove downloads, start a queue, wait for downloads to finish, look a link up and
read a TV channel list: nothing more than `kapto-cli` can. When it adds a video it can choose the quality, or ask for
the sound only and what it is saved as (MP3, Opus, M4A, FLAC): "download this as MP3" or "get it in 720p" works.
For a picture it can choose the format: "save this picture as JPG".

- **Copy setup** puts the entry for your assistant's MCP settings on the clipboard. It runs `kapto-cli mcp`, which
  finds Kapto's key by itself.
- **Claude Code:** run `claude mcp add kapto -- "C:\Program Files\Kapto\kapto-cli.exe" mcp` once in a terminal.
- Assistants that connect over HTTP use the **Address** and **Key** shown there (`Authorization: Bearer <key>`).
- A folder an assistant names without a full path is made inside your download folder.
- Only this computer can connect, and requests from web pages are refused. **New key** makes the old one stop
  working; switching it off stops it at once.

### Programs made for aria2

Some browser extensions and programs hand their downloads to another download program, called aria2. They can hand them
to Kapto instead. Turn on **Settings → Remote → Accept downloads from aria2 tools**, click **Save**, and give your tool
the **Address** and the **Secret** shown there. It has to run on this computer. If your tool is a web page, such as
AriaNg, add the page's address under **Web pages allowed**. **New secret** makes the old one stop working.

---

# Part 10. Run things your way

## 53. Find any action

Press **Ctrl+K** anywhere in Kapto (or choose **⋯ → Find an action…**) and type what you want to do.

![Find an action: "pa" typed, with Pause for the selected download, Download a link, Several links and Pause all](images/palette.png)

1. Type a few letters: `pa` finds **Pause**, **Pause all** and anything else that matches.
2. The actions, grouped: first those for **the selected download** (the line at the bottom says which one it acts
   on), then adding downloads, everything else in the app, and every page of Settings. Use **↑** and **↓** and
   press **Enter**, or click one.

It is the quickest way to anything that lives deep in a menu: `queue`, `tags`, `speed`, `proxy`, `radio`.

## 54. Queues

A queue is a group of downloads with its own rules: how many run at once, how fast, on which days and at what
hours. Downloads go to the **Main queue** unless you say otherwise.

1. Choose **⋯ → Queues…** and click **Add…**.
2. Give it a **Name**, such as **Night**.
3. Set **Downloads at once** and, if you like, a **Speed limit** of its own (empty means no limit of its own).
4. **Days**: the days it may run. All are ticked at first; untick the ones you don't want.
5. Turn on **Only at set hours** and choose the **Hours**, for example 01:00 to 07:00. On Windows, **Wake the computer to
   start** wakes a sleeping PC when the hours begin, if Windows allows wake timers (in its Power options).
6. Click **Save**, then **Done**.

To put a download in a queue, right-click it, open **Queue** and pick one. While a download waits, the same menu
changes its place in line: **To the top**, **Up**, **Down** and **To the bottom**. A download waiting for its queue's
hours or days says when it will start. Torrents don't go into queues; how many run together is set in **Settings →
Torrents** (section 30).

When a queue's time is over, what is running waits for the next one and keeps what it has.

In **⋯ → Queues…**, **Edit…** changes a queue. **Remove** takes it away; its downloads go to the main queue.

## 55. Speed limits that change by themselves

On **Settings → Speed** (section 61) you can have Kapto slow down when it matters, and go full speed when it
doesn't:

- **Slower while I'm using the computer**: a lower limit while you are at the PC. Full speed again a minute after
  you leave it.
- **A different limit at set hours**: for example a lower one during the day. The hours can run past midnight.
- **Pause downloads on a metered connection**: on a phone hotspot, downloads wait, and carry on when you are back
  on your normal connection.

**A limit right now.** **⋯ → Speed limit** says what the limit is, and opens to change it: **Off**, a few speeds, and
**Custom…** to type one. It is also in the menu of the tray icon. **Off** lifts every limit, the ones above included,
until you choose a speed again.

One download can also have a limit of its own: right-click it and choose **Speed limit…**. For a torrent, it is under
**Torrent**, with a limit for each direction.

## 56. When downloads finish

Choose **⋯ → When downloads finish** and pick what happens once everything is done: **Do nothing**, **Close
Kapto**, **Sleep**, **Hibernate** or **Shut down**. The status strip shows your choice.

When the last download has finished or failed, a box counts down for a minute first: **Downloads finished. Shutting
down in 60 s.** **Cancel** stops it, and **Shut down now** doesn't wait. A new download that starts meanwhile calls it
off until that one is done too.

It happens once. Afterwards, and the next time Kapto starts, it is back to **Do nothing**.

## 57. Archives that unpack themselves

Turn on **Settings → Downloads → Unpack archives when they finish** (section 28). Zip, 7z and rar files, and
archives in several parts, are unpacked into a folder beside them as soon as they are done. A set with a part missing
waits for that part. Archives inside a finished torrent are unpacked too, and kept, so you can go on sharing them. A
torrent with more than ten archives is left as it is.

- **Then delete the archive** removes it, but only after everything in it was unpacked.
- **Passwords**: passwords to try, one per line. If none of them works, right-click the download and choose
  **Unpack…** to type it.

To unpack a single archive, without the switch: right-click the finished download and choose **Unpack**.

If you close Kapto in the middle, unpacking goes on at its next start.

## 58. More torrent tools

Right-click a torrent and open **Torrent** for these (section 22):

- **Why isn't it downloading?** checks the usual causes (nobody sharing it, a closed port, a tracker that doesn't
  answer, a limit you set) and gives a plain answer with the fix to try. **Look again** checks again.
- **First and last pieces first**: handy for previewing a video while it downloads.
- **Speed limit…**: download and upload limits for this torrent alone.
- **Add a web seed…**: an ordinary web address that has the same files. The torrent then also downloads from that
  server.
- **Complete from another torrent…**: a torrent nobody shares any more can sometimes be finished with another
  torrent that has the same files. Kapto takes the matching files from it.

**Tags…**, in the first menu, gives torrents (or any download) tags such as `#linux, #work`, then filter by them
(section 17).

On **Settings → Network** (section 63):

- **Use only this connection** ties torrents to one connection, such as your VPN. If it drops, torrents stop, and they
  start again when it is back. The status strip says so while it is on.
- **Block addresses on a list**: a blocklist (a web address of a `.p2p`, `.dat` or CIDR list) that keeps known bad
  addresses away.
- **Check** beside the port tells you whether other peers can reach you.

On **Settings → Torrents** (section 30), **Use Kapto** makes `.torrent` files and magnet links open in Kapto.

## 59. Keeping downloads safe

- **Every piece of a stream is checked** before it is saved, so a broken piece is fetched again instead of
  spoiling the video. A file whose site publishes a checksum is checked against it (section 7), and a Mega file
  is checked against its own fingerprint (section 49).
- **A file that isn't what its site promised** is not called finished: its row says that the checksum doesn't match.
  Download it again. If you know the file is right, **Keep it anyway** keeps it (section 19).
- **The internet mark.** Files Kapto downloads carry the same "from the internet" mark Windows gives to browser
  downloads, so Windows still warns before running them (**Settings → Privacy**, section 31).
- **A virus scan** of each finished download, if you turn it on (section 31).
- **The PC stays awake** while it downloads, and **downloads wait when the internet drops**, then carry on.
- **Crash protection**: each download runs on its own, so one bad file can't take Kapto down (section 33).

## 60. Kapto in your language

Kapto speaks English, Arabic, Persian, Urdu, Hindi, Indonesian, Turkish, Russian, Portuguese, Spanish, Japanese, and
Chinese (Simplified and Traditional).

At first it uses your PC's language, if it is one of these: **Same as the system**. To choose another, open **Settings →
System → Language** (section 33), pick it, and click **Save**. The change applies the next time Kapto starts.

In Arabic, Persian and Urdu the window reads right to left.

---

# Part 11. More settings

## 61. Speed settings

![Settings, Speed: downloads at once, connections, the speed limit, slower while you use the PC, limits by the hour and metered connections](images/settings-speed.png)

1. **Speed.**
2. **Downloads at once**: how many run together (3 at first). The rest wait in the queue and start by themselves. A
   live recording doesn't count.
3. **Connections per download**: how many parts a big file is downloaded in at once (8 at first, up to 32).
   Kapto uses fewer when a site allows fewer. With **Add connections while they help**, below it, Kapto finds the best
   number by itself.
4. **Limit the download speed**: **Off**, one of the speeds, or **Custom** to type one, for example `2 MB/s`. It
   applies to everything together, including torrents.
5. **Slower while I'm using the computer**; switched on, **Limit while in use** appears below it (section 55).
6. **A different limit at set hours**; switched on, the hours and **Limit then** appear below it (section 55).
7. **Pause downloads on a metered connection** (section 55).

**Limit how much is downloaded**, the last switch, is for a connection with a data limit. Say how many gigabytes, and
in how many hours: `10 GB` in `24 h`, for example. At the limit your downloads pause, and they carry on by themselves
once the time has rolled past.

Under **Advanced**, **Use accelerated downloading** can be faster for big videos, but shows progress in bigger steps.
It needs the program aria2 on your PC.

## 62. Recording settings

![Settings, Recording: where a live recording starts, when it stops, ad breaks, and splitting radio into songs](images/settings-recording.png)

1. **Recording.**
2. **Start recording**: **From now**, **From the start the stream keeps**, or **From minutes back** (with **Minutes
   back** below it). Not every stream keeps what came before; when one doesn't, the recording starts from now.
3. **Stop recording after**: a number of hours. **When the stream ends** means no limit. What was recorded is kept.
4. **Leave out ad breaks**: the ad breaks a stream marks are left out of the file, of recordings and of downloads.
5. **Split radio recordings into songs** (section 45).

## 63. Network settings

![Settings, Network: a proxy, the system's proxy, tying torrents to one connection, the port, the router and public trackers](images/settings-network.png)

1. **Network.**
2. **Use a proxy** sends your traffic through another computer. Choose **SOCKS5**, **SOCKS4** or **HTTP**, and more
   lines appear: its **Server** (address and port), the **Sign-in** if it needs one, and **Use it for every download
   too**. With that on, files, video pages and streams go through the proxy as well; off, only torrents do.
   **Don't use it for** lists addresses that skip the proxy.
3. **Otherwise use the system's proxy**: when no proxy is set here, Kapto uses the one your browser uses, if your PC
   has one. On at first.
4. **Use only this connection**: **Any (every connection)**, or one connection, such as your VPN, so torrents never use
   anything else (section 58).
5. **Incoming port**: the port other peers connect to. **Automatic** is fine unless you forward a port on your
   router; then click **Choose one** and type it. **Check** tells you whether peers can reach it. If another program
   uses your port, Kapto says so and uses another one meanwhile.
6. **Let the router open the port automatically** asks your router to let peers reach you.
7. **Add public trackers to find more peers**: Kapto adds a fresh list of public trackers to public torrents,
   never to private ones. Off in anonymous mode.

Under **Advanced**:

- **Encryption**: **Prefer encrypted (recommended)** hides the torrent protocol from internet providers that
  slow it down. **Require encrypted** talks only to encrypted peers: more private, but fewer peers. This is not
  anonymity.
- **Find peers without a tracker (DHT)** and **Find peers on the local network**: two more ways to find people who
  share a torrent. Both on at first.
- **Block addresses on a list**, with the **Blocklist** address below it (section 58).
