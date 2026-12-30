<p align="center"><img src="docs/icon.png" width="96" alt=""></p>
<h1 align="center">Astia Games</h1>
<p align="center">All your PC games in one place, wherever they came from.<br><a href="README.ar.md">اقرأها بالعربي</a></p>

![Home](docs/home-en.jpg)

## Get it

1. Download the `AstiaGames-Setup` file (not the Lab one) from [Releases](../../releases/latest).
2. Windows may show a blue "Windows protected your PC" box, because the app is free and has no paid certificate. If you downloaded it from this page, press **More info**, then **Run anyway**.
3. Open it. It takes your Windows language, looks for your games, and a short tour shows you around.

Windows 10 or 11, 64-bit. It needs Microsoft Edge WebView2, which most PCs already have. The installer tells you if it is missing.

To check your download, compare its SHA-256 with the one on the release page:

```
certutil -hashfile AstiaGames-Setup-12.4.exe SHA256
```

## Adding your games

Press **+** at the top of the app. It can look through your PC, watch a games folder, add a single game, or set up your emulators. Each way is explained step by step. Covers download by themselves, with no account or key.

![Adding games](docs/guide-en.jpg)

## What it does

![Library](docs/library-en.jpg)

**Your library.** Finds the games on your drives and brings covers, ratings, dates and descriptions. Filter by category, open a series on its own, show covers flat or as 3D cases. Works with games from any store or folder, and with emulators you already have.

**While you play.** A thin bar opens over the game with a shortcut or the controller. Record, keep the last minutes, take a photo, mute the game, hold Windows notices back, see performance numbers, or close the game.

**Your clips.** Trim them, then scan a code to send one to your phone.

**Looking after things.** Copies your saves after each session, finds duplicate games and old installers, moves games between drives, and installs mods and translations in a way you can undo.

**Achievements and play time.** Reads Steam and RetroAchievements achievements, and counts hours for every game you start from the app.

**On the TV.** A large interface for the controller and the sofa.

Languages: English, العربية, Français, Español, Deutsch, Português, Русский, Türkçe.

![A game](docs/game-en.jpg)

## Astia Games Lab

A second program for trying new things early. It works on a copy of your library, so your main one stays as it is. Get it with the `AstiaGamesLab-Setup` file on the same page. It has everything above, and also:

- Game booklets as PDFs you can page through
- A page for each console
- A desktop wallpaper made from your covers
- Steam news of the games you are playing
- Starting Lossless Scaling with a game
- Changing the screen's resolution and refresh rate from the bar, and freezing a game
- Leaving categories out, and filters for co-op games

Some of it may change or go away. Do not run both programs while playing, because they share shortcuts. Games with anti-cheat are never frozen, as far as the app can recognise them.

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

You can change them all in Settings. There is a full guide inside the app: **More**, then **Guide**.

## Privacy

- Your library, marks and clips stay on your PC, in `%APPDATA%\AstiaGames` and your Videos folder.
- No accounts, no ads and no usage tracking.
- To bring covers and details, the app sends game names or numbers to Steam, and in some cases to GOG, Microsoft's store catalogue, Wikidata, Wikipedia and libretro. SteamGridDB and RetroAchievements are used only if you add a key.
- Recording uses ffmpeg, downloaded once from GitHub when you ask for it.

## Good to know

- The app does not download games, emulators or ROMs.
- Frame counting needs a one-time Windows permission. Without it, the number stops at your screen's refresh rate.
- The bar cannot show over a few games that take the whole screen. Borderless or windowed mode fixes that.

## Something wrong?

Open an [issue](../../issues) and say your Windows version, the app version (Settings, Updates) and the game. If the app closed by itself, attach `%APPDATA%\AstiaGames\crash.log`. Do not attach `library.json`, since it can hold your keys.

## Support

Astia Games is free and nothing in it is locked. If you like it, you can leave a tip on [Ko-fi](https://ko-fi.com/soulastia).

## Credits

Built with the open work listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Game names, covers and logos belong to their owners. The games in these pictures are made up. Astia Games is not connected to Valve, Nintendo, Sony, Microsoft or any other company.
