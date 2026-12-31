<p align="center"><img src="docs/icon.png" width="96" alt=""></p>
<h1 align="center">Astia Games</h1>
<p align="center">All your PC games in one place, wherever they came from.<br><a href="README.ar.md">اقرأها بالعربي</a></p>

<p align="center"><a href="../../releases/latest"><b>Download</b></a> &nbsp;|&nbsp; <a href="docs/GUIDE.md"><b>How to use it</b></a> &nbsp;|&nbsp; <a href="../../releases">All versions</a></p>

![Home](docs/home-en.jpg)

## Which one do I want?

There are three separate programs. Each has its own icon, folder and settings, so you can have more than one.

| Program | For whom | File |
| --- | --- | --- |
| **Astia Games** | Everyone. Start here. | `AstiaGames-Setup`, in the [latest release](../../releases/latest) |
| **Astia Games Lab** | If you like new things early | `AstiaGamesLab-Setup`, in the [latest release](../../releases/latest) |
| **Astia Games Experimental** | If you want to try big ideas that may not work on every PC | `AstiaGamesExperimental-Setup`, marked "Pre-release" in [all versions](../../releases) |

Lab and Experimental take a copy of your library the first time, and leave the main one as it is.

## Get it

1. Download the `AstiaGames-Setup` file from [the latest release](../../releases/latest).
2. Windows may show a blue "Windows protected your PC" box, because the app is free and has no paid certificate. If you downloaded it from this page, press **More info**, then **Run anyway**.
3. Open it. It takes your Windows language, looks for your games, and a short tour shows you around.

Windows 10 or 11, 64-bit. It needs Microsoft Edge WebView2, which most PCs already have. The installer tells you if it is missing.

To check your download, compare its SHA-256 with the one on the release page:

```
certutil -hashfile AstiaGames-Setup-13.0.2.exe SHA256
```

## Adding your games

Press **+** at the top of the app. It can look through your PC, watch a games folder, add a single game, or set up your emulators. Each way is explained step by step. Covers download by themselves, with no account or key. The [guide](docs/GUIDE.md#add-your-games) has every step.

![Adding games](docs/guide-en.jpg)

## What it does

![Library](docs/library-en.jpg)

**Your library.** Finds the games on your drives and brings covers, ratings, dates and descriptions. Filter by category, open a series on its own, show covers flat or as 3D cases. Works with games from any store or folder, and with emulators.

**While you play.** A thin bar opens over the game with a shortcut or the controller. Record, keep the last minutes, take a photo, set how loud each program is, hold Windows notices back, see performance numbers, or close the game. Each game can remember its own sounds and shortcuts.

**Your clips.** Trim them, then scan a code to send one to your phone.

**Looking after things.** Copies your saves after each session, finds duplicate games and old installers, moves games between drives, and installs mods and translations in a way you can undo.

**When a game closes suddenly.** The app shows the likely reason and what you can do.

**Emulators.** Choose the console, get its emulator from the official site, and choose your games folder. The app can also update the emulator, and go back if you do not like the new one.

**Achievements and play time.** Reads Steam and RetroAchievements achievements, and counts hours for every game you start from the app.

**On the TV.** A large interface for the controller and the sofa, in four looks. The controller reaches every button, and writes with a keyboard on the screen.

![TV mode](docs/tv-en.jpg)

Languages: English, العربية, Français, Español, Deutsch, Português, Русский, Türkçe.

![A game](docs/game-en.jpg)

## Astia Games Lab

It has everything above, and also:

- Game booklets as PDFs you can page through
- A page for each console
- A desktop wallpaper made from your covers
- Steam news of the games you are playing
- Starting Lossless Scaling with a game
- Freezing a game from the bar
- Leaving categories out, and filters for co-op games

Some of it may change or go away. Games with anti-cheat are never frozen, as far as the app can recognise them.

## Astia Games Experimental

![The museum](docs/exp-museum-ps2-en.jpg)

The place for big ideas, in Arabic and English for now. Everything new is under **More**, then **Experimental**:

- A 3D museum of your consoles, with a room for each one
- The words on the screen translated into Arabic while you play
- Search your library in plain words, such as "a short horror game I have not played"
- Free games and sales, with the name of the shop on each
- Sets of mods you change between with one press
- Freeze a game, open another, and come back to the same moment
- Your phone as a second screen, and a friend who plays from their home

[How to use each of these](docs/GUIDE.md#astia-games-experimental)

Run only one of the three programs while playing, because they share shortcuts.

## Default shortcuts

| Keys | What they do |
| --- | --- |
| `Ctrl+Alt+O` | Open the bar over the game |
| `Ctrl+Alt+F9` | Start or stop recording |
| `Ctrl+Alt+R` | Keep the last minutes |
| `Ctrl+Alt+F10` | Take a photo |
| `Ctrl+Alt+F11` | Microphone on or off |
| `Ctrl+Alt+F7` | Performance numbers |
| `Ctrl+Alt+G` | Find a game and start it |

You can change them all in Settings.

| Controller | What it does |
| --- | --- |
| **View + Menu**, held half a second | Open the bar over the game |
| **A** / **B** | Choose / back |
| **X** / **Y** | Play / favourite |
| **LB RB** / **LT RT** | Change tabs / jump by letter |
| **Menu** | More |
| **Left stick**, pressed | Search |
| **Right stick**, pressed | Options |
| **View** | TV mode in and out |

These are the Xbox names. The app can show PlayStation or Nintendo names too, in Settings, Controller.

## How to use it

Read [the guide](docs/GUIDE.md), or open it inside the app: **More**, then **Guide**.

## Privacy

- Your library, marks and clips stay on your PC, in `%APPDATA%\AstiaGames` and your Videos folder. Lab and Experimental each have a folder beside it.
- No accounts, no ads and no usage tracking.
- To bring covers and details, the app sends game names or numbers to Steam, and in some cases to GOG, Microsoft's store catalogue, Wikidata, Wikipedia and libretro. SteamGridDB and RetroAchievements are used only if you add a key.
- Recording uses ffmpeg, downloaded once from GitHub when you ask for it. Emulators and their updates come from their official sites, also when you ask.
- Experimental goes to more places, for the features you use: the text of a translation goes to Google Translate, free games and prices come from GamerPower and CheapShark, and the assistant sends your question, and the picture if you allow it, to Google with your own Gemini key.

## Good to know

- The app does not download games, ROMs or BIOS files. Those come from you.
- Frame counting needs a one-time Windows permission. Without it, the number stops at your screen's refresh rate.
- The bar cannot show over a few games that take the whole screen. Borderless or windowed mode fixes that.

## Something wrong?

Open an [issue](../../issues) and say your Windows version, the app version (Settings, Updates) and the game. Everyone can read it, so write nothing private. If the app closed by itself, attach `%APPDATA%\AstiaGames\crash.log`. Do not attach `library.json`, since it can hold your keys.

## Support

Astia Games is free and nothing in it is locked. If you like it, you can leave a tip on [Ko-fi](https://ko-fi.com/soulastia).

## Credits

Built with the open work listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Game names, covers and logos belong to their owners. The games in these pictures are made up. Astia Games is not connected to Valve, Nintendo, Sony, Microsoft or any other company.
