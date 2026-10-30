# Player List

* This list might be incomplete
* Player = Emulator
* `lr` = RetroArch core
* Some BIOS are optional but are generally recommended to be used with the Player
* For [Start Arguments](https://github.com/TapiocaFox/Daijishou/wiki/Start-Arguments)

## RetroArch

* Play Store build(s) don't work with Daijishou

Name              |Download|Nightly|
:-----------------|:-------|:------|
RetroArch         |[Stable](https://buildbot.libretro.com/stable/1.22.2/android/RetroArch.apk)|[Nightly](https://buildbot.libretro.com/nightly/android/RetroArch.apk)|
RetroArch Aarch64 |[Stable](https://buildbot.libretro.com/stable/1.22.2/android/RetroArch_aarch64.apk)|[Nightly](https://buildbot.libretro.com/nightly/android/RetroArch_aarch64.apk)
RetroArch 32bit   |[Stable](https://buildbot.libretro.com/stable/1.22.2/android/RetroArch_ra32.apk)|[Nightly](https://buildbot.libretro.com/nightly/android/RetroArch_ra32.apk)

RetroArch BIOS Folder|
:--------------------|
RetroArch\system\

* Various RetroArch cores require extra folders. Any folder mentioned below in this wiki would need to be created inside the RetroArch BIOS folder.

## 3DO Interactive Multiplayer

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Opera-lr |✅           |RetroArch Core|.bin/.cue, .chd, .iso|✅

<details>
<summary>3DO BIOS Information</summary>
<br>

Name                      |md5 hash                        |
:-------------------------|:-------------------------------|
3do_arcade_saot.bin       |8970FC987AB89A7F64DA9F8A8C4333FF
goldstar.bin              |8639FD5E549BD6238CFEE79E3E749114
panafz1-kanji.bin         |B8DC97F778A6245C58E064B0312E8281
panafz1.bin               |F47264DD47FE30F73AB3C010015C155B
panafz10-norsa.bin        |1477BDA80DC33731A65468C1F5BCBEE9
panafz10.bin              |51F2F43AE2F3508A14D9F56597E2D3CE
panafz10e-anvil-norsa.bin |CF11BBB5A16D7AF9875CCA9DE9A15E09
panafz10e-anvil.bin       |A48E6746BD7EDEC0F40CFF078F0BB19F
panafz10ja-anvil-kanji.bin|428577250F43EDC902EA239C50D2240D
panafz1j-kanji.bin        |C23FB5D5E6BB1C240D02CF968972BE37
panafz1j-norsa.bin        |F6C71DE7470D16ABE4F71B1444883DC8
panafz1j.bin              |A496CFDDED3DA562759BE3561317B605
sanyotry.bin              |35FA1A1EBAAEEA286DC5CD15487C13EA

</details>

## Acorn Computers BBC Micro

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
B2-lr     |❌           |RetroArch Core|.ssd, .dsd|❌

## Amstrad CPC

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
Crocods-lr|❌           |RetroArch Core|.dsk, .kcr, .sna|❌
Caprice32-lr|❌         |RetroArch Core|.cdt, .cpr, .dsk, .m3u, .sna, .tap, .voc, .zip|✅

## Apple II

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
MESS-lr   |✅          |RetroArch Core|.cmd          |❌

<details>
<summary>Apple II BIOS</summary>
<br>

* BIOS are placed in the same folder as the ro

BIOS|
:---|
apple2.zip
apple2p.zip
apple2e.zip
apple2ee.zip
apple2c.zip
apple2cp.zip
apple2gs.zip

</details>

<details>
<summary>Apple II MESS Setup</summary>
<br>

Requirements|Info/Folders
:-----------|:---
MESS|RetroArch Core
MAME|RetroArch Core
MAME Support Romset|
[MAME hash xml](https://github.com/mamedev/mame/tree/master/hash)|RetroArch/system/mame/hash/*.xml

* Place your MAME AppleII roms into the folder based off the name of the hash xml file

XML|Folder Example
:--|:-------------
apple2_cass.xml            |roms/apple2_cass/*.zip
apple2_flop_clcracked.xml  |roms/apple2_flop_clcracked/*.zip
apple2_flop_misc.xml       |roms/apple2_flop_misc/*.zip
apple2_flop_orig.xml       |roms/apple2_flop_orig/*.zip
apple2gs_flop_clcracked.xml|roms/apple2gs_flop_clcracked/*.zip
apple2gs_flop_misc.xml     |roms/apple2gs_flop_misc/*.zip
apple2gs_flop_orig.xml     |roms/apple2gs_flop_orig/*.zip

* Place the XML file in the `RetroArch/system/mame/hash/` folder
* Create .cmd files with the following details

```
systemshortname gamename -option
```

Example:

```
apple2ee pop -gameio joy
```

* Place *.cmd files in the same folder as the rom

Example folder:

```
roms/apple2_flop_orig/pop.zip
roms/apple2_flop_orig/pop.cmd
```

* Cheat Sheet

System/Option|Info
:------------|:---
apple2  |Apple II
apple2p |Apple II Plus
apple2e |Apple IIe
apple2ee|Apple IIe (Enhanced)
apple2c |Apple IIc
apple2cp|Apple IIc Plus
apple2gs|Apple IIGS
-gameio joy|Apple II analog joysticks
-gameio compeyes|Digital Vision ComputerEyes
-gameio paddles|Apple II paddles

</details>

## Arcade (MAME)

Player             |BIOS Required|Download      |File Extension|Romset|RetroAchievements
:------------------|:------------|:-------------|:-------------|:-----|:----------------|
MAME4droid         |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.seleuco.mame4droid)|.zip, .7z|0.139|❌
MAME4droid 2024    |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.seleuco.mame4d2024)|.zip, .7z|0.283|❌
MAME-lr            |✅           |RetroArch Core|.zip, .7z|0.284|❌
MAME 2000-lr       |✅           |RetroArch Core|.zip, .7z|0.37b5|❌
MAME 2003-lr       |✅           |RetroArch Core|.zip, .7z|0.78|❌
MAME 2003 Midway-lr|✅           |RetroArch Core|.zip, .7z|0.78|❌
MAME 2003 Plus-lr  |✅           |RetroArch Core|.zip, .7z|MAME 2003 Plus/0.78|❌
MAME 2010-lr       |✅           |RetroArch Core|.zip, .7z|0.139|❌

## Arcade (FinalBurn Neo)

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
FBNeo-lr  |✅           |RetroArch Core|.zip, .7z|✅

<details>
<summary>FBNEO BIOS Information</summary>
<br>

BIOS Folder                       |BIOS Name          
:----------------------           |:------------ 
RetroArch\system\fbneo\           |bubsys.zip    
RetroArch\system\fbneo\           |cchip.zip     
RetroArch\system\fbneo\           |channelf.zip  
RetroArch\system\fbneo\           |coleco.zip    
RetroArch\system\fbneo\           |decocass.zip  
RetroArch\system\fbneo\           |fdsbios.zip   
RetroArch\system\fbneo\           |isgsm.zip     
RetroArch\system\fbneo\           |midssio.zip   
RetroArch\system\fbneo\           |msx.zip       
RetroArch\system\fbneo\           |namcoc69.zip  
RetroArch\system\fbneo\           |namcoc70.zip  
RetroArch\system\fbneo\           |namcoc75.zip  
RetroArch\system\fbneo\           |neocdz.zip    
RetroArch\system\fbneo\           |neogeo.zip    
RetroArch\system\fbneo\           |ngp.zip       
RetroArch\system\fbneo\           |nmk004.zip    
RetroArch\system\fbneo\           |pgm.zip       
RetroArch\system\fbneo\           |skns.zip      
RetroArch\system\fbneo\           |spec128.zip   
RetroArch\system\fbneo\           |spec1282a.zip 
RetroArch\system\fbneo\           |spectrum.zip  
RetroArch\system\fbneo\           |ym2608.zip    
RetroArch\system\fbneo\samples\   |Samples folder
RetroArch\system\fbneo\hiscore.dat|Hiscores

</details>

## Arcade (Namco 246/256)

Player       |BIOS Required|Download      |File Extension|RetroAchievements
:------------|:------------|:-------------|:-------------|:----------------|
ARMSX2       |✅             |[Website](https://armsx2.net/)|[Github](https://github.com/ARMSX2/ARMSX2)|.iso, .chd, .bin|✅

<details>
<summary>How-to add metadata to Namco 246/256 platform</summary>
<br>

* [Download .xml file](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/namco246256.xml) (Right-Click > Save Link as)
* [Import .xml within the Namco 246/256 platform](https://github.com/TapiocaFox/Daijishou/wiki/How-to-Use-Daijish%C5%8D#import-metadata)

</details>

## Arcadia 2001

Player       |BIOS Required|Download      |File Extension|RetroAchievements
:------------|:------------|:-------------|:-------------|:----------------|
DroidArcadia |❌          |[Download](https://amigan.1emu.net/releases/#amiarcadia)|.zip|❌
MESS-lr      |❌          |RetroArch Core|.cmd|❌

## Atari 2600

Player       |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------|:------------|:-------------|:-----|:-------------|:----------------|
2600.emu     |❓            |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.A2600Emu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.a26, .bin|❌
Ataroid      |❓            |N/A||.a26, .bin|❌
Omnidroid    |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.a26, .bin, .zip, .7z|❌
Stella-lr    |❌           |RetroArch Core||.a26, .bin, .zip, .7z|✅
stella2014-lr|❌           |RetroArch Core||.a26, .bin, .zip, .7z|❓
tia-lr       |❌           |RetroArch Core||.a26, .bin, .zip, .7z|❓

## Atari 5200

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Atari800-lr|✅           |RetroArch Core|.a52, .atr, .atx, .bin, .car, .cas, .cdm, .com, .rom, .xex, .xfd, .zip|❌
A5200-lr   |✅           |RetroArch Core|.a52, .bin, .zip|❌


<details>
<summary>ATARI5200 BIOS Information</summary>
<br>

Name    |md5 hash                        |
:-------|:-------------------------------|
5200.rom|281F20EA4320404EC820FB7EC0693B38

</details>

## Atari 7800

Player      |BIOS Required|Download      |File Extension|RetroAchievements
:-----------|:------------|:-------------|:-------------|:----------------|
Omnidroid    |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)|.a78, .bin, .zip, .7z|❌
Prosystem-lr|❌           |RetroArch Core|.a78, .bin, .zip, .7z|✅

<details>
<summary>ATARI7800 BIOS Information</summary>
<br>

Name             |md5 hash                        |
:----------------|:-------------------------------|
7800 BIOS (U).rom|0763F1FFB006DDBE32E52D497EE848AE

</details>

## Atari Jaguar

Player           |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:----------------|:------------|:-------------|:-----|:-------------|:----------------|
IrataJaguar      |❓            |[Official](http://www.arts-union.ru/node/23)||.j64, .jag, .rom, .abs, .cof, .bin, .prg, .zip, .7z|❌
Virtual Jaguar-lr|❌           |RetroArch Core||.j64, .jag, .rom, .abs, .cof, .bin, .prg, .zip, .7z|✅

## Atari Lynx

Player          |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------|:------------|:-------------|:-----|:-------------|:----------------|
Lynx.emu        |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.LynxEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.lnx, .o, .zip, .7z|❌
Omnidroid    |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.lnx, .o, .zip, .7z|❌
Mednafen Lynx-lr|✅           |RetroArch Core||.lnx, .o, .zip, .7z|✅
Handy-lr        |❌           |RetroArch Core||.lnx, .o, .zip, .7z|✅
Gear Lynx       |✅           |RetroArch Core||.lnx, .o, .zip, .7z|✅

<details>
<summary>LYNX BIOS Information</summary>
<br>

Name        |md5 hash                        |
:-----------|:-------------------------------|
lynxboot.img|FCD403DB69F54290B51035D82F835E7B

</details>

## Atari ST

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Hatari-lr|✅           |RetroArch Core|.dim, .ipf, .m3u, .msa, .st, .stx, .zip|❌
HatariB-lr|✅           |RetroArch Core|.dim, .ipf, .m3u, .msa, .st, .stx, .zip|❌

<details>
<summary>ATARIST BIOS Information</summary>
<br>

Name   |md5 hash                        |
:------|:-------------------------------|
tos.img|C1C57CE48E8EE4135885CEE9E63A68A2

</details>

## Bandai WonderSwan

Player   |BIOS Required|Download|Mirror|File Extension|RetroAchievements
:--------|:------------|:-------|:-----|:-------------|:----------------|
Swan.emu        |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.SwanEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.ws, .zip, .7z|❌
Omnidroid       |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.ws, .zip, .7z|❌
Beetle Cygne-lr |❌           |RetroArch Core||.ws, .zip, .7z|✅

## Bandai WonderSwan Color

Player   |BIOS Required|Download|Mirror|File Extension|RetroAchievements
:--------|:------------|:-------|:-----|:-------------|:----------------|
Swan.emu        |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.SwanEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.wsc, .zip, .7z|❌
Omnidroid       |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.wsc, .zip, .7z|❌
Beetle Cygne-lr |❌           |RetroArch Core||.wsc, .zip, .7z|✅

## Book Reader

Player   |Download|Mirror|File Extension|
:--------|:-------|:-----|:--------------|
Book Reader|[Gitlab](https://gitlab.com/axet/android-book-reader/-/releases)||azw, azw3, cbz, cbr, djvu, doc, docx, epub, epub3, fb2, html, mobi, opds, pdf, rtf, and txt
KOReader|[Github](https://github.com/koreader/koreader/releases)||azw, azw3, cbz, cbr, djvu, doc, docx, epub, epub3, fb2, html, mobi, opds, pdf, rtf, and txt
Librera Reader|[Google Play](https://play.google.com/store/apps/details?id=com.foobnix.pdf.reader)||azw, azw3, cbz, cbr, djvu, doc, docx, epub, epub3, fb2, html, mobi, opds, pdf, rtf, and txt
Librera Reader Pro|[Github](https://github.com/foobnix/LibreraReader/releases)||azw, azw3, cbz, cbr, djvu, doc, docx, epub, epub3, fb2, html, mobi, opds, pdf, rtf, and txt
ReadEra|[Google Play](https://play.google.com/store/apps/details?id=org.readera)||azw, azw3, cbz, cbr, djvu, doc, docx, epub, epub3, fb2, html, mobi, opds, pdf, rtf, and txt

## Cannonball OutRun Engine

Player          |BIOS Required|Download      |File Extension|RetroAchievements
:---------------|:------------|:-------------|:-------------|:----------------|
Cannonball-lr   |✅           |RetroArch Core|.game, .88|❌

<details>
<summary>Cannonball Required Files Information</summary>
<br>

* [Libretro Doc](https://docs.libretro.com/library/cannonball/)

</details>

## Capcom Play System 1/2/3

Player   |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:--------|:------------|:-------------|:-----|:-------------|:----------------|
Neo.emu  |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NeoEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.zip, .7z|❌
FBNeo-lr |❌           |RetroArch Core||.zip, .7z|✅

## Cave Story Game Engine

Player        |BIOS Required|Download      |File Extension|RetroAchievements
:-------------|:------------|:-------------|:-------------|:----------------|
NXEngine-lr   |✅           |RetroArch Core|.exe|❌

<details>
<summary>Cave Story Required Files Information</summary>
<br>

* [Libretro Doc](https://docs.libretro.com/library/nxengine/)

</details>

## Chip-8

Player        |BIOS Required|Download      |File Extension|RetroAchievements
:-------------|:------------|:-------------|:-------------|:----------------|
Jaxe-lr       |❌           |RetroArch Core|.ch8, .zip|❌

## ColecoVision

Player       |BIOS Required|Download      |File Extension|RetroAchievements
:------------|:------------|:-------------|:-------------|:----------------|
Bluemsx-lr   |✅           |RetroArch Core|.cas, .col, .dsk, .m3u, .mx1, .mx2, .ri, .rom, .sc, .sg, .zip, .7z|✅
Gearcoleco-lr|✅           |RetroArch Core|.col, .cv, .bin, .rom, .zip|✅

<details>
<summary>COLECO BIOS Information</summary>
<br>

Name            |md5 hash                        |Notes
:---------------|:-------------------------------|:----
colecovision.rom|2C66F5911E5B42B8EBE113403548EEE7|
Machines\       |--------------------------------|From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)
Databases\      |--------------------------------|From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)

</details>

## Commodore 64

Player       |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------|:------------|:-------------|:-----|:-------------|:----------------|
C64.emu      |❓            |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.C64Emu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .crt, .d64, .d6z, .d71, .d7z, .d80, .d81, .d82, .d8z, .g41, .g4z, .g64, .g6z, .gz, .lnx, .p00, .prg, .t64, .tap, .x64, .x6z, .zip|❌
Frodo-lr     |❌           |RetroArch Core||.d64, .lnx, .p00, .t64, .x64, .zip|❌
x64sdl-lr    |❓           |RetroArch Core||.bin, .crt, .d64, .d6z, .d71, .d7z, .d80, .d81, .d82, .d8z, .g41, .g4z, .g64, .g6z, .gz, .p00, .prg, .t64, .tap, .x64, .x6z, .zip|❌
Vice x64-lr  |✅           |RetroArch Core||.bin, .cmd, .crt, .d2m, .d4m, .d64, .d6z, .d71, .d7z, .d80, .d81, .d82, .d8z, .g41, .g4z, .g64, .g6z, .gz, .m3u, .nbz, .nib, .p00, .prg, .t64, .tap, .vfl, .vsf, .x64, .x6z, .zip|❌
Vice x64sc-lr|✅           |RetroArch Core||.bin, .cmd, .crt, .d2m, .d4m, .d64, .d6z, .d71, .d7z, .d80, .d81, .d82, .d8z, .g41, .g4z, .g64, .g6z, .gz, .m3u, .nbz, .nib, .p00, .prg, .t64, .tap, .vfl, .vsf, .x64, .x6z, .zip|❌

<details>
<summary>C64 BIOS Information</summary>
<br>

Name                        |md5 hash                        |RetroArch/system/
:---------------------------|:-------------------------------|:---------------
JiffyDOS_C64.bin            |BE09394F0576CF81FA8BACF634DAF9A2|vice/
JiffyDOS_1541-II.bin        |1B1E985EA5325A1F46EB7FD9681707BF|vice/
JiffyDOS_1571_repl310654.bin|41C6CC528E9515FFD0ED9B180F8467C0|vice/
JiffyDOS_1581.bin           |20B6885C6DC2D42C38754A365B043D71|vice/
scpu-dos-1.4.bin            |CDA2FCD2E1F0412029383E51DD472095|vice/SCPU64/
scpu-dos-2.04.bin           |B2869F8678B8B274227F35AAD26BA509|vice/SCPU64/

</details>

## Commodore Amiga

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Puae-lr    |✅           |RetroArch Core|.7z, .adf, .adz, .ccd, .chd, .cue, .dms, .fdi, .hdf, .hdz, .info, .ipf, .iso, .lha, .m3u, .mds, .nrg, .rp9, .slave, .uae, .zip|❌
Puae2021-lr|✅           |RetroArch Core|.7z, .adf, .adz, .ccd, .chd, .cue, .dms, .fdi, .hdf, .hdz, .info, .ipf, .iso, .lha, .m3u, .mds, .nrg, .rp9, .slave, .uae, .zip|❌

<details>
<summary>AMIGA BIOS Information</summary>
<br>

Name              |Alt Name                  |md5 hash                        |
:-----------------|:-------------------------|:-------------------------------|
kick33180.A500    |amiga-os-120.rom          |85AD74194E87C08904327DE1A9443B7A
kick34005.A500    |amiga-os-130.rom          |82A21C1890CAE844B3DF741F2762D48D
kick37175.A500    |amiga-os-204.rom          |DC10D7BDD1B6F450773DFB558477C230
kick37350.A600    |amiga-os-205-a600.rom     |465646C9B6729F77EEA5314D1F057951
kick40063.A600    |amiga-os-310-a600.rom     |E40A5DFB3D017BA8779FABA30CBD1C8E
kick39106.A1200   |amiga-os-300-a1200.rom    |B7CC148386AA631136F510CD29E42FC3
kick40068.A1200   |amiga-os-310-a1200.rom    |646773759326FBAC3B2311FD8C8793EE
kick39106.A4000   |amiga-os-300-a4000.rom    |9B8BDD5A3FD32C2A5A6F5B1AEFC799A5
kick40068.A4000   |amiga-os-310-a4000.rom    |9BDEDDE6A4F33555B4A270C8CA53297D
kick34005.CDTV    |amiga-os-130-cdtv-ext.rom |89DA1838A24460E4B93F4F0C5D92D48D
kick40060.CD32    |amiga-os-310-cd32.rom     |5F8924D013DD57A89CF349F4CDEDC6B1
kick40060.CD32.ext|amiga-os-310-cd32-ext.rom |BB72565701B1B6FAECE07D68EA5DA639
kick40060.CD32    |                          |F2F241BF094168CFB9E7805DC2856433

</details>

## DOS

Player             |BIOS Required|Download      |File Extension|RetroAchievements
:------------------|:------------|:-------------|:-------------|:----------------|
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)|.bat, .com, .conf, .exe, .iso|❌
Dosbox Core-lr     |❌           |RetroArch Core|.bat, .com, .conf, .cue, .exe, .iso|❌
Dosbox Pure-lr     |❌           |RetroArch Core|.bat, .com, .cue, .dosz, .exe, .ima, .img, .ins, .iso, .m3u, .m3u8, .vhd, .zip|❌
Dosbox SVN-lr      |❌           |RetroArch Core|.bat, .com, .conf, .cue, .exe, .iso|❌

## DOOM Game Engine

Player             |BIOS Required|Download      |File Extension|RetroAchievements
:------------------|:------------|:-------------|:-------------|:----------------|
PRBoom-lr          |✅           |RetroArch Core|.iwad, .pwad, .wad, .zip|❌
Boom3-lr           |✅           |RetroArch Core|.pk4|❌
UZDoom-lr          |✅           |RetroArch Core|.iwad, .pwad, .wad, .zip|❌


<details>
<summary>DOOM Required Files Information</summary>
<br>

* [Libretro Doc](https://docs.libretro.com/library/prboom/)

</details>

<details>
<summary>DOOM 3 Required Files Information</summary>
<br>

* [Libretro Doc](https://docs.libretro.com/library/prboom/)

</details>

## Fairchild ChannelF

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
FreeChaF-lr|✅           |RetroArch Core|.chf, .bin, .zip|✅

<details>
<summary>CHANNELF BIOS Information</summary>
<br>

Name        |md5 hash                        |
:----------|:-------------------------------|
sl31253.bin|AC9804D4C0E9D07E33472E3726ED15C3
sl31254.bin|DA98F4BB3242AB80D76629021BB27585
sl90025.bin|95D339631D867C8F1D15A5F2EC26069D

</details>

## GCE Vectrex

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Vecx-lr    |❌           |RetroArch Core|.bin, .vec, .zip, .7z|✅

## idTech4++

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
idTech4A++|❌           |[Github](https://github.com/glKarin/com.n0n3m4.diii4a/)|.idtech|❌|

<details>
<summary>How to add games to idTech4A++ platform</summary>
<br>

1. Download pregenreted .idtech files [here](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/idtech4a.zip)
2. Unzip & sync folder with platform
3. Launch game

> Example Doom 3.idtech4: 

```
# Daijishou Player Template
[idtech] doom3
...
```

</details>

## Intellivision

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
FreeIntv-lr|✅           |RetroArch Core|.bin, .int, .rom, .zip|✅

<details>
<summary>INTELLIVISION BIOS Information</summary>
<br>

Name    |md5 hash                        |
:-------|:-------------------------------|
exec.bin|62E761035CB657903761800F4437B8AF
grom.bin|0CD5946C6473E42E8E4C2137785E427F

</details>

## Interton VC4000

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
DroidArcadia|❌        |[Download](https://amigan.1emu.net/releases/#amiarcadia)|.zip|❌
MESS-lr   |❌          |RetroArch Core|.cmd          |❌

<details>
<summary>VC4000 MESS Setup</summary>
<br>

Requirements|Info/Folders
:-----------|:---
MESS|RetroArch Core
MAME|RetroArch Core
MAME Support Romset|
[MAME hash xml](https://github.com/mamedev/mame/tree/master/hash)|RetroArch/system/mame/hash/*.xml

* Place your MAME vc4000 roms into the folder based off the name of the hash xml file

XML|Folder Example
:--|:-------------
vc4000|roms/vc4000/*.zip

* Place the XML file in the `RetroArch/system/mame/hash/` folder
* Create .cmd files with the following details

```
vc4000 gamename
```

Example:

```
vc4000 chess
```

* Place *.cmd files in the same folder as the rom

Example folder:

```
roms/vc4000/chess.zip
roms/vc4000/chess.cmd
```

</details>

## Java Me

Player        |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-------------|:------------|:-------------|:-----|:-------------|:----------------|
J2ME Loader   |❌            |[Google Play](https://play.google.com/store/apps/details?id=ru.playsoftware.j2meloader)|[Github](https://github.com/nikita36078/J2ME-Loader/releases)|.java, .jar|❌
JL-Mod        |❌           |[Github](https://github.com/woesss/JL-Mod/releases)||.java, .jar|❌
SquirrelJME-lr|✅           |RetroArch Core||.jad, .jam, .jar, .kjx, .sqc|✅

<details>
<summary>J2ME BIOS Information</summary>
<br>

Name           |md5 hash|
:--------------|:-------|
squirreljme.sqc|

</details>

## LowRes NX

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Lowresnx-lr|❌           |RetroArch Core|.nx, .zip|❌

## Magnavox Odyssey 2

Player |BIOS Required|Download      |File Extension|RetroAchievements
:------|:------------|:-------------|:-------------|:----------------|
O2EM-lr|✅           |RetroArch Core|.bin, .zip, .7z|✅

<details>
<summary>G7400 BIOS Information</summary>
<br>

Name     |md5 hash                        |
:--------|:-------------------------------|
c52.bin  |F1071CDB0B6B10DDE94D3BC8A6146387
g7400.bin|C500FF71236068E0DC0D0603D265AE76
jopac.bin|279008E4A0DB2DC5F1C048853B033828
o2rom.bin|562D5EBF9E030A40D6FABFC2F33139FD

</details>

## Mega Duck

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Sameduck-lr|❌           |RetroArch Core|.bin, .zip|✅

## MSX

Player    |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------|:------------|:-------------|:-----|:-------------|:----------------|
MSX.emu   |❓            |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.MsxEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.cas, .col, .dsk, .fdi, .m3u, .mx1, .mx2, .ri, .rom, .sc, .sg|❌
Fmsx-lr   |✅           |RetroArch Core||.cas, .dsk, .fdi, .m3u, .mx1, .mx2, .rom, .zip, .7z|✅
Bluemsx-lr|✅           |RetroArch Core||.cas, .col, .dsk, .m3u, .mx1, .mx2, .ri, .rom, .sc, .sg, .zip, .7z|✅

<details>
<summary>MSX BIOS Information</summary>
<br>

Name            |md5 hash                        |Notes
:---------------|:-------------------------------|:----
MSX.ROM         |364A1A579FE5CB8DBA54519BCFCDAC0D|
MSX2.ROM        |EC3A01C91F24FBDDCBCAB0AD301BC9EF|
MSX2EXT.ROM     |2183C2AFF17CF4297BDB496DE78C2E8A|
MSX2P.ROM       |847CC025FFAE665487940FF2639540E5|
MSX2PEXT.ROM    |7C8243C71D8F143B2531F01AFA6A05DC|
DISK.ROM        |80DCD1AD1A4CF65D64B7BA10504E8190|
FMPAC.ROM       |6F69CC8B5ED761B03AFD78000DFB0E19|
MSXDOS2.ROM     |6418D091CD6907BBCF940324339E43BB|
PAINTER.ROM     |403CDEA1CBD2BB24FAE506941F8F655E|
KANJI.ROM       |FEBE8782B466D7C3B16DE6D104826B34|
Machines\       |--------------------------------|From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)
Databases\      |--------------------------------|From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)

</details>

## Microsoft Xbox

Player                |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-----|:-------------|:----------------|
X1 Box|✅|[Google Play](https://play.google.com/store/apps/details?id=com.izzy2lost.x1box)|[GitHub](https://github.com/izzy2lost/xemu/releases)|.iso, .xiso|❌
hakuX|✅|[GitHub](https://github.com/rfandango/hakuX/releases)||.iso, .xiso|❌
Xenra|✅|[GitHub](https://github.com/Yebot32/xenra/releases)||.iso, .xiso|❌

<details>
<summary>Xbox BIOS Information</summary>
<br>

* Harddrive, Boot ROM, and 1x BIOS is needed

Name|Information
:---|:----------
xbox_hdd.qcow2|Harddrive
mcpx_1.0.bin|Boot ROM
complex_4627.bin|BIOS
complex_4627_v1.03.bin|BIOS
xbox-3944|BIOS
xbox-4034|BIOS
xbox-4817|BIOS
xbox-5101|BIOS
xbox-5530|BIOS
xbox-5713|BIOS
xbox-5838|BIOS

</details>

## Microsoft Xbox 360

Player                |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-----|:-------------|:----------------|
axbox360e|❌|[Google Play](https://play.google.com/store/apps/details?id=aenu.ax360e)|N/A|.iso, .xbla|❌
axbox360e Free|❌|[Google Play](https://play.google.com/store/apps/details?id=aenu.ax360e.free)|N/A|.iso, .xbla|❌
X360 Mobile|❌|[GitHub](https://github.com/Ashnar2602/X360-Mobile---OFFICIAL)|N/A|.iso, .xiso|❌
XenDroid|❌|[GitHub](https://github.com/rfandango/XenDroid)|N/A|.iso|❌
Xenra|❌|[GitHub](https://github.com/Yebot32/xenra/releases)||.iso|❌
Xenia Edge-lr|❌|RetroArch Core||.iso, m3u, .xex, .zar, .xcp|❌

<details>
<summary>How to add XBLA games to Xbox 360 platform</summary>
<br>

1. Simply add the file extension `.xbla` to the XBLA game

> Example:

```
DA78E477AA5E31A7D01AE8F84109FD4BF89E49E8 > Banjo Kazooie.xbla
```

</details>


## Moonlight Game Streaming

Player                |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-----|:-------------|:----------------|
Artemis|❌|[Github](https://github.com/ClassicOldSong/moonlight-android/releases)|N/A|.art|❌
Moonlight|❌|[Github](https://github.com/moonlight-stream/moonlight-android/releases)|[Google Play](https://play.google.com/store/apps/details?id=com.limelight)|.moonlight|❌

<details>
<summary>How to add Artemis games/programs to Moonlight platform</summary
<br>

1. Install & Sync Artemis (Android) and Apollo (Client) normally
2. Open Artemis > Select Device > Tap and hold onto game/program > Export to Frontend > Save into prefered folder
3. Sync said folder within Daijishou

</details>

<details>
<summary>How to add Moonlight games/programs to Moonlight platform</summary>
<br>

1. Install and sync Moonlight wih device
2. Follow `Moonlight: UUID dropdown`
3. Follow `Moonlight: Creating moonlight files` or `Moonlight File Generator Python Script`

</details>

<details>
<summary>Moonlight: UUID</summary>
<br>

* Open Moonlight > Long press the computer and copy they computers `UUID` (Example: `111111-1111-1111-1111111`)
* Open Daijishou > Settings > Library > Inspect Players > moonlight
* Replace the `UUIDHERE` with your UUID
* DO NOT SHARE YOUR UUID
* Save player

</details>

<details>
<summary>Moonlight: Creating moonlight files</summary>
<br>

* Open Moonlight > Select the computer > Long press the shortcut > Copy `ID` (Example: 999999)
* Create an empty text file with these details

```
# Daijishou Player Template
[moonlight_id] APPIDHERE
...
```

* Replace `APPIDHERE` with the Apps ID. 
* Example:

```
# Daijishou Player Template
[moonlight_id] 999999
...
```

* Save file as a `.moonlight` file (Example: `Steam.moonlight`)
</details>

<details>
<summary>Moonlight File Generator Python Script</summary>
<br>

* Created by Jetup13

Needed|Info
:-----|:----
[Moonlight (Portable)](https://github.com/moonlight-stream/moonlight-qt/releases)|
[Moonlight Android](https://play.google.com/store/apps/details?id=com.limelight)|
[Moonlight File Generator Script](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MoonlightFileGenerator.py)|Right Click > Download Link

Steps|Tips
:----|:----
Download Moonlight Portable|
Extract zip > launch Moonlight.exe > Link PC with device|
Install Moonlight on Android > Link PC|
Run MoonlightFileGenerator.py > Locate Moonlight.ini within Moonlight portable folder|*\Moonlight Game Streaming Project\Moonlight.ini|
Select "Create Daijishou Moonlight files"|
Copy the moonlight folder and files it generated near your Moonlight.ini folder to your device|
DO NOT IMPORT MOONLIGHT.JSON GENERATED FILE AS ITS NO LONGER NEED|
Add moonlight folder path to Moonlight platform|

</details>

## NEC TurboGrafx-16

Player                |BIOS Required|Download      |File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-------------|:----------------|
PCE.Emu               |✅           |[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.pce, .zip, .7z|❌
Omnidroid             |✅           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)|.pce, .zip, .7z|❌
Mednafen PCE-lr       |✅           |RetroArch Core|.pce, .zip, .7z|✅
Mednafen PCE Fast-lr  |✅           |RetroArch Core|.pce, .zip, .7z|✅

<details>
<summary>TG16 BIOS Information</summary>
<br>

Name         |md5 hash                        |
:------------|:-------------------------------|
gecard.pce   |6D2CB14FC3E1F65CEB135633D1694122
gexpress.pce |6D2CB14FC3E1F65CEB135633D1694122
syscard1.pce |2B7CCB3D86BAA18F6402C176F3065082
syscard2.pce |3CDD6614A918616BFC41C862E889DD79
syscard2u.pce|94279F315E8B52904F65AB3108542AFE
syscard3.pce |38179DF8F4AC870017DB21EBCBF53114
syscard3u.pce|0754F903B52E3B3342202BDAFB13EFA5

</details>

## NEC TurboGrafx CD

Player                |BIOS Required|Download      |File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-------------|:----------------|
PCE.Emu               |✅           |[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin/cue, .chd|❌
Omnidroid             |✅           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)|.bin/cue, .chd|❌
Mednafen PCE-lr       |✅           |RetroArch Core|.bin/cue, .chd|✅
Mednafen PCE Fast-lr  |✅           |RetroArch Core|.bin/cue, .chd|✅

<details>
<summary>TGCD BIOS Information</summary>
<br>

Name         |md5 hash                        |
:------------|:-------------------------------|
gecard.pce   |6D2CB14FC3E1F65CEB135633D1694122
gexpress.pce |6D2CB14FC3E1F65CEB135633D1694122
syscard1.pce |2B7CCB3D86BAA18F6402C176F3065082
syscard2.pce |3CDD6614A918616BFC41C862E889DD79
syscard2u.pce|94279F315E8B52904F65AB3108542AFE
syscard3.pce |38179DF8F4AC870017DB21EBCBF53114
syscard3u.pce|0754F903B52E3B3342202BDAFB13EFA5

</details>

## NEC SuperGrafx

Player                |BIOS Required|Download      |File Extension|RetroAchievements
:---------------------|:------------|:-------------|:-------------|:----------------|
PCE.Emu               |✅           |[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.sgx, .zip, .7z|❌
Mednafen PCE-lr       |✅           |RetroArch Core|.sgx, .zip, .7z|❌
Mednafen SuperGrafx-lr|✅           |RetroArch Core|.sgx, .zip, .7z|❌


<details>
<summary>SUPERGRAFX BIOS Information</summary>
<br>

Name         |md5 hash                        |
:------------|:-------------------------------|
gecard.pce   |6D2CB14FC3E1F65CEB135633D1694122
gexpress.pce |6D2CB14FC3E1F65CEB135633D1694122
syscard1.pce |2B7CCB3D86BAA18F6402C176F3065082
syscard2.pce |3CDD6614A918616BFC41C862E889DD79
syscard2u.pce|94279F315E8B52904F65AB3108542AFE
syscard3.pce |38179DF8F4AC870017DB21EBCBF53114
syscard3u.pce|0754F903B52E3B3342202BDAFB13EFA5

</details>

## NEC PC-FX

Player        |BIOS Required|Download      |File Extension|RetroAchievements
:-------------|:------------|:-------------|:-------------|:----------------|
Beetle PCFX-lr|✅           |RetroArch Core|.cue, .ccd, .toc, .chd|✅

<details>
<summary>PCFX BIOS Information</summary>
<br>

Name    |md5 hash                        |
:-------|:-------------------------------|
pcfx.rom|08E36EDBEA28A017F79F8D4F7FF9B6D7

</details>

## NEC PC-8800

Player        |BIOS Required|Download      |File Extension|RetroAchievements
:-------------|:------------|:-------------|:-------------|:----------------|
Quasi88-lr    |✅           |RetroArch Core|.d88, .m3u, .u88|✅

<details>
<summary>PC-88 BIOS Information</summary>
<br>

BIOS Folder               |Name        
:-------------------------|:-----------
RetroArch\system\quasi88\ |disk.rom
RetroArch\system\quasi88\ |n88.rom
RetroArch\system\quasi88\ |n88_0.rom
RetroArch\system\quasi88\ |n88_1.rom
RetroArch\system\quasi88\ |n88_2.rom
RetroArch\system\quasi88\ |n88_3.rom
RetroArch\system\quasi88\ |n88jisho.rom
RetroArch\system\quasi88\ |n88knj1.rom
RetroArch\system\quasi88\ |n88knj2.rom
RetroArch\system\quasi88\ |n88n.rom   

</details>

## NEC PC-98

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Np2kai-lr|✅           |RetroArch Core|.2hd, .88d, .98d, .cmd, .d88, .d98, .dup, .fdd, .fdi, .hdd, .hdi, .hdm, .nhd, .tfd, .thd, .xdf, .zip|❌
Nekop2-lr|✅           |RetroArch Core|.2hd, .88d, .98d, .cmd, .d88, .d98, .dup, .fdd, .fdi, .hdd, .hdi, .hdm, .nhd, .tfd, .thd, .xdf, .zip|❌

<details>
<summary>PC-98 BIOS Information</summary>
<br>

Folder                   |Name        
:------------------------|:-----------
RetroArch\system\np2kai\ |2608_BD.WAV
RetroArch\system\np2kai\ |2608_HH.WAV
RetroArch\system\np2kai\ |2608_RIM.WAV
RetroArch\system\np2kai\ |2608_SD.WAV
RetroArch\system\np2kai\ |2608_TOM.WAV
RetroArch\system\np2kai\ |2608_TOP.WAV
RetroArch\system\np2kai\ |FONT.ROM
RetroArch\system\np2kai\ |bios.rom
RetroArch\system\np2kai\ |bios9821.rom
RetroArch\system\np2kai\ |d8000.rom
RetroArch\system\np2kai\ |font.bmp
RetroArch\system\np2kai\ |itf.rom
RetroArch\system\np2kai\ |sound.rom

</details>

## Nintendo Game & Watch

Player             |BIOS Required|Download      |File Extension|Romset|RetroAchievements
:------------------|:------------|:-------------|:-------------|:----|:----------------|
GW-lr                |❌           |RetroArch Core|.mgw, .zip, .7z|No-Intro|❌
MESS-lr             |❌          |RetroArch Core|.zip, 7z|MAME|❌

<details>
<summary>MESS Core artwork</summary>
<br>

Game & Watch artwork goes into the mame artwork folder

Artwork folder|
:------------|
RetroArch/system/mame/artwork/*.zip

</details>

## Nintendo Game Boy

Player             |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-----|:-------------|:----------------|
Pizza Boy C Basic  |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboy)||.gb, .gbs, .zip, .7z|✅
Pizza Boy C Pro    |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboypro)||.gb, .gbs, .zip, .7z|✅
GBC.emu            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.GbcEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .cgb, .dmg, .gb, .gbs, .rom, .sgb|❌
My OldBoy! Lite    |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gbcfree)||.bin, .cgb, .dmg, .gb, .gbc, .gbs, .rom, .sgb|❌
My OldBoy!         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gbc)||.bin, .cgb, .dmg, .gb, .gbc, .gbs, .rom, .sgb|❌
Linkboy|❌           |[Google Play](https://play.google.com/store/apps/details?id=com.pixelrespawn.linkboy)||.gb, .gbs, .zip, .7z|✅
SkyEmu             |❌           |[GitHub](https://github.com/skylersaleh/SkyEmu/releases)|[Dev](https://nightly.link/skylersaleh/SkyEmu/workflows/deploy_android/dev/AndroidRelease.zip)|.gb, .zip|✅
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.dmg, .gb, .zip, .7z|❌
Gambatte-lr        |❌           |RetroArch Core||.dmg, .gb, .zip, .7z|✅
Gearboy-lr         |❌           |RetroArch Core||.cgb, .dmg, .gb, .sgb, .zip, .7z|✅
Sameboy-lr         |❌           |RetroArch Core||.gb, .zip, .7z|✅
TGBdual-lr         |❌           |RetroArch Core||.gb, .sgb, .zip, .7z|❌
DoubleCherryGB-lr  |❌           |RetroArch Core||.cgb, .dmg, .gb, .sgb, .zip, .7z|❓
Mesen-s-lr         |❌           |RetroArch Core||.gb, .zip, .7z|❌
mGBA-lr            |❌           |RetroArch Core||.gb, .zip. .7z|✅

<details>
<summary>GB BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
gb_bios.bin    |32FBBD84168D3482956EB3C5051637F5|
sgb_bios.bin   |D574D4F9C12F305074798F54C091A8B4|
sgb_boot.bin   |D574D4F9C12F305074798F54C091A8B4|
sgb2_boot.bin  |E0430BCA9925FB9882148FD2DC2418C1|
SGB1.sfc       |B15DDB15721C657D82C5BAB6DB982EE9|
SGB2.sfc       |8ECD73EB4EDF7ED7E81AEF1BE80031D5|

</details>

## Nintendo Game Boy Color

Player             |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-----|:-------------|:----------------|
Pizza Boy C Basic  |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboy)||.gbc, .zip, .7z|✅
Pizza Boy C Pro    |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboypro)||.gbc, .zip, .7z|✅
GBC.emu            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.GbcEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.gbc, .zip, .7z|❌
My OldBoy! Lite    |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gbcfree)||.gbc, .zip, .7z|❌
My OldBoy!         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gbc)||.gbc, .zip, .7z|❌
Linkboy            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.pixelrespawn.linkboy)||.gbc, .zip, .7z|✅
SkyEmu             |❌           |[GitHub](https://github.com/skylersaleh/SkyEmu/releases)|[Dev](https://nightly.link/skylersaleh/SkyEmu/workflows/deploy_android/dev/AndroidRelease.zip)|.gbc, .zip|✅
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.gbc, .zip, .7z|❌
Gambatte-lr        |❌           |RetroArch Core||.gbc, .zip, .7z|✅
Gearboy-lr         |❌           |RetroArch Core||.gbc, .zip, .7z|✅
Sameboy-lr         |❌           |RetroArch Core||.gbc, .zip, .7z|✅
TGBdual-lr         |❌           |RetroArch Core||.gbc, .zip, .7z|❌
DoubleCherryGB-lr  |❌           |RetroArch Core||.gbc, .zip, .7z|❓
Mesen-s-lr         |❌           |RetroArch Core||.gbc, .zip, .7z|❌
mGBA-lr            |❌           |RetroArch Core||.gbc, .zip. .7z|✅

<details>
<summary>GBC BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
gbc_bios.bin   |DBFCE9DB9DEAA2567F6A84FDE55F9680|

</details>

## Nintendo Virtual Boy

Player          |BIOS Required|Download      |File Extension|RetroAchievements
:---------------|:------------|:-------------|:-------------|:----------------|
Virtual Virtual Boy|❌        |[Google Play](https://play.google.com/store/apps/details?id=com.simongellis.vvb)|.bin, .vb, .vboy, .zip, .7z|❌
Mednafen VB-lr  |❌           |RetroArch Core|.bin, .vb, .vboy, .zip, .7z|✅
VBoy Color-lr   |❌           |RetroArch Core|.bin, .vb, .vboy, .zip, .7z|✅

<details>
<summary>How to add VBoy Color libretro core</summary>


* [Download Android Libretro release](https://github.com/yuk27/VBoyColor/releases) & unzip into RetroArch downloads folder (`RetroArch/downloads`)
* Open RetroArch > Settings > Cores > Install or Restore Core > Select vboycolor_libretro.so
* Open Androids Standard Files app > Select `RetroArch/downloads` folder > Copy `vboycolor_libretro.info` file > Select ≡ > Scoll down to RetroArch > `info` folder > Paste .info file into the info folder

</details>

## Nintendo Game Boy Advance

Player             |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-----|:-------------|:----------------|
Pizza Boy A Basic  |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboygba)||.bin, .gba, .zip. .7z|✅
Pizza Boy A Pro    |❌           |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboygbapro)||.bin, .gba, .zip. .7z|✅
GBA.emu            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.GbcEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .gba, .zip. .7z|❌
My Boy! Lite       |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gbafree)||.bin, .gba, .zip. .7z|❌
My Boy!            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.fastemulator.gba)||.bin, .gba, .zip. .7z|❌
Linkboy            |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.pixelrespawn.linkboy)||.gba .zip, .7z|✅
SkyEmu             |❌           |[GitHub](https://github.com/skylersaleh/SkyEmu/releases)|[Dev](https://nightly.link/skylersaleh/SkyEmu/workflows/deploy_android/dev/AndroidRelease.zip)|.gba, .zip|✅
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.gba, .agb, .bin, .zip, .7z|❌
VBA-Next-lr        |❌           |RetroArch Core||.gba, .zip. .7z|✅
VBA-M-lr           |❌           |RetroArch Core||.gba, .zip. .7z|✅
mGBA-lr            |❌           |RetroArch Core||.bin, .gba, .zip. .7z|✅
Mednafen GBA-lr    |❌           |RetroArch Core||.agb, .bin, .gba, .zip. .7z|✅
Metor-lr           |❌           |RetroArch Core||.bin, .gba, .zip. .7z|❌
gpSP-lr            |✅           |RetroArch Core||.bin, .gba, .zip. .7z|❌
NooDS-lr           |✅           |RetroArch Core||.gba|❌
SkyEmu-lr          |✅           |RetroArch Core||.gba, .zip, .7z|✅

<details>
<summary>GBA BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
gba_bios.bin   |A860E8C0B6D573D191E4EC7DB1B1E4F6

</details>

## Nintendo DS

Player             |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-----|:-------------|:----------------|
Drastic DS         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.dsemu.drastic)||.bin, .nds, .rar, .zip, .7z|❌
MelonDS            |❌          |[Google Play](https://play.google.com/store/apps/details?id=me.magnum.melonds)|[Dev Build](https://github.com/rafaelvcaetano/melonDS-android/actions)|.nds, .zip, .7z|✅
MelonDS Nightly    |❌           |[Github](https://github.com/rafaelvcaetano/melonDS-android/releases/tag/nightly-release)||.nds, .zip, .7z|✅
MelonDualDS        |❌           |[Github](https://github.com/SapphireRhodonite/melonDS-android/releases)||.nds, .zip, .7z|✅
NooDS              |✅           |[Github](https://github.com/Hydr8gon/NooDS)||.nds|❌
SeedlessDS         |❌           |[Github](https://github.com/SapphireRhodonite/SeedlessDS/releases)||.nds, .zip, .7z|✅
SkyEmu             |❌           |[GitHub](https://github.com/skylersaleh/SkyEmu/releases)|[Dev](https://nightly.link/skylersaleh/SkyEmu/workflows/deploy_android/dev/AndroidRelease.zip)|.nds, .zip|✅
SeedlessDS         |❌           |[Github](https://github.com/SapphireRhodonite/SeedlessDS/releases)||.nds, .zip, .7z|✅
PizzaBoy Double Slice|❌           |[Google Play](https://play.google.com/store/apps/details?id=com.pizzaemulators.pbds)||.nds, .zip, .7z|✅
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.bin, .nds, .zip, .7z|❌
MelonDS-lr         |❌           |RetroArch Core||.nds, .zip, .7z|✅
MelonDS DS-lr      |❌           |RetroArch Core||.nds, .zip, .7z|✅
Desmume-lr         |❌           |RetroArch Core||.bin, .nds, .zip, .7z|✅
Desmume 2015       |❌           |RetroArch Core||.bin, .nds, .zip, .7z|✅
NooDS-lr           |✅           |RetroArch Core||.nds|❌
SkyEmu-lr          |✅           |RetroArch Core||.nds, .zip, .7z|✅

<details>
<summary>NDS BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
firmware.bin   |145EAEF5BD3037CBC247C213BB3DA1B3
bios7.bin      |DF692A80A5B1BC90728BC3DFC76CD948
bios9.bin      |A392174EB3E572FED6447E956BDE4B25

</details>

## Nintendo DSi

Player             |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-----|:-------------|:----------------|
Drastic DS         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.dsemu.drastic)||.bin, .nds, .rar, .zip, .7z|❌
MelonDS            |✅          |[Google Play](https://play.google.com/store/apps/details?id=me.magnum.melonds)|[Dev Build](https://github.com/rafaelvcaetano/melonDS-android/actions)|.nds, .zip, .7z|✅
MelonDS Nightly    |✅           |[Github](https://github.com/rafaelvcaetano/melonDS-android/releases/tag/nightly-release)||.nds, .zip, .7z|✅
MelonDualDS        |✅           |[Github](https://github.com/SapphireRhodonite/melonDS-android/releases)||.nds, .zip, .7z|✅
NooDS              |✅           |[Github](https://github.com/Hydr8gon/NooDS)||.nds|❌
SkyEmu             |❌           |[GitHub](https://github.com/skylersaleh/SkyEmu/releases)|[Dev](https://nightly.link/skylersaleh/SkyEmu/workflows/deploy_android/dev/AndroidRelease.zip)|.nds, .zip|✅
SeedlessDS         |❌           |[Github](https://github.com/SapphireRhodonite/SeedlessDS/releases)||.nds, .zip, .7z|✅
MelonDS-lr         |❌           |RetroArch Core||.nds, .zip, .7z|✅
MelonDS DS-lr      |❌           |RetroArch Core||.nds, .zip, .7z|✅
Desmume-lr         |❌           |RetroArch Core||.bin, .nds, .zip, .7z|✅
Desmume 2015       |❌           |RetroArch Core||.bin, .nds, .zip, .7z|✅

<details>
<summary>NDSI BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
dsi_firmware.bin|Varies
dsi_bios7.bin   |322CEEAFB77B0CC96A1FCC6271E0E0AE
dsi_bios9.bin   |23031F25602A52C2DF32C39554B0C55E

</details>

## Nintendo 3DS

Player             |BIOS Required|Download      |Activity|File Extension|RetroAchievements
:------------------|:------------|:-------------|:-------|:-------------|:----------------|
Azahar             |❌           |[Github](https://github.com/azahar-emu/azahar/actions)||.cci, .cxi, .zcci, .zcxi, .bcci, .bcxi|❌
Borked 3DS         |❌           |[Github](https://github.com/Borked3DS/Borked3DS/releases)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Citra Emulator     |❌           |[Google PLay](https://play.google.com/store/apps/details?id=org.citra.citra_emu)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Citra Nightly      |❌           |[Github](https://github.com/citra-emu/citra-nightly/releases)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Citra Canary       |❌           |[Github](https://github.com/citra-emu/citra-canary/releases)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Citra MMJ Antutu   |❌           |[Github](https://github.com/weihuoya/citra/releases)|com.antutu.ABenchMark|.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Citra MMJ          |❌           |[Github](https://github.com/weihuoya/citra/releases)|org.citra.emu|.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Lemonade           |❌           |N/A||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Lime3DS            |❌           |[Github](https://github.com/Lime3DS/Lime3DS)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Mandarine          |❌           |[Github](https://github.com/mandarine3ds/mandarine/releases)||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Omnidroid          |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.3ds,. 3dsx, .cci, .cxi, .cia, .zip, .7z|❌
Azahar-lr          |❌           |RetroArch Core||.cci, .cxi, .zcci, .zcxi, .bcci, .bcxi|❌
Citra-lr           |❌           |RetroArch Core||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌
Panda3DS-lr        |❌           |RetroArch Core||.3ds, .3dsx, .app, .axf, .cci, .cxi, .elf|❌


## Nintendo Entertainment System

Player     |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:----------|:------------|:-------------|:-----|:-------------|:----------------|
NES.emu    |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NesEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .nes, .nsf, .qd, .rom, .unf, .unif, .zip|❌
Nesoid     |❌           |[Sourceforge](https://sourceforge.net/projects/nesoid/)||.bin, .nes, .nsf, .qd, .rom, .unf, .unif, .zip|❌
Omnidroid  |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.nes, .unf, .unif, .zip, .7z|❌
Nestopia-lr|❌           |RetroArch Core||.nes, .unf, .unif, .zip, .7z|✅
Fceumm-lr  |❌           |RetroArch Core||.nes, .unf, .unif, .zip, .7z|✅
Mesen-lr   |❌           |RetroArch Core||.nes, .unf, .unif, .zip, .7z|✅
Quicknes-lr|❌           |RetroArch Core||.nes, .zip, .7z|✅
Bnes-lr    |❌           |RetroArch Core||.nes, .zip, .7z|❌

## Nintendo Famicom Disk System

Player     |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:----------|:------------|:-------------|:-----|:-------------|:----------------|
NES.emu    |❓           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NesEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.fds, .zip|❌
Nesoid     |❓           |[Sourceforge](https://sourceforge.net/projects/nesoid/)||.fds, .zip|❌
Nestopia-lr|✅           |RetroArch Core||.fds, .zip, .7z|✅
Fceumm-lr  |✅           |RetroArch Core||.fds, .zip, .7z|✅
Mesen-lr   |✅           |RetroArch Core||.fds, .zip, .7z|✅

<details>
<summary>FDS BIOS Information</summary>
<br>

Name          |md5 hash                        |
:-------------|:-------------------------------|
disksys.rom   |CA30B50F880EB660A320674ED365EF7A

</details>

## Nintendo SNES

Player                      |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------------------|:------------|:-------------|:-----|:-------------|:----------------|
Snes9x EX+                  |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.Snes9xPlus)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bml, .bs, .bsx, .dx2, .fig, .gb, .gbc, .gd3, .gd7, .rom, .sfc, .smc, .st, .swc, .zip|❌
Super ZSNES                 |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.zsnes.superzsnes)|[itch.io](https://zsnes.itch.io/super-zsnes-android-apk)|.bs, .fig, .sfc, .smc, .st, .swc, .zip, .7z|✅
Omnidroid                   |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.sfc, .fig, .smc, .swc, .zip, .7z|❌
Snes9x-lr                   |❌           |RetroArch Core||.bs, .fig, .sfc, .smc, .st, .swc, .zip, .7z|✅
Snes9x2002-lr               |❌           |RetroArch Core||.bsx, .dx2, .fig, .gd3, .gd7, .sfc, .smc, .swc, .zip, .7z|❌
Snes9x2005-lr               |❌           |RetroArch Core||.bsx, .dx2, .fig, .gd3, .gd7, .sfc, .smc, .swc, .zip, .7z|❌
Snes9x2010-lr               |❌           |RetroArch Core||.bsx, .dx2, .fig, .gd3, .gd7, .sfc, .smc, .swc, .zip, .7z|❌
Higan SFC-lr                |❌           |RetroArch Core||.bml, .gb, .gbc, .rom, .sfc, .smc, .zip, .7z|❓
Higan SFC Balanced-lr       |❌           |RetroArch Core||.bml, .gb, .gbc, .rom, .sfc, .smc, .zip, .7z|❓
Mednafen Supafaust-lr       |❌           |RetroArch Core||.bsx, .dx2, .fig, .gd3, .gd7, .sfc, .smc, .swc, .zip, .7z|❌
Mednafen SNES-lr            |❌           |RetroArch Core||.bs, .fig, .sfc, .smc, .st, .zip, .7z|❌
Bsnes-lr                    |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Bsnes HD Beta-lr            |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Bsnes Mercury Accuracy-lr   |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|✅
Bsnes Mercury Balanced-lr   |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|✅
Bsnes Mercury Performance-lr|❌           |RetroArch Core||.sfc, .smc, .zip, .7z|✅
Bsnes2014 Accuracy-lr       |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Bsnes2014 Balanced-lr       |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Bsnes2014 Performance-lr    |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Bsnes Cplusplus98-lr        |❌           |RetroArch Core||.sfc, .smc, .zip, .7z|❌
Mesen-S-lr                  |❌           |RetroArch Core||.sfc, .smc, .fig, .swc, .zip, .7z|✅

<details>
<summary>SNES BIOS Information</summary>
<br>

Name             |md5 hash                        |
:----------------|:-------------------------------|
cx4.data.rom     |037AC4296B6B6A5C47C440188D3C72E3
dsp1.data.rom    |3D81B45FA0C2AA8B852DFB1ECE7C0971
dsp1.program.rom |AE209FBE789FBF11A48AEA5AB1197321
dsp1b.data.rom   |1E3F568634A7D8284020DDDC0AE905BC
dsp1b.program.rom|D10F446888E097CBF500F3F663CF4F6D
dsp2.data.rom    |E9417E29223B139C3C4B635A2A3B8744
dsp2.program.rom |AA6E5922A3ED5DED54F24247C11143C5
dsp3.data.rom    |0A81210C0A940B997DD9843281008EE6
dsp3.program.rom |D99CA4562818D49CEE1F242705BBA6F8
dsp4.data.rom    |EE4990879EB68E3CBCA239C5BC20303D
dsp4.program.rom |A151023B948B90FFC23A5B594BB6FEF2
st010.data.rom   |254D70762B6F59F99C27C395ABA7D07D
st010.program.rom|1D70019179A59A566A0BB5D3F2845544
st011.data.rom   |10BD3F4AA949737AB9836512C35BCC29
st011.program.rom|95222EBF1C0C2990BCF25DB43743F032
st018.data.rom   |49C898B60D0F15E90D0BA780DD12F366
st018.program.rom|DDA40CCD57390C96E49D30A041F9A9E7
BS-X.bin         |4ED9648505AB33A4DAEC93707B16CABA

</details>

## Nintendo SNES MSU-1

Player                      |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------------------|:------------|:-------------|:-----|:-------------|:----------------|
Snes9x EX+                  |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.Snes9xPlus)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bml, .bs, .bsx, .dx2, .fig, .gb, .gbc, .gd3, .gd7, .rom, .sfc, .smc, .st, .swc, .zip|❌
Super ZSNES                 |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.zsnes.superzsnes)|[itch.io](https://zsnes.itch.io/super-zsnes-android-apk)|.bs, .fig, .sfc, .smc, .st, .swc, .zip, .7z|✅
Snes9x-lr                   |❌           |RetroArch Core||.bs, .fig, .sfc, .smc, .st, .swc, .zip, .7z|✅
Bsnes-lr                    |❌           |RetroArch Core||.gb, .gbc, .sfc, .smc, .zip, .7z|❌
Bsnes HD Beta-lr            |❌           |RetroArch Core||.gb, .gbc, .sfc, .smc, .zip, .7z|❌
Mesen-S-lr                  |❌           |RetroArch Core||.sfc, .smc, .fig, .swc, .zip, .7z|✅

## Nintendo 64

Player                 |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:----------------------|:------------|:-------------|:-----|:-------------|:----------------|
M64Plus FZ Emulator    |❌           |[Google Play](https://play.google.com/store/apps/details?id=org.mupen64plusae.v3.fzurita)||.n64, .z64, .zip, .7z|❌
M64Plus FZ Pro Emulator|❌           |[Google Play](https://play.google.com/store/apps/details?id=org.mupen64plusae.v3.fzurita.pro)||.n64, .z64, .zip, .7z|❌
M64Plus AE Alpha       |❌           |[Github](https://github.com/mupen64plus-ae/mupen64plus-ae/releases/tag/Pre-release)||.n64, .z64, .zip, .7z|❌
M64Plus AE             |❌           |N/A||.n64, .z64, .zip, .7z|❌
M64Plus AE Turnip      |❌           |[Github](https://github.com/pwnedbygary/mupen64plus-ae-turnip/releases)||.n64, .z64, .zip, .7z|❌
Omnidroid              |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.n64, .z64, .v64, .zip, .7z|❌
Mupen64 Plus Next GLES2-lr|❌           |RetroArch Core||.n64, .z64, .zip, .7z|✅
Mupen64 Plus Next GLES3-lr|❌           |RetroArch Core||.n64, .z64, .zip, .7z|✅
Parallel N64-lr        |❌           |RetroArch Core||.n64, .z64, .zip, .7z|✅

## Nintendo Gamecube

Player                           |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:--------------------------------|:------------|:-------------|:-----|:-------------|:----------------|
Dolphin (Official)               |❌           |[Google Play](https://play.google.com/store/apps/details?id=org.dolphinemu.dolphinemu)|[Official](https://dolphin-emu.org/download/)|.iso, .gcm, .rvz, .wbfs, .m3u|✅
Dolphin for Handheld (Retroid)   |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_for_Handheld.apk)|.iso, .gcm, .rvz, .wbfs|❌
Dolphin org.mm.jr (MMJR)         |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin.MMJR.v11505.apk)|.iso, .gcm, .rvz, .wbfs|❌
Dolphin org.mm.j (MMJ - weihuoya)|❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_5.0-9494_MMJ.apk)|.iso, .gcm, .rvz, .wbfs|❌
Dolphin MMJR (MMJR2)             |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v2.0-15993.apk)|.iso, .gcm, .rvz, .wbfs|❌
Dolphin MMJR3                    |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v3.0-19074.apk)|.iso, .gcm, .rvz, .wbfs|❌
Omnidroid                        |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.iso, .gcm, .rvz, .wbfs, .m3u|❌
Dolphin-lr                       |❌           |RetroArch Core||.iso, .gcm, .rvz, .wbfs, .m3u|✅

## Nintendo Wii

Player                           |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:--------------------------------|:------------|:-------------|:-----|:-------------|:----------------|
Dolphin (Official)               |❌           |[Google Play](https://play.google.com/store/apps/details?id=org.dolphinemu.dolphinemu)|[Official](https://dolphin-emu.org/download/)|.iso, .rvz, .wbfs, .json|✅
Dolphin for Handheld (Retroid)   |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_for_Handheld.apk)|.gcm, .iso, .rvz, .wbfs|❌
Dolphin org.mm.jr (MMJR)         |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin.MMJR.v11505.apk)|.gcm, .iso, .rvz, .wbfs|❌
Dolphin org.mm.j (MMJ - weihuoya)|❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_5.0-9494_MMJ.apk)|.gcm, .iso, .rvz, .wbfs|❌
Dolphin MMJR (MMJR2)             |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v2.0-15993.apk)|.gcm, .iso, .rvz, .wbfs|❌
Dolphin MMJR3                    |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v3.0-19074.apk)|.gcm, .iso, .rvz, .wbfs|❌
Omnidroid                        |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.iso, .rvz, .wbfs, .m3u|❌
Dolphin-lr                       |❌           |RetroArch Core||.iso, .rvz, .wbfs|❌

<details>
<summary>How to add Riivolution patches to Nintendo Wii Platform</summary>
<br>

* Install riivolution patch and create a preset .json file on the PC/Linux version of Dolphin

> Right-click game > Start with Riivolution Patches > Open Riivolution XML > Change prefered settings > Save as Preset

* Edit the preset .json file. You need to edit the base-file, root, & xml tags with the correct android paths. You can find out exact file locations with zarchiver

* Place your .xml and riivolution files in the `/storage/emulated/0/Android/data/org.dolphinemu.dolphinemu/files/Load/Riivolution/` folder of your device.

* If Dolphin isn't recognizing the Riivolution files due to Android/data restrictions then export/import Dolphin's user folder

> Dolphin > ⚙️ > Config > User Data > Export User Data > save the zip > unzip > add the riivolution files and zip files in the same structer > Dolphin > ⚙️ > Config > User Data > Import User Data > Select new zip

* Place the .json file alongside your wii games. If everything is correct the preset json should show up in the Dolphin menu

Tag|Info
---:----
base-file|rom location
root|`/storage/emulated/0/Android/data/org.dolphinemu.dolphinemu/files/Load`
xml|`/storage/emulated/0/Android/data/org.dolphinemu.dolphinemu/files/Load/Riivolution/path_to_xml/*.xml`

> Example .json file

```
{
  "base-file": "/storage/3731-3730/roms/wii/Super Mario Galaxy (USA) (En,Fr,Es).rvz",
  "display-name": "Super Mario Galaxy (USA) (En,Fr,Es)",
  "riivolution": {
    "patches": [
      {
        "options": [
          {
            "choice": 1,
            "option-name": "Classic Controller",
            "section-name": "Super Mario Galaxy Classic Controller"
          },
          {
            "choice": 0,
            "option-name": "Swap L and ZL",
            "section-name": "Super Mario Galaxy Classic Controller"
          },
          {
            "choice": 0,
            "option-name": "Swap R and ZR",
            "section-name": "Super Mario Galaxy Classic Controller"
          }
        ],
        "root": "/storage/emulated/0/Android/data/org.dolphinemu.dolphinemu/files/Load",
        "xml": "/storage/emulated/0/Android/data/org.dolphinemu.dolphinemu/files/Load/Riivolution/riivolution/SMG-ClassicController-NTSCU.xml"
      }
    ]
  },
  "type": "dolphin-game-mod-descriptor",
  "version": 1
}
```

</details>

## Nintendo WiiWare

Player                           |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:--------------------------------|:------------|:-------------|:-----|:-------------|:----------------|
Dolphin (Official)               |❌           |[Google Play](https://play.google.com/store/apps/details?id=org.dolphinemu.dolphinemu)|[Official](https://dolphin-emu.org/download/)|.wad|✅
Dolphin for Handheld (Retroid)   |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_for_Handheld.apk)|.wad|❌
Dolphin org.mm.jr (MMJR)         |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin.MMJR.v11505.apk)|.wads|❌
Dolphin org.mm.j (MMJ - weihuoya)|❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/Dolphin_5.0-9494_MMJ.apk)|.wad|❌
Dolphin MMJR (MMJR2)             |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v2.0-15993.apk)|.wad|❌
Dolphin MMJR3                    |❌           |N/A|[Mirror](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/MMJR.v3.0-19074.apk)|.gcm, .iso, .rvz, .wbfs|❌
Dolphin-lr                       |❌           |RetroArch Core||.wad|❌

## Nintendo WiiU

Player                           |BIOS Required|Download      |File Extension|RetroAchievements
:--------------------------------|:------------|:-------------|:-------------|:----------------|
CEMU                             |❌          |[Github](https://github.com/SSimco/Cemu/releases)|.rpx, .wua, .wux|❌

<details>
<summary>How-to add .wux to Cemu</summary>
<br>

* .wux format requires decryption keys within the [keys.txt](https://wiki.cemu.info/wiki/Obtaining_Keys_for_Keys.txt) file. Dump them yourself

> Cemu > ⚙️ > Open Cemu folder > Copy keys.txt into that folder

</details>

## Nintendo Switch

Player             |BIOS Required|Download      |File Extension|RetroAchievements
:------------------|:------------|:-------------|:-------------|:----------------|
Benji-SC           |✅           |[Gitlab](https://git.ryujinx.app/BeZide/kenji-sc)|.nca, .nro, .nso, .nsp, .xci|❌
Eden               |✅           |[Website](https://eden-emu.dev/download)|.nca, .nro, .nso, .nsp, .xci|❌
Eden Duo           |✅           |[Github](https://github.com/igawa6/eden-duo/releases)|.nca, .nro, .nso, .nsp, .xci|❌
Kenji-NX           |✅           |[GitHub](https://github.com/Kenji-NX/Android-Releases)|.nca, .nro, .nso, .nsp, .xci|❌
Lemon              |✅           |[GitHub](https://github.com/Ghael-V/Lemon-Project/releases)|.nca, .nro, .nso, .nsp, .xci|❌
Skyline            |✅           |❓|.nca, .nro, .nso, .nsp, .xci|❌
Strato             |❓           |❓|.nca, .nro, .nso, .nsp, .xci|❌
Sudachi            |✅           |[Github](https://github.com/sudachi-emu/sudachi)|.nca, .nro, .nso, .nsp, .xci|❌
Suyu               |✅           |[Github](https://github.com/suyu-emu/suyu)|.nca, .nro, .nso, .nsp, .xci|❌
Yuzu               |✅           |N/A|.nca, .nro, .nso, .nsp, .xci|❌
Yuzu (Early Access)|✅           |N/A|.nca, .nro, .nso, .nsp, .xci|❌

## Nokia N-Gage

Player             |BIOS Required|Download      |File Extension|RetroAchievements
:------------------|:------------|:-------------|:-------------|:----------------|
EKA2L1             |✅           |[Github](https://github.com/EKA2L1/EKA2L1)|.json|❌

<details>
<summary>How to add games to N-Gage Platform</summary>
<br>

1. Install N-Gage games as you normally would on EKA2L1 app: `⋮ > N-Gage > Install N-Gage game`
2. Touch & Hold on game icon > Create launch file. This should create a json file
3. Add the folder where EKA2L1 created the json files to Daijishou's N-Gage platform

</details>

## Philips Videopac G7400

Player |BIOS Required|Download      |File Extension|RetroAchievements
:------|:------------|:-------------|:-------------|:----------------|
O2EM-lr|✅           |RetroArch Core|.bin, .zip, .7z|✅

<details>
<summary>G7400 BIOS Information</summary>
<br>

Name     |md5 hash                        |
:--------|:-------------------------------|
c52.bin  |F1071CDB0B6B10DDE94D3BC8A6146387
g7400.bin|C500FF71236068E0DC0D0603D265AE76
jopac.bin|279008E4A0DB2DC5F1C048853B033828
o2rom.bin|562D5EBF9E030A40D6FABFC2F33139FD

</details>

## Philips CD-i

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Same CDi-lr|✅           |RetroArch Core|.cue, .chd, .iso|❌

<details>
<summary>CDI BIOS Information</summary>
<br>

Name         |Folder       |
:------------|:------------|
cdimono1.zip|same_cdi\bios\
cdimono2.zip|same_cdi\bios\
cdibios.zip |same_cdi\bios\

</details>

## Pico-8

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
PICO-8 Android|✅|[Github](https://github.com/Macs75/pico8-android/releases)|.p8, .png|❌
Infinity P8 Player|❌           |[Google Play](https://play.google.com/store/apps/details?id=me.dt2dev.infinity)|.p8, .png|❌
Fake08-lr|❌           |[RetroArch Core](https://github.com/jtothebell/fake-08/releases)|.p8, .png|❌
Retro8-lr|❌           |RetroArch Core|.p8, .png|❌

<details>
<summary>Fake08 Install Information</summary>
<br>

* Download android core from either the [release page](https://github.com/jtothebell/fake-08/releases) or [actions page](https://github.com/jtothebell/fake-08/actions) (requires github account for the latter)

* Rename the core you will use to `fake08_libretro_android.so` and place it in the RetroArch downloads folder:

> RetroArch/downloads/

* Update core info files:

> RetroArch > Online update > Update Core Info files

* Install core:

> RetroArch > Settings > Core > Manage Cores > Install or Restore Core > select `fake08_libretro_android.so`

</details>

<details>
<summary>RetroArch loading image fix</summary>
<br>

> Open RetroArch > Settings > User Interface > File Browser > disable Use Built-In image Viewer > Save configuration 

</details>

## Pokemon Mini

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
Pokemini-lr|❌           |RetroArch Core|.min, .zip, .7z|✅

<details>
<summary>POKEMINI BIOS Information</summary>
<br>

Name    |md5 hash                        |
:-------|:-------------------------------|
bios.min|1E4FB124A3A886865ACB574F388C803D|

</details>

## Quake Game Engine

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
TyrQuake-lr|✅           |RetroArch Core|.pak|❌

<details>
<summary>Quake Required Files Information</summary>
<br>

* [Libretro Doc](https://docs.libretro.com/library/tyrquake/)

</details>

## Quake II Game Engine

Player           |BIOS Required|Download      |File Extension|RetroAchievements
:----------------|:------------|:-------------|:-------------|:----------------|
Vitaquake2-lr    |✅           |RetroArch Core|.pak|❌
Vitaquake2 Rogue |✅           |RetroArch Core|.pak|❌
Vitaquake2 Xatrix|✅           |RetroArch Core|.pak|❌
Vitaquake2 Zaero |✅           |RetroArch Core|.pak|❌

## RPG Maker

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
EasyRPG-lr|❌           |RetroArch Core|.ldp, .zip|❌

## Sammy Atomiswave

Player                  |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------------|:------------|:-------------|:-----|:-------------|:----------------|
Redream   |❌           |[Google Play](https://play.google.com/store/apps/details?id=io.recompiled.redream)||.chd|❌
Reicast   |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.reicast.emulator)|[Github](https://github.com/skmp/reicast-emulator/releases)|.chd, .zip, .7z|❌
Flycast   |✅           |[Github](https://github.com/flyinghead/flycast/releases)||.chd, .zip, .7z|✅
Flycast (dev build)|✅  |[Github](https://github.com/flyinghead/flycast/releases)||.chd, .zip, .7z|✅
Flycast-lr|✅           |RetroArch Core||.chd, .zip, .7z|✅

<details>
<summary>ATOMISWAVE BIOS Information</summary>
<br>

BIOS Folder          |BIOS Name      |md5 hash                        
:--------------------|:--------------|:-------------------------------
RetroArch\system\dc\ |dc_boot.bin    |E10C53C2F8B90BAB96EAD2D368858623
RetroArch\system\dc\ |dc_flash.bin   |0A93F7940C455905BEA6E392DFDE92A4
RetroArch\system\dc\ |awbios.zip     |--------------------------------

</details>

## ScummVM

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
ScummVM Debug|❌        |[ScummVM Daily Builds](https://buildbot.scummvm.org/#/dailybuilds)|.dpt|❌
ScummVM-lr|❌           |RetroArch Core|.scummvm|❌

<details>
<summary>How to add games to ScummVM Platform (Standalone)</summary>
<br>

1. Add your games normally as you would on ScummVM

2. Write down the ID that it gives the game

3. Create a text file with the following lines or [use pregenerated dpt files](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/scummvmdpt.zip)

```
# Daijishou Player Template
[scummvm_id] XXXXXXXXX
...
```

4. Replace the `XXXXXXXXX` with the games ID code and save file. For example Sam & Max Hit the Road's ID code is `samnmax`

```
# Daijishou Player Template
[scummvm_id] samnmax
...
```

5. Rename txt file extension to dpt
6. Add dpt files to a folder and sync to ScummVM platform

</details>

<details>
<summary>How to add games to ScummVM Platform (RetroArch)</summary>
<br>

1. Add your games normally as you would on ScummVM core

2. Write down the ID that it gives the game

3. Create a text file with the following lines or [use pregenerated scummvm files](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/scummvmraesde.zip)

```
XXXXXXXXX
```

4. Replace the `XXXXXXXXX` with the games ID code and save file. For example Sam & Max Hit the Road's ID code is `samnmax`

```
samnmax
```

5. Rename txt file extension to scummvm
6. Add scummvm files to a folder and sync to ScummVM platform

</details>

## Sega Model 3

Player    |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------|:------------|:-------------|:-----|:-------------|:----------------|
Super3       |❌        |[Google Play](https://play.google.com/store/apps/details?id=com.izzy2lost.super3)|[Github](https://github.com/MrDawe/Super3)|.zip|❌
Supermodel-lr|❌        ||RetroArch Core|.zip, .7z|❌

## Sega Naomi

Player    |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------|:------------|:-------------|:-----|:-------------|:----------------|
Flycast   |✅           |[Github](https://github.com/flyinghead/flycast/releases)||.zip, .7z, .dat|✅
Flycast (dev build)|✅  |[Github](https://github.com/flyinghead/flycast/releases)||.zip, .7z, .dat|✅
Flycast-lr|✅           |RetroArch Core||.zip, .7z, .dat|✅

<details>
<summary>NAOMI BIOS Information</summary>
<br>

|BIOS Folder                 |BIOS Name           
|:---------------------------|:----------
|RetroArch\system\dc\        |naomi.zip
|RetroArch\system\dc\        |naomi2.zip
|RetroArch\system\dc\        |hod2bios.zip
|RetroArch\system\dc\        |f355dlx.zip
|RetroArch\system\dc\        |f355bios.zip
|RetroArch\system\dc\        |airlbios.zip

</details>

## Sega Game Gear

Player                  |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------------|:------------|:-------------|:-----|:-------------|:----------------|
Gearoid                 |❓           |N/A           |      |.bin, .gg|❌
Pizza Boy SC Basic Emulator|❌       |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscbasic)||.gg, .bin, .zip, .7z|❌
Pizza Boy SC Pro Emulator|❌         |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscpro)||.gg, .bin, .zip, .7z|✅
MasterGear              |❌          |[Google Play](https://play.google.com/store/apps/details?id=com.fms.mg)||.gg|❌
Omnidroid               |❌          |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.gg, .bin, .zip, .7z|❌
Genesis Plus GX-lr      |❌          |RetroArch Core||.gg, .bin, .zip, .7z|✅
Genesis Plus GX Wide-lr |❌          |RetroArch Core||.gg, .bin, .zip, .7z|✅
SMSPlus-lr              |❌          |RetroArch Core||.gg, .bin, .zip, .7z|✅
Picodrive-lr            |❌          |RetroArch Core||.gg, .bin, .zip, .7z|✅
Gearsystem-lr           |❌          |RetroArch Core||.gg, .bin, .zip, .7z|✅

<details>
<summary>GG BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
bios.gg        |672E104C3BE3A238301ACEFFC3B23FD6

</details>

## Sega SG-1000

Player       |BIOS Required|Download      |File Extension|RetroAchievements
:------------|:------------|:-------------|:-------------|:----------------|
Gearsystem=lr|❌           |RetroArch Core|.sg, .zip, .7z|✅
Bluemsx-lr   |✅           |RetroArch Core|.sg, .zip, .7z|✅

<details>
<summary>SG1000 BIOS Information</summary>
<br>

Name            |Notes
:---------------|:----
Machines\       |From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)
Databases\      |From [blueMSXv282full.zip](https://docs.libretro.com/library/bluemsx/#bios)

</details>

## Sega Master System

Player                  |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------------|:------------|:-------------|:-----|:-------------|:----------------|
MD.Emu                  |❌          |[Google Play](com.explusalpha.MdEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .sms|❌
Pizza Boy SC Basic Emulator|❌          |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscbasic)||.sms, .bin, .zip, .7z|❌
Pizza Boy SC Pro Emulator|❌          |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscpro)||.sms, .bin, .zip, .7z|✅
Omnidroid               |❌          |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.sms, .bin, .zip, .7z|❌
Genesis Plus GX-lr      |❌          |RetroArch Core||.sms, .bin, .zip, .7z|✅
Genesis Plus GX Wide-lr |❌          |RetroArch Core||.sms, .bin, .zip, .7z|✅
SMSPlus-lr              |❌          |RetroArch Core||.sms, .bin, .zip, .7z|✅
Picodrive-lr            |❌          |RetroArch Core||.sms, .bin, .zip, .7z|✅
Gearsystem-lr           |❌          |RetroArch Core||.sms, .bin, .zip, .7z|✅

<details>
<summary>MASTER BIOS Information</summary>
<br>

Name           |md5 hash                        |
:--------------|:-------------------------------|
bios_E.sms     |840481177270D5642A14CA71EE72844C
bios_J.sms     |24A519C53F67B00640D0048EF7089105
bios_U.sms     |840481177270D5642A14CA71EE72844C
bios.sms       |840481177270D5642A14CA71EE72844C

</details>

## Sega Pico

Player      |BIOS Required|Download      |File Extension|RetroAchievements
:-----------|:------------|:-------------|:-------------|:----------------|
Picodrive-lr|❌          |RetroArch Core|.md .zip, .7z|❌

## Sega Genesis

Player                  |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------------|:------------|:-------------|:-----|:-------------|:----------------|
MD.Emu                  |❌          |[Google Play](com.explusalpha.MdEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin, .md|❌
Pizza Boy SC Basic Emulator|❌       |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscbasic)||.md, .bin, .zip, .7z|❌
Pizza Boy SC Pro Emulator|❌         |[Google Play](https://play.google.com/store/apps/details?id=it.dbtecno.pizzaboyscpro)||.md, .bin, .zip, .7z|✅
Gensoid                 |❌          |N/A||.md|❌
Omnidroid               |❌          |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.md, .bin, .zip, .7z|❌
Genesis Plus GX-lr      |❌          |RetroArch Core||.md, .bin, .zip, .7z|✅
Genesis Plus GX Wide-lr |❌          |RetroArch Core||.md, .bin, .zip, .7z|✅
Picodrive-lr            |❌          |RetroArch Core||.md, .bin, .zip, .7z|✅
Gearsystem=lr           |❌          |RetroArch Core||.md, .bin, .zip, .7z|✅

<details>
<summary>GENESIS BIOS Information</summary>
<br>

Name       |md5 hash                        |
:----------|:-------------------------------|
areplay.bin|A0028B3043F9D59CEEB03DA5B073B30D
bios_MD.bin|D3293EBAAA7F4EB2A6766B68A0FB4609
ggenie.bin |E8AF7FE115A75C849F6AAB3701E7799B
sk.bin     |4EA493EA4E9F6C9EBFCCBDB15110367E
sk2chip.bin|B4E76E416B887F4E7413BA76FA735F16

</details>

## Sega 32X

Player      |BIOS Required|Download      |File Extension|RetroAchievements
:-----------|:------------|:-------------|:-------------|:----------------|
Picodrive-lr|❌          |RetroArch Core|.32x .zip, .7z|✅

## Sega CD

Player                  |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------------|:------------|:-------------|:-----|:-------------|:----------------|
MD.Emu                  |✅          |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.MdEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin/.cue, .chd|❌
Omnidroid               |✅           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.bin/cue, .chd|❌
Genesis Plus GX-lr      |✅          |RetroArch Core||.bin/cue, .chd|✅
Genesis Plus GX Wide-lr |✅          |RetroArch Core||.bin/cue, .chd|✅
Picodrive-lr            |✅          |RetroArch Core||.bin/cue, .chd|✅

<details>
<summary>SEGACD BIOS Information</summary>
<br>

Name         |md5 hash                        |
:------------|:-------------------------------|
bios_CD_E.bin|E66FA1DC5820D254611FDCDBA0662372
bios_CD_J.bin|278A9397D192149E84E820AC621A8EDD
bios_CD_U.bin|2EFD74E3232FF260E371B99F84024F7F

</details>

## Sega Titan Video

Player            |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------|:------------|:-------------|:-----|:-------------|:----------------|
Beetle Saturn-lr  |✅           |RetroArch Core||.zip|❌

<details>
<summary>ST-V BIOS Information</summary>
<br>

Name            |
:---------------|
stvbios.zip

</details>

## Sega Saturn

Player            |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------|:------------|:-------------|:-----|:-------------|:----------------|
Saturn.emu        |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.SaturnEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.bin/cue, .chd|❌
YabaSanshiro      |❌           |N/A||.bin/cue, .chd|❌
YabaSanshiro Pro  |❌           |N/A||.bin/cue, .chd|❌
YabaSanshiro 2    |❌           |[Google Play](https://play.google.com/store/apps/details?id=org.devmiyax.yabasanshioro2)||.bin/cue, .chd|❌
YabaSanshiro 2 Pro|❌           |[Google Play](https://play.google.com/store/apps/details?id=org.devmiyax.yabasanshioro2.pro)||.bin/cue, .chd|❌
Beetle Saturn-lr  |✅           |RetroArch Core||.bin/cue, .chd|✅
Yabsanshiro-lr    |✅           |RetroArch Core||.bin/cue, .chd|❌
Yabause-lr        |✅           |RetroArch Core||.bin/cue, .chd|✅
Ymir-lr           |✅           |RetroArch Core||.bin/cue, .chd|✅

<details>
<summary>SATURN BIOS Information</summary>
<br>

Name            |md5 hash                        |
:---------------|:-------------------------------|
hisaturn.bin    |3EA3202E2634CB47CB90F3A05C015010
mpr-17933.bin   |3240872C70984B6CBFDA1586CAB68DBE
mpr-18100.bin   |CB2CEBC1B6E573B7C44523D037EDCD45
mpr-18811-mx.ic1|255113BA943C92A54FACD25A10FD780C
mpr-19367-mx.ic1|1CD19988D1D72A3E7CAA0B73234C96B4
saturn_bios.bin |AF5828FDFF51384F99B3C4926BE27762
sega_100.bin    |AF5828FDFF51384F99B3C4926BE27762
sega_100a.bin   |F273555D7D91E8A5A6BFD9BCF066331C
sega_101.bin    |85EC9CA47D8F6807718151CBCCA8B964
sega1003.bin    |74570FED4D44B2682B560C8CD44B8B6A
vsaturn.bin     |AC4E4B6522E200C0D23D371A8CECBFD3

</details>

## Sega Dreamcast

Player    |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------|:------------|:-------------|:-----|:-------------|:----------------|
Redream   |❌           |[Google Play](https://play.google.com/store/apps/details?id=io.recompiled.redream)||.cdi, .chd, .gdi|❌
Reicast   |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.reicast.emulator)|[Github](https://github.com/skmp/reicast-emulator/releases)|.cdi, .chd, .gdi|❌
Flycast   |✅           |[Github](https://github.com/flyinghead/flycast/releases)||.cdi, .chd, .gdi|✅
Flycast (dev build)|✅  |[Github](https://github.com/flyinghead/flycast/releases)||.cdi, .chd, .gdi|✅
EmuCoreH  |❌           |[Github](https://github.com/sashkinbro/EmuCoreH/releases)||.cdi, .chd, .gdi|✅
Omnidroid |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.cdi, .chd, .gdi, .m3u|❌
Flycast-lr|❌           |RetroArch Core||.cdi, .chd, .gdi, .m3u|✅

<details>
<summary>DREAMCAST BIOS Information</summary>
<br>

|BIOS Folder          |BIOS Name      |md5 hash                        
|:--------------------|:--------------|:-------------------------------
|RetroArch\system\dc\ |dc_boot.bin   |E10C53C2F8B90BAB96EAD2D368858623
|RetroArch\system\dc\ |dc_flash.bin  |0A93F7940C455905BEA6E392DFDE92A4

</details>

## Sharp x68000

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
PX68k-lr  |✅           |RetroArch Core|.dim, .zip, .img, .d88, .88d, .hdm, .dup, .2hd, .xdf, .hdf, .cmd, .m3u|❌

<details>
<summary>X68000 BIOS Information</summary>
<br>

BIOS Folder              |BIOS Name   |md5 hash                        |
:------------------------|:-----------|:-------------------------------|
RetroArch\system\keropi\ |cgrom.dat   |CB0A5CFCF7247A7EAB74BB2716260269|
RetroArch\system\keropi\ |iplrom.dat  |7FD4CAABAC1D9169E289F0F7BBF71D8E|
RetroArch\system\keropi\ |iplrom30.dat|F373003710AB4322642F527F567E020A|
RetroArch\system\keropi\ |iplromco.dat|CC78D4F4900F622BD6DE1AED7F52592F|
RetroArch\system\keropi\ |iplromxv.dat|0617321DAA182C3F3D6F41FD02FB3275|

</details>

## Sinclair ZX81

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
81-lr     |❌           |RetroArch Core|.p,. t81, .tzx, .zip, .7z|❌

## Sinclair ZX Spectrum

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
Fuse-lr   |❌           |RetroArch Core|.rzx, .scl, .tap, .trd, .tzx, .z80|❌

<details>
<summary>ZXSPECTRUM BIOS Information</summary>
<br>

BIOS Folder            |BIOS Name|md5 hash                        
:----------------------|:---------|:-------------------------------
RetroArch\system\fuse\ |128p-0.rom|A249565F03B98D004EE7F019570069CD
RetroArch\system\fuse\ |128p-1.rom|6E09E5D3C4AEF166601669FEAAADC01C
RetroArch\system\fuse\ |trdos.rom |0DA70A5D2A0E733398E005B96B7E4BA6
RetroArch\system\fuse\ |gluck.rom |D5869034604DBFD2C1D54170E874FD0A
RetroArch\system\fuse\ |256s-0.rom|B9FDA5B6A747FF037365B0E2D8C4379A
RetroArch\system\fuse\ |256s-1.rom|643861AD34831B255BF2EB64E8B6ECB8
RetroArch\system\fuse\ |256s-2.rom|D8AD507B1C915A9ACFE0D73957082926
RetroArch\system\fuse\ |256s-3.rom|CE0723F9BC02F4948C15D3B3230AE831

</details>

## SNK NeoGeo Pocket

Player          |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------|:------------|:-------------|:-----|:-------------|:----------------|
NGP.Emu         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NgpEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.ngp, .zip, .7z|❌
Omnidroid       |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.ngp, .zip, .7z|❌
Beetle NeoPop-lr|❌           |RetroArch Core||.ngp, .zip, .7z|✅
RACE-lr         |❌           |RetroArch Core||.ngp, .zip, .7z|✅

## SNK NeoGeo Pocket Color

Player          |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:---------------|:------------|:-------------|:-----|:-------------|:----------------|
NGP.Emu         |❌           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NgpEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.ngc, .zip, .7z|❌
Omnidroid       |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.ngc, .zip, .7z|❌
Beetle NeoPop-lr|❌           |RetroArch Core||.ngc, .zip, .7z|✅
RACE-lr         |❌           |RetroArch Core||.ngc, .zip, .7z|✅

## SNK NeoGeo

Player   |BIOS Required|Download      |Mirror|File Extension|Romset|RetroAchievements
:--------|:------------|:-------------|:-----|:-------------|:-----|:----------------|
Neo.Emu  |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.explusalpha.NeoEmu)|[Github](https://github.com/Rakashazi/emu-ex-plus-alpha/releases)|.zip, .7z||❌
FBNeo-lr |✅           |RetroArch Core||.zip, .7z|FBNeo Nightly|✅
Geolith-lr|✅           |RetroArch Core||.neo|TerraOnion|❌

<details>
<summary>NEOGEO BIOS Information</summary>
<br>

BIOS Folder                             |BIOS Name      |Core
:---------------------------------------|:--------------|:---
RetroArch\system\fbneo\ or rom directory|neogeo.zip     |FBNeo-lr
RetroArch\system\                       |neogeo.zip     |Geolith-lr
RetroArch\system\                       |aes.zip        |Geolith-lr

</details>

## SNK NeoGeo CD

Player     |BIOS Required|Download      |File Extension|RetroAchievements
:----------|:------------|:-------------|:-------------|:----------------|
NeoCD-lr   |✅           |RetroArch Core|.bin/cue, .chd|✅
FBNeo-lr   |✅           |RetroArch Core|.bin/cue|✅

<details>
<summary>NEOCD BIOS Information</summary>
<br>

BIOS Folder             |BIOS Name      |md5 hash                        |
:-----------------------|:--------------|:-------------------------------|
RetroArch\system\fbneo\ |neocdz.zip     |--------------------------------|
RetroArch\system\neocd\ |000-lo.lo      |FC7599F3F871578FE9A0453662D1C966|
RetroArch\system\neocd\ |front-sp1.bin  |5C2366F25FF92D71788468CA492EBECA|
RetroArch\system\neocd\ |neocd.bin      |F39572AF7584CB5B3F70AE8CC848ABA2|
RetroArch\system\neocd\ |neocd_f.rom    |8834880C33164CCBE6476B559F3E37DE|
RetroArch\system\neocd\ |neocd_sf.rom   |043D76D5F0EF836500700C34FAEF774D|
RetroArch\system\neocd\ |neocd_st.rom   |F6325A33C6D63EA4B9162A3FA8C32727|
RetroArch\system\neocd\ |neocd_sz.rom   |971EE8A36FB72DA57AED01758F0A37F5|
RetroArch\system\neocd\ |neocd_t.rom    |DE3CF45D227AD44645B22AA83B49F450|
RetroArch\system\neocd\ |neocd_z.rom    |F39572AF7584CB5B3F70AE8CC848ABA2|
RetroArch\system\neocd\ |ng-lo.rom      |E255264D85D5765013B1B2FA8109DD53|
RetroArch\system\neocd\ |top-sp1.bin    |122AEE210324C72E8A11116E6EF9C0D0|
RetroArch\system\neocd\ |uni-bioscd.rom |A147AEAB5EDEB1A9B652E7FB640F5BB3|

</details>

<details>
<summary>Final Burn Neo subsystem information</summary>
<br>

* For NeoGeo CD to work on Final Burn Neo the roms need to be placed in a `neocd\` folder
* Example:

> roms\neocd\King of Fighters '98, The - Dream Match Never Ends ~ The King of Fighters '98 - The Slugfest (Japan) (En,Ja).bin

> roms\neocd\King of Fighters '98, The - Dream Match Never Ends ~ The King of Fighters '98 - The Slugfest (Japan) (En,Ja).cue

</details>

## Sony PlayStation

Player            |BIOS Required|Download      |Mirror|File Extension|RetroAchievements
:-----------------|:------------|:-------------|:-----|:-------------|:----------------|
Duckstation       |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.github.stenzek.duckstation)|[Official](https://www.duckstation.org/android/)|.bin/cue, .chd, .pbp, .m3u|✅
Duckstation Legacy|✅           |[Official](https://www.duckstation.org/android/)||.bin/cue, .chd, .pbp, .m3u|✅
ARMSX1            |✅           |[GitHub](https://github.com/ARMSX2/ARMSX1)||.bin/cue, .chd, .pbp, .m3u|✅
ePSXe             |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.epsxe.ePSXe)||.bin/cue, .chd, .ecm, .iso, .pbp|❌
FPSe              |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.emulator.fpse)||.bin/cue, .ecm, .iso, .pbp|❌
FPSe64            |✅           |[Google Play](https://play.google.com/store/apps/details?id=com.emulator.fpse64)||.bin/cue, .ecm, .iso, .pbp|❌
Omnidroid         |❌           |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.bin/cue, .chd, .pbp, .m3u|❌
GooseStation-lr   |✅           |RetroArch Core||.bin/cue, .chd, .pbp, .m3u|✅
SwanStation-lr    |✅           |RetroArch Core||.bin/cue, .chd, .pbp, .m3u|✅
PCSX-Rearmed-lr   |❌           |RetroArch Core||.bin/cue, .chd, .pbp, .m3u|✅
Beetle PSX HW-lr  |✅           |RetroArch Core||.bin/cue, .chd, .pbp, .m3u|✅
Beetle PSX-lr     |✅           |RetroArch Core||.bin/cue, .chd, .pbp, .m3u|✅

<details>
<summary>PSX BIOS Information</summary>
<br>

Name           |Region     |md5 hash
:--------------|:----------|:-------
scph5500.bin   |Japan      |8DD7D5296A650FAC7319BCE665A6A53C
scph5501.bin   |USA        |490F666E1AFB15B7362B406ED1CEA246
scph5502.bin   |Europe     |32736F17079D0B2B7024407C39BD3050
psxonpsp660.bin|Region Free|C53CA5908936D412331790F4426C6C33

</details>

## Sony PlayStation 2

Player          |BIOS Required  |Download      |Mirror|File Extension|RetroAchievements
:---------------|:--------------|:-------------|:-----|:-------------|:----------------|
ARMSX2          |✅             |[Website](https://armsx2.net/)|[Github](https://github.com/ARMSX2/ARMSX2)|.iso, .ciso, .chd, .bin|✅
ARMSX2 Refresh  |✅             |[Website](https://armsx2.net/)|[Github](https://github.com/ARMSX2/ARMSX2)|.iso, .ciso, .chd, .bin|✅
AetherSX2       |✅             ||[Backups](https://github.com/AetherSX2-backup/AetherSX2-builds)|.bin, .iso, .chd, .gz|✅
EmyCoreX        |✅             |[GitHub](https://github.com/sashkinbro/EmuCoreX/releases)||.bin,.iso, .chd, .gz|✅
NetherSX2       |✅             |[GitHub](https://github.com/Trixarian/NetherSX2-patch/releases)|[Classic](https://github.com/Trixarian/NetherSX2-classic/releases)|.iso, .chd, .gz|✅
NetherSX2-Turnip|✅             |[GitHub](https://github.com/nckstwrt/NetherSX2-Turnip/releases)||.bin, .iso, .chd, .gz|✅
NetherSX2-Turnip Classic|✅     |[GitHub](https://github.com/nckstwrt/NetherSX2-Turnip/releases)||.bin, .iso, .chd, .gz|✅
Omnidroid       |✅             |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.bin, .iso, .chd, .m3u|❌
Play!-lr        |❌             |RetroArch Core||.chd, .cso, .cue, .elf, .iso, .isz|❌
LRPS2-lr        |✅             |RetroArch Core||.chd, .cso, .cue, .elf, .iso, .isz|✅
ARMSX2-lr       |✅             |RetroArch Core||.chd, .cso, .cue, .elf, .iso, .isz|❌
PCEE2-lr        |✅             |RetroArch Core||.chd, .cso, .cue, .elf, .iso, .isz|✅

<details>
<summary>PS2 BIOS Information</summary>
<br>

* Any 4MB bios is required

Name                  |Region|md5 hash
:---------------------|:-----|:-------
ps2-0200a-20040614.bin|USA   |D333558CC14561C1FDC334C75D5F37B7
ps2-0200e-20040614.bin|Europe|DC752F160044F2ED5FC1F4964DB2A095
ps2-0200j-20040614.bin|Japan |0EEE5D1C779AA50E94EDD168B4EBF42E

</details>


## Sony PlayStation 3

Player          |BIOS Required  |Download      |Mirror|File Extension|RetroAchievements
:---------------|:--------------|:-------------|:-----|:-------------|:----------------|
aPS3e           |✅             |[Google Play](https://play.google.com/store/apps/details?id=aenu.aps3e)|[GitHub](https://github.com/aenu1/aps3e)|.iso, .ps3folder|❌
armsx3|✅|[GitHub](https://github.com/ARMSX2/ARMSX3/)||.iso, .ps3folder, .ps3titleid|❌
EmuCoreC|✅|[GitHub](https://github.com/sashkinbro/EmuCoreC/releases)||.iso, .ps3titleid|❌

<details>
<summary>Folder Style Games Information</summary>
<br>

Folder style games is supported on aPS3e & armsx3:

1. Create a text file
2. Use the template inside the file & add the path (non-uri paths)
3. Change txt file extension to .ps3folder

> Template

```
# Daijishou Player Template
[ps3folder] path/to/game
...
```

> Example 1 (External): Terraria.ps3folder

```
# Daijishou Player Template
[ps3folder] /storage/3731-3730/roms/ps3/Terraria [BLUS31537]/
...
```

> Example 2 (Internal)

```
# Daijishou Player Template
[ps3folder] /storage/emulated/0/roms/ps3/Terraria [BLUS31537]/
...

* TIP: You can use a file manager such as ZArchiver to figure out your path
```

</details>

<details>
<summary>PS3 Title ID Style Games Information</summary>
<br>

Use [PS3 Frontend File Generator](https://jetup13.github.io/ps3titleid/ps3.html) website

* Search game
* Select Daijishou toggle
* Unzip the generated zip
* Link folder to Daijishou's PS3 platform 
* Select `ps3 - ARMSX3 (Title ID)` as the player for the platform or game

</details>

## Sony PlayStation Portable

Player          |BIOS Required  |Download      |Mirror|File Extension|RetroAchievements
:---------------|:--------------|:-------------|:-----|:-------------|:----------------|
PPSSPP          |❌             |[Google Play](https://play.google.com/store/apps/details?id=org.ppsspp.ppsspp)|[Dev Build](https://www.ppsspp.org/devbuilds/)|.iso, .cso, .pbp, .chd|✅
PPSSPP Gold     |❌             |[Google Play](https://play.google.com/store/apps/details?id=org.ppsspp.ppssppgold)||.iso, .cso, .pbp, .chd|✅
PPSSPP Legacy   |❌             |[Dev Build](https://www.ppsspp.org/devbuilds/)||.iso, .cso, .pbp, .chd|✅
EmuCoreA        |❌             |[Github](https://github.com/sashkinbro/EmuCoreA/releases)||.iso, .cso, .pbp, .chd|✅
Omnidroid       |❌             |[Github](https://github.com/Ahmed-Abousaif/Omnidroid/releases)||.iso, .cso, .pbp, .chd|❌
PPSSPP-lr       |❌             |RetroArch Core||.iso, .cso, .pbp, .chd|✅

## Sony PlayStation Vita

Player          |BIOS Required  |Download      |File Extension|RetroAchievements
:---------------|:--------------|:-------------|:-------------|:----------------|
EmuCoreV        |✅            |[Github](https://github.com/sashkinbro/EmuCoreV/releases)|.dpt|❌
Vita3K          |✅            |[Github](https://github.com/Vita3K/Vita3K-Android/releases/)|.dpt|❌
Vita3K-ZX       |✅            |[Github](https://github.com/ikhoeyZX/Vita3K-Android/releases)|.dpt|❌
Vita3K+         |✅            |[Github](https://github.com/nckstwrt/Vita3K-Plus/releases)|.dpt|❌

<details>
<summary>How to add games to Vita Platform</summary>
<br>

> Tool

[PS Vita Frontend File Generator](https://jetup13.github.io/vitagameid/vita.html)

1. Search & select games
2. Choose Daijishou & Generate zip
3. Unzip into folder & sync with Vita platform

> Manual

1. Install game normally as you would on Vita3K

2. Create a text file with the following lines or [use pregenerated dpt files](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-4-Pro-Wiki/main/Files/vitadpt.zip)

```
# Daijishou Player Template
[vita_game_id] XXXXXXXXX
...
```

3. Replace the `XXXXXXXXX` with the games id code and save file. For example Retro City Rampage DX game code is `PCSE00546`

```
# Daijishou Player Template
[vita_game_id] PCSE00546
...
```

4. Rename txt file extension to dpt
5. Add dpt files to a folder and sync to Vita platform

</details>

## Steam

Player   |Download      |File Extension|
:--------|:-------------|:-------------|
GameHub-Lite|[GitHub](https://github.com/Producdevity/gamehub-lite/releases)|.steamappid
GameNative|[GitHub](https://github.com/utkarshdalal/GameNative)|.steamappid

<details>
<summary>How to add games to Steam Platform</summary>
<br>

> Tool

[Steam Frontend File Generator](https://jetup13.github.io/steamappid/SteamGameSearch.html)

1. Search & select games
2. Choose Daijishou (& toggle download cover images if wanted)
3. Generate ZIP
4. Unzip files into a folder
5. Sync folder with Steam Platform

> Manual

1. Install game normally as you would on the selected apps

2. Create a text file with the following lines and the steamappid

```
# Daijishou Player Template
[steamappid] XXXXXXXXX
...
```

3. Replace the `XXXXXXXXX` with the games steamappid. The Steam appid can be found in the game details on Gamehub Lite, [SteamDB](https://steamdb.info/), or from the URL of the Steam game (Example: https&#58;//store.steampowered.com/app/`264380`/Narcissu_1st__2nd/)

For example Narcissu 1st and 2nd is `264380`

```
# Daijishou Player Template
[steamappid] 264380
...
```

4. Rename txt file extension to steamappid

</details>

## TIC-80

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Tic80-lr |❌           |RetroArch Core|.tic|❌

## Triforce

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Dolphin |✅           |[Website](https://dolphin-emu.org/download/)|.gcz, .iso, .wia, .gcm|❌
Dolphin (Debug)|✅    |[Dolphin buildbot](https://dolphin.ci/#/builders/22)|.gcz, .iso, .wia, .gcm|❌

<details>
<summary>Triforce BIOS</summary>
<br>

Name|Folder|md5
:---|:-----|:---
segaboot.gcm|`Android\data\org.dolphinemu.dolphinemu\files\Triforce\`|37DAF86C7F74102E961C0FA133BB1A38
ipl.bin|`Android\data\org.dolphinemu.dolphinemu\files\GC\DEV\`|D063803ADCCED52217989BD825D69EB8

</details>

## Uzebox

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
Uzem-lr  |❌           |RetroArch Core|.uze|✅

## Video Player

Player         |Download      |File Extension|RetroAchievements
:--------------|:-------------|:-------------|:----------------|
mpv-android    |[Google Play](https://play.google.com/store/apps/details?id=is.xyz.mpv)|mkv, mpeg, mpg, avi, mp4, mov, webm|❌
VLC for Android|[Google Play](https://play.google.com/store/apps/details?id=org.videolan.vlc)|mkv, mpeg, mpg, avi, mp4, mov, webm|❌
ffmpeg-lr      |RetroArch Core|mkv, mpeg, mpg, avi, mp4, mov, webm|❌

## WASM-4

Player   |BIOS Required|Download      |File Extension|RetroAchievements
:--------|:------------|:-------------|:-------------|:----------------|
WASM4-lr |❌           |RetroArch Core|.wasm|✅

## Watara Supervision

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
Potator-lr|❌           |RetroArch Core|.bin, .sv, .zip, .7z|❌

## Windows

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
Winlator bionic (jhinzuo)|❌|[Github](https://github.com/jhinzuo/winlator/releases)|.desktop|❌
Winlator CMod|❌|[GitHub](https://github.com/coffincolors/winlator/releases)|.desktop|❌
Winlator CMod Proot|❌|[GitHub](https://github.com/coffincolors/winlator/releases)|.desktop|❌
MiceWine|❌|[GitHub](https://github.com/KreitinnSoftware/MiceWine-Application)|.lnk|❌
GameHub-Lite (Local)|❌|[GitHub](https://github.com/gamehublite/gamehub-oss)|.localgameid|❌
GameNative (GOG)|❌|[GitHub](https://github.com/utkarshdalal/GameNative)|.gog|❌
GameNative (EpicGames)|❌|[GitHub](https://github.com/utkarshdalal/GameNative)|.epicgame|❌
GameNative (CustomGames)|❌|[GitHub](https://github.com/utkarshdalal/GameNative)|.customgame|❌

<details>
<summary>How to add games to Windows platform</summary>
<br>

1. Run container in Winlator
2. Navigate to *.exe or application
3. Right-Click *.exe or application > Create Shortcut > Exit
4. Winlator menu > Shortcuts > ⋮ > Export for Frontend
5. *.desktop files are saved in the `Downloads/Winlator/Frontend` folder
6. Sync folder with Daijishou

</details>

<details>
<summary>How to add games for Gamehub Lite Local Player</summary>
<br>

1. Add local game to GameHub Lite

2. Create a text file with the following lines and the localgameid

```
# Daijishou Player Template
[localgameid] XXXXXXXXX
...
```

3. Replace the `XXXXXXXXX` with the games localgameid. Local game id can be found in the game details on Gamehub Lite

```
# Daijishou Player Template
[localgameid] local_LONGSTRINGOFNUMBERSANDLETTERS
...
```

4. Rename txt file extension to .localgameid

5. Add .localgameid to folder and sync folder with Gamehub Lite as player selected

</details>

<details>
<summary>How to add games for GameNative Players</summary>
<br>

Daijishou can't directly use the `Export to Frontend` files GameNative generates as of now. But we can edit the files to properaly use them.

* For Steam

> Tool

[Steam Frontend File Generator](https://jetup13.github.io/steamappid/SteamGameSearch.html)

1. Search & select games
2. Select Daijishou & generate zip
3. Unzip files into a folder & sync with Windows platform

> Manual Creation

> Game Name.steamappid

```
# Daijishou Player Template
[steamappid] ******
...
```

* For GOG

> Tool

[GOG Frontend File Generator](https://jetup13.github.io/gogproductid/gog.html)

1. Search & select games
2. Select Daijishou & generate zip
3. Unzip files into a folder & sync with Windows platform

> Manual Creation

> Game Name.gog

```
# Daijishou Player Template
[gog] ******
...
```

* For EpicGames

> Game Name.epicgame

```
# Daijishou Player Template
[epicgame] ******
...
```

* For CustomGames

> GameName.customgame

```
# Daijishou Player Template
[customgame] ******
...
```

`******` = appid in the generated files GameNative creates. If mixing & matching different services, please use the custom player option:

> Daijishou > Highlight Game > Edit > Enable Custom Player & Select Player from list

</details>

## Xbox Game Pass

Player    |BIOS Required|Download      |File Extension|RetroAchievements
:---------|:------------|:-------------|:-------------|:----------------|
XBPlay - Remote Play|❌           |[Google Play](https://play.google.com/store/apps/details?id=com.studio08.xbgamestream)|.xcloud|❌

<details>
<summary>How to add games to Xbox Game Pass Platform</summary>
<br>

1. Login to your account inside the XBPlay - Remote Play App
2. Select 🎮 (Bottom Left Icon) > Choose your console and console region
3. Within Daijishou import these [premade .xcloud files from Matrioshka Brain](https://raw.githubusercontent.com/Jetup13/Retroid-Pocket-3-Plus-Wiki/main/Files/Backup/xclouddaijishou.zip) to your `xcloud` platform

Thanks to Matrioshka Brain for the XBox Game Pass platform and .xcloud files!

</details>