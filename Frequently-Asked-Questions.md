# Arcade Platforms not scraping

Answer|
:-----
ArcadeItlia, the source used in most arcade platforms, has a local limit.

Possible Fixes|Download #1|Download #2
:-------------|:----------:|:----------:
Use VPN to bypass limit.
Import media from [ScraperUI](How-to-Use-Daijish%C5%8D#import-scraped-media).
Import pregenerated xml files|[Full xml](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/arcadefull.xml)|[Name only xml](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/arcadenamesonly.xml)

# Black Screen After Selecting Item

Answer|
:-----|
Make sure the selected players core is installed & (if needed) [BIOS are present](Players-and-File-Extensions).

Possible Fix|
:--|
RetroArch > Online Updater > Core Downloader

# Daijishou not scraping roms

Answer|
:-----|
Ensure your roms are using standard [No-Intro](https://no-intro.org/) or [Redump](http://redump.org/) naming schemes. Or that the name of the rom is clear enough for the scraper to pick something up.

Possible Fixes|Info
:----|:--
Use No-Intro & Redump romsets
Update scraper keywords.|Highlight game > Edit Item > Enter scraper Keyword field > Add to the list > Save and scrape
Enable Aggressive Scraping.|Settings > Library > Enable Aggressive Scraping
Import media from [ScraperUI](How-to-Use-Daijish%C5%8D#import-scraped-media). 

# Daijishou not finding roms

Answer|
:-----|
Check the [Players and File Extensions wiki](Players-and-File-Extensions) for supported file extensions

# Daijishou not finding Dreamcast gdi roms

Anser|
:----|
The .gdi file is most likely producing the same md5 hash as another .gdi file due to similar naming schemes between games.

Possible Fixes|Info
:-------------|:---
Convert game to .chd format|[CHDMan](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-2-Plus-Wiki/main/Extra/chdman.zip) or [namDHC](https://github.com/umageddon/namDHC)
Rename track1.bin and edit the .gdi files contents.

# No Controls After Loading N64 roms

Answer|
:-----|
The N64 RetroArch cores on Android have an issue pulling controllers when loaded from a frontend.

Possible Fixes|
:-------------|
RetroArch > Settings > Input > Polling Behavior (Restart Required) > Early > Save Configuration > Exit RetroArch

# Player not launching

Possible Fixes                 |Steps
:------------------------------|:-------
Update the emulator to latest version|
Update Platform                |Download > Select Platform(s) > Import
Update player am start argument|Settings > Library > Inspect Players > Select Player > Player am start argument > change {file.path} to {file.uri} or vice-versa > save


# RetroAchievements widget please login error

Answer|
:-----|
The [RetroAchievements website](https://retroachievements.org/) could be down, [RAWeb](https://github.com/RetroAchievements/RAWeb) was updated, you've entered the wrong login info, or your IP is blocking RetroAchievements website.

Possible Fixes
:------------|
Wait for the [RetroAchievements website](https://retroachievements.org/) servers to work.
Ensure you can login the [RetroAchievements website](https://retroachievements.org/) & the correct info was used on Daijishou.
If the above doesn't work and [RAWeb](https://github.com/RetroAchievements/RAWeb) was updated please wait for Daijishou to release an update.

# UniqueID List

* The uniqueId string in a platforms json file is tied to how Daijishou matches wallpapers packs.
* Alternative uniqueid's are for regional platforms not available in the official platform download list.

<details>
<summary>UniqueID List</summary>
<br>

|System|uniqueId|alternative
|:-----|:-------|:----------
|3DO|3do
|Amstrad CPC|cpc
|Arduboy|arduboy
|Atari 2600|atari2600
|Atari 5200|atari5200
|Atari 7800|atari7800
|Atari Lynx|lynx
|AtariJaguar|jaguar
|AtariST|atarist
|Atomisave|atomiswave
|Bandai WonderSwan|ws
|Bandai WonderSwan Color|wsc
|Cannonball Out Run Engine|cannonball
|Cave Story|cavestory
|Chip8|chip8
|ColecoVision|coleco
|Commodore 64|c64
|Commodore Amiga|amiga
|Commodore PET|pet
|Commodore PLUS/4|plus4
|CP System I|cps1
|CP System II|cps2
|CP System III|cps3
|DOOM Game Engine|doom
|DOS|dos
|EasyRPG|rpgmaker
|Fairchild Channel F|channelf
|Famicom Disk System|fds
|Final Burn Neo|fbneo
|FlashbackGameEngine|flashback
|Game & Watch|gw
|Intellivision|intellivision
|Java Me|j2me
|LowresNX|lowresnx
|M.A.M.E|mame
|Magnavox Odyssey 2|odyssey2
|Megaduck|megaduck
|Moonlight Game Streaming|moonlight
|MSX|msx
|NEC PC-88|pc88
|NEC PC-98|pc98
|NEC PC-FX|pcfx
|NEC TurboGrafx-16|tg16|pce
|NEC TurboGrafx-CD|tgcd|pccd
|Nintendo 3DS|3ds
|Nintendo 64|n64
|Nintendo DS|nds
|Nintendo GameBoy Advance|gba
|Nintendo GameBoy Color|gbc
|Nintendo GameBoy|gb
|Nintendo Gamecube|gc
|Nintendo Satellaview|satellaview
|Nintendo Switch|switch
|Nintendo Virtual Boy|virtualboy
|Nintendo Wii|wii
|Nintnedo Entertainment System|nes|famicom
|Nokia N-Gage|ngage
|Palm OS|palm
|Philips CD-i|cdi
|Philips Videopac+ G7400|g7400
|Pico-8|pico8
|Pokemon Mini|pokemini
|Quake 1|quake
|Quake 2|quake2
|ScummVM|scummvm
|Sega 32x|sega32x
|Sega CD|segacd|megacd
|Sega Dreamcast|dreamcast
|Sega Game Gear|gamegear
|Sega Genesis|genesis|megadrive
|Sega Genesis - MSU|genesismsu
|Sega Master System|master
|Sega Naomi|naomi
|Sega PICO|pico
|Sega Saturn|saturn
|SegaSG1000|sg1000
|Sharp X1|x1
|Sharp x68000|x68000
|SNK Neo Geo|neogeo
|SNK Neo Geo CD|neogeocd
|SNK Neo Geo Pocket|ngp
|SNK Neo Geo Pocket Color|ngpc
|Sony PlayStation|psx
|Sony PlayStation 2|ps2
|Sony PlayStation Portable|psp
|Sony PlayStation Portable Minis|pspminis
|Sony PlayStation Vita|vita
|Super Nintendo|snes|sfc
|Super Nintendo MSU-1|snesmsu1
|SuperGrafx|supergrafx
|TIC80|tic80
|Uzebox|uzebox
|Vectrex|vectrex
|Videos|videos
|WASM-4|wasm4
|Watara Supervision|supervision
|ZX Spectrum|zxspectrum
|ZX81|zx81

</details>

# YabaSanshiro 2 Pro not loading games

Answer|
:-----|
YabaSanshiro 2 Pro currently has issues loading `.bin/.cue` from frontends or adb session

Fix|
:--
Convert your games to `.chd` format