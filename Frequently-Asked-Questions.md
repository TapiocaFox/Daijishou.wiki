# Arcade Platforms not scraping

Answer|
:-----
ArcadeItlia, the source used in most arcade platforms, has a local limit.

Possible Fixes|
:----|
Use VPN to bypass limit.
Import media from [ScraperUI](How-to-Use-Daijish%C5%8D#import-scraped-media).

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
If the above doesn't work and [RAWeb](https://github.com/RetroAchievements/RAWeb) was updated please wait for Daijishou to released an update.