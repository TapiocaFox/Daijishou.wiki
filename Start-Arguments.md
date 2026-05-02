* For [File Extenions](https://github.com/TapiocaFox/Daijishou/wiki/Players-and-File-Extensions)
* To reduce size of wiki page anthing under RetroArch 64, RetroArch 32, and RetroArch will only list the core. For these you can use this am start while replacing the * with the core listed:

> RetroArch Aarch64

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO *
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
```

> RetroArch 32

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO *
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
```

> RetroArch

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO *
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
```

# 3DO


Name                      |Kill process|
:-------------------------|:-----------|
`3do - RetroArch 64 - opera`|True

<details>
<summary>am start argument</summary>
<br>

```
opera_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3do - RetroArch 32 - opera`|True

<details>
<summary>am start argument</summary>
<br>

```
opera_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3do - RetroArch - opera`|True

<details>
<summary>am start argument</summary>
<br>

```
opera_libretro_android.so
```

</details>

# Amstrad CPC


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch 64 - crocods`|True

<details>
<summary>am start argument</summary>
<br>

```
crocods_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch 64 - cap32`|True

<details>
<summary>am start argument</summary>
<br>

```
cap32_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch 32 - crocods`|True

<details>
<summary>am start argument</summary>
<br>

```
crocods_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch 32 - cap32`|True

<details>
<summary>am start argument</summary>
<br>

```
cap32_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch - crocods`|True

<details>
<summary>am start argument</summary>
<br>

```
crocods_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cpc - RetroArch - cap32`|True

<details>
<summary>am start argument</summary>
<br>

```
cap32_libretro_android.so
```

</details>

# Apple II

Name                      |Kill process|
:-------------------------|:-----------|
`appleii - RetroArch 64 - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`appleii - RetroArch - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>

# Arcadia 2001

Name                      |Kill process|
:-------------------------|:-----------|
`arcadia - DroidArcadia`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.amigan.droidarcadia/.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`arcadia - RetroArch 64 - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`arcadia - RetroArch - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>


# Arduboy


Name                      |Kill process|
:-------------------------|:-----------|
`arduboy - RetroArch 64 - arduous`|True

<details>
<summary>am start argument</summary>
<br>

```
arduous_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`arduboy - RetroArch 32 - arduous`|True

<details>
<summary>am start argument</summary>
<br>

```
arduous_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`arduboy - RetroArch - arduous`|True

<details>
<summary>am start argument</summary>
<br>

```
arduous_libretro_android.so
```

</details>

# Atari 2600


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - com.explusalpha.A2600Emu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.A2600Emu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - com.androidemu.atari`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.androidemu.atari/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch 64 - stella`|True

<details>
<summary>am start argument</summary>
<br>

```
stella_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch 64 - stella2014`|True

<details>
<summary>am start argument</summary>
<br>

```
stella2014_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch 32 - stella`|True

<details>
<summary>am start argument</summary>
<br>

```
stella_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch 32 - stella2014`|True

<details>
<summary>am start argument</summary>
<br>

```
stella2014_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch - stella2014`|True

<details>
<summary>am start argument</summary>
<br>

```
stella2014_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari2600 - RetroArch - stella`|True

<details>
<summary>am start argument</summary>
<br>

```
stella_libretro_android.so
```

</details>

# Atari 5200


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch 64 - atari800`|True

<details>
<summary>am start argument</summary>
<br>

```
atari800_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch 64 - a5200`|True

<details>
<summary>am start argument</summary>
<br>

```
a5200_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch 32 - atari800`|True

<details>
<summary>am start argument</summary>
<br>

```
atari800_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch 32 - a5200`|True

<details>
<summary>am start argument</summary>
<br>

```
a5200_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch - atari800`|True

<details>
<summary>am start argument</summary>
<br>

```
atari800_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari5200 - RetroArch - a5200`|True

<details>
<summary>am start argument</summary>
<br>

```
a5200_libretro_android.so
```

</details>

# Atari 7800


Name                      |Kill process|
:-------------------------|:-----------|
`atari7800 - RetroArch 64 - prosystem`|True

<details>
<summary>am start argument</summary>
<br>

```
prosystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari7800 - RetroArch 32 - prosystem`|True

<details>
<summary>am start argument</summary>
<br>

```
prosystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atari7800 - RetroArch - prosystem`|True

<details>
<summary>am start argument</summary>
<br>

```
prosystem_libretro_android.so
```

</details>

# Atari Jaguar


Name                      |Kill process|
:-------------------------|:-----------|
`jaguar - IrataJaguar`|False

<details>
<summary>am start argument</summary>
<br>

```
-n ru.vastness.altmer.iratajaguar/ru.vastness.altmer.iratajaguar.MainActivity
-e rom {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`jaguar - RetroArch 64 - Virtual Jaguar`|True

<details>
<summary>am start argument</summary>
<br>

```
virtualjaguar_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`jaguar - RetroArch 32 - Virtual Jaguar`|True

<details>
<summary>am start argument</summary>
<br>

```
virtualjaguar_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`jaguar - RetroArch - Virtual Jaguar`|True

<details>
<summary>am start argument</summary>
<br>

```
virtualjaguar_libretro_android.so
```

</details>

# Atari Lynx


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch 64 - mednafen_lynx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_lynx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch 64 - handy`|True

<details>
<summary>am start argument</summary>
<br>

```
handy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch 32 - mednafen_lynx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_lynx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch 32 - handy`|True

<details>
<summary>am start argument</summary>
<br>

```
handy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch - mednafen_lynx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_lynx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lynx - RetroArch - handy`|True

<details>
<summary>am start argument</summary>
<br>

```
handy_libretro_android.so
```

</details>

# Atari ST


Name                      |Kill process|
:-------------------------|:-----------|
`atarist - RetroArch 64 - hatari`|True

<details>
<summary>am start argument</summary>
<br>

```
hatari_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atarist - RetroArch 32 - hatari`|True

<details>
<summary>am start argument</summary>
<br>

```
hatari_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atarist - RetroArch - hatari`|True

<details>
<summary>am start argument</summary>
<br>

```
hatari_libretro_android.so
```

</details>

# Atomiswave


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - io.recompiled.redream`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.recompiled.redream/.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - com.reicast.emulator`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.reicast.emulator/.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - com.flycast.emulator`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - com.flycast.emulator (dev build)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - RetroArch 64 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - RetroArch 32 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`atomiswave - RetroArch - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>

# BBCMicro

Name                      |Kill process|
:-------------------------|:-----------|
`bbcmicro - RetroArch 64 - b2`|True

<details>
<summary>am start argument</summary>
<br>

```
b2_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`bbcmicro - RetroArch 32 - b2`|True

<details>
<summary>am start argument</summary>
<br>

```
b2_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`bbcmicro - RetroArch - b2`|True

<details>
<summary>am start argument</summary>
<br>

```
b2_libretro_android.so
```

</details>

# Book Reader

Name                      |Kill process|
:-------------------------|:-----------|
`ebook - Book Reader`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.github.axet.bookreader/.activities.MainActivity
-c android.intent.category.DEFAULT
-a android.intent.action.VIEW
-t {file.mime}
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ebook - KOReader`|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.koreader.launcher/.MainActivity
-c android.intent.category.DEFAULT
-a android.intent.action.VIEW
-t {file.mime}
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ebook - Librera Reader`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.foobnix.pdf.reader/com.foobnix.OpenerActivity
-d {file.path}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ebook - Librera Reader Pro`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.foobnix.pro.pdf.reader/com.foobnix.OpenerActivity
-d {file.path}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ebook - ReadEra`|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.readera/org.readera.read.ReadActivity
-d {file.uri}
```

</details>

# Cannonball OutRun Engine


Name                      |Kill process|
:-------------------------|:-----------|
`cannonball - RetroArch 64 - cannonball`|True

<details>
<summary>am start argument</summary>
<br>

```
cannonball_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cannonball - RetroArch 32 - cannonball`|True

<details>
<summary>am start argument</summary>
<br>

```
cannonball_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cannonball - RetroArch - cannonball`|True

<details>
<summary>am start argument</summary>
<br>

```
cannonball_libretro_android.so
```

</details>

# CaveStory Game Engine


Name                      |Kill process|
:-------------------------|:-----------|
`nxengine - RetroArch 64 - nxengine`|True

<details>
<summary>am start argument</summary>
<br>

```
nxengine_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nxengine - RetroArch 32 - nxengine`|True

<details>
<summary>am start argument</summary>
<br>

```
nxengine_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nxengine - RetroArch - nxengine`|True

<details>
<summary>am start argument</summary>
<br>

```
nxengine_libretro_android.so
```

</details>

# Chip8


Name                      |Kill process|
:-------------------------|:-----------|
`chip8 - RetroArch 64 - jaxe`|True

<details>
<summary>am start argument</summary>
<br>

```
jaxe_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`chip8 - RetroArch 32 - jaxe`|True

<details>
<summary>am start argument</summary>
<br>

```
jaxe_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`chip8 - RetroArch - jaxe`|True

<details>
<summary>am start argument</summary>
<br>

```
jaxe_libretro_android.so
```

</details>

# ColecoVision


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch 64 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch 64 - gearcoleco`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/gearcoleco_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch 32 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch 32 - gearcoleco`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/gearcoleco_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`coleco - RetroArch - gearcoleco`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/gearcoleco_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# Commodore 64


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - com.explusalpha.C64Emu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.C64Emu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.path}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 64 - frodo`|True

<details>
<summary>am start argument</summary>
<br>

```
frodo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 64 - x64sdl`|True

<details>
<summary>am start argument</summary>
<br>

```
x64sdl_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 64 - vice_x64`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 64 - vice_x64sc`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64sc_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 32 - frodo`|True

<details>
<summary>am start argument</summary>
<br>

```
frodo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 32 - x64sdl`|True

<details>
<summary>am start argument</summary>
<br>

```
x64sdl_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 32 - vice_x64`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch 32 - vice_x64sc`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64sc_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch - frodo`|True

<details>
<summary>am start argument</summary>
<br>

```
frodo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch - x64sdl`|True

<details>
<summary>am start argument</summary>
<br>

```
x64sdl_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch - vice_x64`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`c64 - RetroArch - vice_x64sc`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_x64sc_libretro_android.so
```

</details>

# Commodore Amiga


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch 64 - puae`|True

<details>
<summary>am start argument</summary>
<br>

```
puae_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch 64 - puae2021`|True

<details>
<summary>am start argument</summary>
<br>

```
puae2021_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch 32 - puae`|True

<details>
<summary>am start argument</summary>
<br>

```
puae_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch 32 - puae2021`|True

<details>
<summary>am start argument</summary>
<br>

```
puae2021_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch - puae`|True

<details>
<summary>am start argument</summary>
<br>

```
puae_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`amiga - RetroArch - puae2021`|True

<details>
<summary>am start argument</summary>
<br>

```
puae2021_libretro_android.so
```

</details>

# Commodore PET


Name                      |Kill process|
:-------------------------|:-----------|
`pet - RetroArch 64 - vice xpet`|False

<details>
<summary>am start argument</summary>
<br>

```
vice_xpet_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pet - RetroArch 32 - vice xpet`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xpet_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pet - RetroArch - vice xpet`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xpet_libretro_android.so
```

</details>

# Commodore Plus4


Name                      |Kill process|
:-------------------------|:-----------|
`plus4 - RetroArch 64 - vice xplus4`|False

<details>
<summary>am start argument</summary>
<br>

```
vice_xplus4_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`plus4 - RetroArch 32 - vice xplus4`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xplus4_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`plus4 - RetroArch 32 - vice xplus4`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xplus4_libretro_android.so
```

</details>

# CPS1


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - NEO.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.neoemu/com.imagine.BaseActivity
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 64 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 64 - fbalpha2012_cps1`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps1_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 32 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 32 - fbalpha2012_cps1`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps1_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 32 - fbalpha`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch - fbalpha2012_cps1`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps1_libretro_android.so
```

</details>

# CPS2


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - NEO.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.neoemu/com.imagine.BaseActivity
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch 64 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch 64 - fbalpha2012_cps2`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps1 - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch 32 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch 32 - fbalpha2012_cps2`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps2 - RetroArch - fbalpha2012_cps2`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps2_libretro_android.so
```

</details>

# CPS3


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - NEO.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.neoemu/com.imagine.BaseActivity
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 64 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 64 - fbalpha2012_cps3`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps3_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 32 - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch 32 - fbalpha2012_cps3`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps3_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch - fbalpha2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cps3 - RetroArch - fbalpha2012_cps3`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_cps3_libretro_android.so
```

</details>

# DOOM Game Engine


Name                      |Kill process|
:-------------------------|:-----------|
`doom - RetroArch 64 - prboom`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/prboom_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`doom - RetroArch 32 - prboom`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/prboom_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`doom - RetroArch - prboom`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/prboom_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# DOS


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 64 - dosbox_pure`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_pure_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 64 - dosbox_svn`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_svn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 64 - dosbox_core`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_core_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 32 - dosbox_pure`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_pure_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 32 - dosbox_svn`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_svn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch 32 - dosbox_core`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_core_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch - dosbox_pure`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_pure_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch - dosbox_svn`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_svn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dos - RetroArch - dosbox_core`|True

<details>
<summary>am start argument</summary>
<br>

```
dosbox_core_libretro_android.so
```

</details>

# Dreamcast


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - io.recompiled.redream`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.recompiled.redream/.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - com.reicast.emulator`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.reicast.emulator/.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - com.flycast.emulator`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - com.flycast.emulator (dev build)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - RetroArch 64 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - RetroArch 32 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`dreamcast - RetroArch - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>

# Fairchild ChannelF


Name                      |Kill process|
:-------------------------|:-----------|
`channelf - RetroArch 64 - freechaf`|True

<details>
<summary>am start argument</summary>
<br>

```
freechaf_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`channelf - RetroArch 32 - freechaf`|True

<details>
<summary>am start argument</summary>
<br>

```
freechaf_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`channelf - RetroArch - freechaf`|True

<details>
<summary>am start argument</summary>
<br>

```
freechaf_libretro_android.so
```

</details>

# Famicom Disk System


Name                      |Kill process|
:-------------------------|:-----------|
`fds - com.explusalpha.NesEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.NesEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - com.androidemu.nes`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.androidemu.nes/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 64 - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 64 - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 64 - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 32 - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 32 - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch 32 - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fds - RetroArch - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>

# Final Burn Neo


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch 64 - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch 32 - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`fbneo - RetroArch - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>

# Flashback Game Engine


Name                      |Kill process|
:-------------------------|:-----------|
`flashback - RetroArch 64 - reminiscence`|True

<details>
<summary>am start argument</summary>
<br>

```
reminiscence_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`flashback - RetroArch 32 - reminiscence`|True

<details>
<summary>am start argument</summary>
<br>

```
reminiscence_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`flashback - RetroArch - reminiscence`|True

<details>
<summary>am start argument</summary>
<br>

```
reminiscence_libretro_android.so
```

</details>

# Game & Watch


Name                      |Kill process|
:-------------------------|:-----------|
`gw - RetroArch 64 - gw`|True

<details>
<summary>am start argument</summary>
<br>

```
gw_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gw - RetroArch 32 - gw`|True

<details>
<summary>am start argument</summary>
<br>

```
gw_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gw - RetroArch - gw`|True

<details>
<summary>am start argument</summary>
<br>

```
gw_libretro_android.so
```

</details>

# Game Boy


Name                      |Kill process|
:-------------------------|:-----------|
`gb - Pizza Boy Basic`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboy/it.dbtecno.pizzaboy.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - Pizza Boy Pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboypro/it.dbtecno.pizzaboypro.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - SkyEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.sky.SkyEmu/.EnhancedNativeActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - com.explusalpha.GbcEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.GbcEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - com.fastemulator.gbcfree`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gbcfree/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - com.fastemulator.gbc`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gbc/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 64 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch 32 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gb - RetroArch - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>

# Game Boy Advance


Name                      |Kill process|
:-------------------------|:-----------|
`gba - Pizza Boy GBA Basic`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboygba/it.dbtecno.pizzaboygba.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - Pizza Boy GBA Pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboygbapro/it.dbtecno.pizzaboygbapro.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - SkyEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.sky.SkyEmu/.EnhancedNativeActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - com.explusalpha.GbaEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.GbaEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - com.fastemulator.gbafree`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gbafree/com.fastemulator.gba.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - com.fastemulator.gba`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gba/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - vba_next`|True

<details>
<summary>am start argument</summary>
<br>

```
vba_next_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - vbam`|True

<details>
<summary>am start argument</summary>
<br>

```
vbam_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - mgba`|True

<details>
<summary>am start argument</summary>
<br>

```
mgba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - mednafen_gba`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_gba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - meteor`|True

<details>
<summary>am start argument</summary>
<br>

```
meteor_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 64 - gpsp`|True

<details>
<summary>am start argument</summary>
<br>

```
gpsp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - vba_next`|True

<details>
<summary>am start argument</summary>
<br>

```
vba_next_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - vbam`|True

<details>
<summary>am start argument</summary>
<br>

```
vbam_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - mgba`|True

<details>
<summary>am start argument</summary>
<br>

```
mgba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - mednafen_gba`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_gba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - meteor`|True

<details>
<summary>am start argument</summary>
<br>

```
meteor_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch 32 - gpsp`|True

<details>
<summary>am start argument</summary>
<br>

```
gpsp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - vba_next`|True

<details>
<summary>am start argument</summary>
<br>

```
vba_next_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - vbam`|True

<details>
<summary>am start argument</summary>
<br>

```
vbam_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - mgba`|True

<details>
<summary>am start argument</summary>
<br>

```
mgba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - mednafen_gba`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_gba_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - gpsp`|True

<details>
<summary>am start argument</summary>
<br>

```
gpsp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gba - RetroArch - meteor`|True

<details>
<summary>am start argument</summary>
<br>

```
meteor_libretro_android.so
```

</details>

# Game Boy Color


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - Pizza Boy Basic`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboy/it.dbtecno.pizzaboy.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - Pizza Boy Pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n it.dbtecno.pizzaboypro/it.dbtecno.pizzaboypro.MainActivity
-e rom_uri {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - SkyEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.sky.SkyEmu/.EnhancedNativeActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - com.explusalpha.GbcEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.GbcEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - com.fastemulator.gbcfree`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gbcfree/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gb - com.fastemulator.gbc`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fastemulator.gbc/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 64 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch 32 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - gambatte`|True

<details>
<summary>am start argument</summary>
<br>

```
gambatte_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - gearboy`|True

<details>
<summary>am start argument</summary>
<br>

```
gearboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - sameboy`|True

<details>
<summary>am start argument</summary>
<br>

```
sameboy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - tgbdual`|True

<details>
<summary>am start argument</summary>
<br>

```
tgbdual_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - doublecherrygb`|True

<details>
<summary>am start argument</summary>
<br>

```
DoubleCherryGB_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`gbc - RetroArch - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>

# GameCube


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin handheld`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.handheld/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin org.mm.jr fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.jr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin org.mm.j fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.j/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin mmjr`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - org.dolphinemu.dolphinemu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.dolphinemu/.ui.main.MainActivity
-a android.intent.action.MAIN
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin mmjr3`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr3/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin Ishiiruka`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphin.ishiirukadark/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>

# Intellivision


Name                      |Kill process|
:-------------------------|:-----------|
`intellivision - RetroArch 64 - freeintv`|True

<details>
<summary>am start argument</summary>
<br>

```
freeintv_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`intellivision - RetroArch 32 - freeintv`|True

<details>
<summary>am start argument</summary>
<br>

```
freeintv_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`intellivision - RetroArch - freeintv`|True

<details>
<summary>am start argument</summary>
<br>

```
freeintv_libretro_android.so
```

</details>

# JavaMe


Name                      |Kill process|
:-------------------------|:-----------|
`j2me - ru.playsoftware.j2meloader`|False

<details>
<summary>am start argument</summary>
<br>

```
-n ru.playsoftware.j2meloader/ru.playsoftware.j2meloader.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`j2me - jl-mod`|False

<details>
<summary>am start argument</summary>
<br>

```
-n ru.woesss.j2meloader/ru.playsoftware.j2meloader.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>



Name                      |Kill process|
:-------------------------|:-----------|
`j2me - RetroArch 64 - squirreljme`|True

<details>
<summary>am start argument</summary>
<br>

```
squirreljme_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`j2me - RetroArch 32 - squirreljme`|True

<details>
<summary>am start argument</summary>
<br>

```
squirreljme_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`j2me - RetroArch - squirreljme`|True

<details>
<summary>am start argument</summary>
<br>

```
squirreljme_libretro_android.so
```

</details>

# LowRes NX


Name                      |Kill process|
:-------------------------|:-----------|
`lowresnx - RetroArch 64 - lowresnx`|True

<details>
<summary>am start argument</summary>
<br>

```
lowresnx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lowresnx - RetroArch 32 - lowresnx`|True

<details>
<summary>am start argument</summary>
<br>

```
lowresnx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`lowresnx - RetroArch - lowresnx`|True

<details>
<summary>am start argument</summary>
<br>

```
lowresnx_libretro_android.so
```

</details>

# Magnavox Odyssey 2


Name                      |Kill process|
:-------------------------|:-----------|
`odyssey2 - RetroArch 64 - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`odyssey2 - RetroArch 32 - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`odyssey2 - RetroArch - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>

# MAME


Name                      |Kill process|
:-------------------------|:-----------|
`mame - com.seleuco.mame4droid`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.seleuco.mame4droid/.MAME4droid
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - com.seleuco.mame4droid 2024`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.seleuco.mame4d2024/com.seleuco.mame4droid.MAME4droid
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame2003`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame2003_midway`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_midway_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame2003_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame`|True

<details>
<summary>am start argument</summary>
<br>

```
mamearcade_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame2000`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2000_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 64 - mame2010`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame2003`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame2003_midway`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_midway_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame2003_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame`|True

<details>
<summary>am start argument</summary>
<br>

```
mamearcade_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame2000`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2000_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch 32 - mame2010`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame2003`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame2003_midway`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_midway_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame2003_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2003_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame`|True

<details>
<summary>am start argument</summary>
<br>

```
mamearcade_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame2000`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2000_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`mame - RetroArch - mame2010`|True

<details>
<summary>am start argument</summary>
<br>

```
mame2010_libretro_android.so
```

</details>

# MegaDuck


Name                      |Kill process|
:-------------------------|:-----------|
`megaduck - RetroArch 64 - sameduck`|True

<details>
<summary>am start argument</summary>
<br>

```
sameduck_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`megaduck - RetroArch 32 - sameduck`|True

<details>
<summary>am start argument</summary>
<br>

```
sameduck_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`megaduck - RetroArch - sameduck`|True

<details>
<summary>am start argument</summary>
<br>

```
sameduck_libretro_android.so
```

</details>

# MSX


Name                      |Kill process|
:-------------------------|:-----------|
`msx - com.explusalpha.MsxEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.MsxEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.path}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch 64 - fmsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/fmsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch 64 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch 32 - fmsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/fmsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch 32 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch - fmsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/fmsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`msx - RetroArch - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/bluemsx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# NeoGeo


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - NEO.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.NeoEmu/com.imagine.BaseActivity
-d {file.path}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 64 - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 64 - geolith`|True

<details>
<summary>am start argument</summary>
<br>

```
geolith_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 32 - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch 32 - geolith`|True

<details>
<summary>am start argument</summary>
<br>

```
geolith_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch - fbalpha 2012`|True

<details>
<summary>am start argument</summary>
<br>

```
fbalpha2012_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeo - RetroArch - geolith`|True

<details>
<summary>am start argument</summary>
<br>

```
geolith_libretro_android.so
```

</details>

# NeoGeo CD


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch 64 - neocd`|True

<details>
<summary>am start argument</summary>
<br>

```
neocd_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch 64 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch 32 - neocd`|True

<details>
<summary>am start argument</summary>
<br>

```
neocd_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch 32 - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch - neocd`|True

<details>
<summary>am start argument</summary>
<br>

```
neocd_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`neogeocd - RetroArch - fbneo`|True

<details>
<summary>am start argument</summary>
<br>

```
fbneo_libretro_android.so
```

</details>

# NeoGeo Pocket


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - NGP.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.NgpEmu/com.imagine.BaseActivity
-d {file.path}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch 64 - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch 64 - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch 32 - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch 32 - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngp - RetroArch - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>

# NeoGeo Pocket Color


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - NGP.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.NgpEmu/com.imagine.BaseActivity
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch 64 - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch 64 - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch 32 - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch 32 - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch - Beetle NeoPop`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_ngp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ngpc - RetroArch - RACE`|True

<details>
<summary>am start argument</summary>
<br>

```
race_libretro_android.so
```

</details>

# Nintendo 3DS

Name                      |Kill process|
:-------------------------|:-----------|
`3ds - azahar`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.github.lime3ds.android/org.citra.citra_emu.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Borked 3DS`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.github.borked3ds.android/.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Citra Nightly`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.citra.citra_emu/org.citra.citra_emu.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Citra Canary`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.citra.citra_emu.canary/org.citra.citra_emu.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - org.citra.emu - antutu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.antutu.ABenchMark/org.citra.emu.ui.EmulationActivity
-a android.intent.action.VIEW
-e GamePath {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - org.citra.emu - storage access antutu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.antutu.ABenchMark/org.citra.emu.ui.EmulationActivity
-a android.intent.action.VIEW
-e GamePath {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - org.citra.emu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.citra.emu/org.citra.emu.ui.EmulationActivity
-a android.intent.action.VIEW
-e GamePath {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - org.citra.citra_emu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.citra.citra_emu/org.citra.citra_emu.ui.EmulationActivity
-a android.intent.action.VIEW
-e GamePath {file.path}
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Lemonade Alpha`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.gamerytb.lemonade.canary/org.citra.citra_emu.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Lime 3DS`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.github.lime3ds.android/.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`3ds - Mandarine`|False

<details>
<summary>am start argument</summary>
<br>

```
-n io.github.mandarine3ds.mandarine/.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 64 - citra2018`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/citra2018_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 64 - citra_canary`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/citra_canary_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 64 - citra`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/citra_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 32 - citra2018`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/citra2018_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 32 - citra_canary`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/citra_canary_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch 32 - citra`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/citra_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch - citra2018`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/citra2018_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch - citra_canary`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/citra_canary_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`3ds - RetroArch - citra`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/citra_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# Nintendo 64


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - org.mupen64plusae.v3.fzurita`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mupen64plusae.v3.fzurita/paulscode.android.mupen64plusae.SplashActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - org.mupen64plusae.v3.alpha`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mupen64plusae.v3.alpha/paulscode.android.mupen64plusae.SplashActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - org.mupen64plusae.v3.fzurita.pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mupen64plusae.v3.fzurita.pro/paulscode.android.mupen64plusae.SplashActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - paulscode.android.mupen64plusae`|False

<details>
<summary>am start argument</summary>
<br>

```
-n paulscode.android.mupen64plusae/.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 64 - mupen64plus_next_gles3`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles3_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 64 - mupen64plus_next_gles2`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 64 - parallel_n64`|True

<details>
<summary>am start argument</summary>
<br>

```
parallel_n64_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 32 - mupen64plus_next_gles3`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles3_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 32 - mupen64plus_next_gles2`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch 32 - parallel_n64`|True

<details>
<summary>am start argument</summary>
<br>

```
parallel_n64_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch - mupen64plus_next_gles3`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles3_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch - mupen64plus_next_gles2`|True

<details>
<summary>am start argument</summary>
<br>

```
mupen64plus_next_gles2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`n64 - RetroArch - parallel_n64`|True

<details>
<summary>am start argument</summary>
<br>

```
parallel_n64_libretro_android.so
```

</details>

# Nintendo DS


Name                      |Kill process|
:-------------------------|:-----------|
`nds - Drastic`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.dsemu.drastic/.DraSticActivity
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - MelonDS`|False

<details>
<summary>am start argument</summary>
<br>

```
-a me.magnum.melonds.LAUNCH_ROM
-n me.magnum.melonds/.ui.emulator.EmulatorActivity
-e uri {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - MelonDS Nightly`|True

<details>
<summary>am start argument</summary>
<br>

```
-a me.magnum.melonds.nightly.LAUNCH_ROM
-n me.magnum.melonds.nightly/me.magnum.melonds.ui.emulator.EmulatorActivity
-e uri {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`nds - MelonDS Dev (Dual Screen Fork)`|False

<details>
<summary>am start argument</summary>
<br>

```
-a me.magnum.melonds.dev.LAUNCH_ROM
-n me.magnum.melonds.dev/me.magnum.melonds.ui.emulator.EmulatorActivity
-e uri {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`nds - NooDS`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.hydra.noods/.FileBrowser
-e LaunchPath {file.path}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 64 - melonds`|True

<details>
<summary>am start argument</summary>
<br>

```
melonds_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 64 - melonds ds`|True

<details>
<summary>am start argument</summary>
<br>

```
melondsds_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 64 - desmume`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 64 - desmume2015`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume2015_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 32 - melonds`|True

<details>
<summary>am start argument</summary>
<br>

```
melonds_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 32 - desmume`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch 32 - desmume2015`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume2015_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch - melonds`|True

<details>
<summary>am start argument</summary>
<br>

```
melonds_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch - melonds ds`|True

<details>
<summary>am start argument</summary>
<br>

```
melondsds_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch - desmume`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nds - RetroArch - desmume2015`|True

<details>
<summary>am start argument</summary>
<br>

```
desmume2015_libretro_android.so
```

</details>

# Nintendo Entertainment System


Name                      |Kill process|
:-------------------------|:-----------|
`nes - com.explusalpha.NesEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.NesEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - com.androidemu.nes`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.androidemu.nes/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 64 - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 64 - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 64 - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 64 - quicknes`|True

<details>
<summary>am start argument</summary>
<br>

```
quicknes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 64 - bnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 32 - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 32 - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 32 - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 32 - quicknes`|True

<details>
<summary>am start argument</summary>
<br>

```
quicknes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch 32 - bnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch - nestopia`|True

<details>
<summary>am start argument</summary>
<br>

```
nestopia_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch - fceumm`|True

<details>
<summary>am start argument</summary>
<br>

```
fceumm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch - mesen`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch - quicknes`|True

<details>
<summary>am start argument</summary>
<br>

```
quicknes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`nes - RetroArch - bnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bnes_libretro_android.so
```

</details>

# Nintendo Satellaview


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - com.explusalpha.Snes9xPlus`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.Snes9xPlus/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 64 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch 32 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`satellaview - RetroArch - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>

# Nintendo Switch

Name                      |Kill process|
:-------------------------|:-----------|
`switch - eden`|False

<details>
<summary>am start argument</summary>
<br>

```
-n dev.eden.eden_emulator/org.yuzu.yuzu_emu.activities.EmulationActivity
-a android.nfc.action.TECH_DISCOVERED
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`switch - Skyline`|False

<details>
<summary>am start argument</summary>
<br>

```
-n skyline.emu/emu.skyline.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`switch - Strato (Official)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.stratoemu.strato/org.stratoemu.strato.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`switch - Yuzu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.yuzu.yuzu_emu/org.yuzu.yuzu_emu.activities.EmulationActivity
-a android.nfc.action.TECH_DISCOVERED
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`switch - Yuzu (early access)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.yuzu.yuzu_emu.ea/org.yuzu.yuzu_emu.activities.EmulationActivity
-a android.nfc.action.TECH_DISCOVERED
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`switch - Suyu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n dev.suyu.suyu_emu.relWithDebInfo/dev.suyu.suyu_emu.activities.EmulationActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`switch - Sudachi`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.sudachi.sudachi_emu.ea/org.sudachi.sudachi_emu.activities.EmulationActivity
-a android.nfc.action.TECH_DISCOVERED
-d {file.uri}
```

</details>

# Nintendo Wii


Name                      |Kill process|
:-------------------------|:-----------|
`gc - Dolphin handheld`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.handheld/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - Dolphin org.mm.jr fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.jr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - Dolphin org.mm.j fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.j/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - Dolphin mmjr`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - org.dolphinemu.dolphinemu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.dolphinemu/.ui.main.MainActivity
-a android.intent.action.MAIN
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - Dolphin mmjr3`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr3/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wii - Dolphin Ishiiruka`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphin.ishiirukadark/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>

# Nintendo WiiWare


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin handheld`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.handheld/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin org.mm.jr fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.jr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin org.mm.j fork`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.mm.j/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin mmjr`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - org.dolphinemu.dolphinemu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.dolphinemu/.ui.main.MainActivity
-a android.intent.action.MAIN
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin mmjr3`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.mmjr3/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wiiware - Dolphin Ishiiruka`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphin.ishiirukadark/org.dolphinemu.dolphinemu.ui.main.MainActivity
-a android.intent.action.VIEW
-e AutoStartFile {file.path}
```

</details>

# Nintendo WiiU

Name                      |Kill process|
:-------------------------|:-----------|
`wiiu - cemu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n info.cemu.cemu/.emulation.EmulationActivity 
-d {file.uri}
--activity-clear-task 
--activity-clear-top
```

</details>

# Nokia N-Gage

Name                      |Kill process|
:-------------------------|:-----------|
`ngage - eka2l1`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.github.eka2l1/.emu.EmulatorActivity
-a android.intent.action.VIEW
--activity-clear-task
--activity-clear-top
-d {file.uri}
```

</details>

# PalmOS


Name                      |Kill process|
:-------------------------|:-----------|
`palm - RetroArch 64 - mu`|True

<details>
<summary>am start argument</summary>
<br>

```
mu_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`palm - RetroArch 32 - mu`|True

<details>
<summary>am start argument</summary>
<br>

```
mu_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`palm - RetroArch - mu`|True

<details>
<summary>am start argument</summary>
<br>

```
mu_libretro_android.so
```

</details>

# PC88


Name                      |Kill process|
:-------------------------|:-----------|
`pc88 - Retroarch 64 - quasi88`|True

<details>
<summary>am start argument</summary>
<br>

```
quasi88_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc88 - Retroarch 32 - quasi88`|True

<details>
<summary>am start argument</summary>
<br>

```
quasi88_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc88 - Retroarch - quasi88`|True

<details>
<summary>am start argument</summary>
<br>

```
quasi88_libretro_android.so
```

</details>

# PC98


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch 64 - np2kai`|True

<details>
<summary>am start argument</summary>
<br>

```
np2kai_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch 64 - nekop2`|True

<details>
<summary>am start argument</summary>
<br>

```
nekop2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch 32 - np2kai`|True

<details>
<summary>am start argument</summary>
<br>

```
np2kai_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch 32 - nekop2`|True

<details>
<summary>am start argument</summary>
<br>

```
nekop2_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch - np2kai`|True

<details>
<summary>am start argument</summary>
<br>

```
np2kai_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pc98 - Retroarch - nekop2`|True

<details>
<summary>am start argument</summary>
<br>

```
nekop2_libretro_android.so
```

</details>

# PCFX


Name                      |Kill process|
:-------------------------|:-----------|
`pcfx - Retroarch 64 - beetle pcfx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pcfx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pcfx - Retroarch 32 - beetle pcfx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pcfx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pcfx - Retroarch - beetle pcfx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pcfx_libretro_android.so
```

</details>

# Philips CDi


Name                      |Kill process|
:-------------------------|:-----------|
`cdi - Retroarch 64 - same_cdi`|True

<details>
<summary>am start argument</summary>
<br>

```
same_cdi_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cdi - Retroarch 32 - same_cdi`|True

<details>
<summary>am start argument</summary>
<br>

```
same_cdi_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`cdi - Retroarch - same_cdi`|True

<details>
<summary>am start argument</summary>
<br>

```
same_cdi_libretro_android.so
```

</details>

# Philips Videopac G7400


Name                      |Kill process|
:-------------------------|:-----------|
`g7400 - RetroArch 64 - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`g7400 - RetroArch 32 - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`g7400 - RetroArch - o2em`|True

<details>
<summary>am start argument</summary>
<br>

```
o2em_libretro_android.so
```

</details>

# PICO8

Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - Infinity P8 Player`|True

<details>
<summary>am start argument</summary>
<br>

```
-n me.dt2dev.infinity/me.dt2dev.infinity.SchemeActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch 64 - fake08-arm64`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/fake08_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch 64 - retro8`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/retro8_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch 32 - fake08-arm32`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/fake08_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch 32 - retro8`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/retro8_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch - fake08-arm64`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/fake08_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico8 - RetroArch - retro8`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/retro8_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# PlayStation Portable


Name                      |Kill process|
:-------------------------|:-----------|
`psp - PPSSPP`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppsspp/.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psp - PPSSPP Gold`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppssppgold/org.ppsspp.ppsspp.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`psp - PPSSPP Legacy`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppsspplegacy/org.ppsspp.ppsspp.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psp - RetroArch 64 - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psp - RetroArch 32 - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psp - RetroArch - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>

# PlayStation Portable Minis


Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - PPSSPP`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppsspp/.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - PPSSPP Gold`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppssppgold/org.ppsspp.ppsspp.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - PPSSPP Legacy`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.ppsspp.ppsspplegacy/org.ppsspp.ppsspp.PpssppActivity
-a android.intent.action.VIEW
-c android.intent.category.DEFAULT
-d {file.uri}
-t application/octet-stream
--activity-clear-task  --activity-clear-top  --activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - RetroArch 64 - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - RetroArch 32 - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pspminis - RetroArch - ppsspp`|True

<details>
<summary>am start argument</summary>
<br>

```
ppsspp_libretro_android.so
```

</details>

# Pokemon Mini


Name                      |Kill process|
:-------------------------|:-----------|
`pokemini - RetroArch 64 - pokemini`|True

<details>
<summary>am start argument</summary>
<br>

```
pokemini_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pokemini - RetroArch 32 - pokemini`|True

<details>
<summary>am start argument</summary>
<br>

```
pokemini_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pokemini - RetroArch - pokemini`|True

<details>
<summary>am start argument</summary>
<br>

```
pokemini_libretro_android.so
```

</details>

# Quake


Name                      |Kill process|
:-------------------------|:-----------|
`quake - RetroArch 64 - tyrquake`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/tyrquake_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake - RetroArch 32 - tyrquake`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/tyrquake_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake - RetroArch - tyrquake`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/tyrquake_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# Quake II


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 64 - vitaquake2`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/vitaquake2_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 64 - vitaquake2 rogue`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/vitaquake2-rogue_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 64 - vitaquake2 xatrix`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/vitaquake2-xatrix_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 64 - vitaquake2 zaero`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/vitaquake2-zaero_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 32 - vitaquake2`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/vitaquake2_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 32 - vitaquake2 rogue`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/vitaquake2-rogue_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 32 - vitaquake2 xatrix`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/vitaquake2-xatrix_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch 32 - vitaquake2 zaero`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/vitaquake2-zaero_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch - vitaquake2`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/vitaquake2_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch - vitaquake2 rogue`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/vitaquake2-rogue_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch - vitaquake2 xatrix`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/vitaquake2-xatrix_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`quake2 - RetroArch - vitaquake2 zaero`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/vitaquake2-zaero_libretro.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
--activity-clear-task
--activity-clear-top
```

</details>

# RPGMaker


Name                      |Kill process|
:-------------------------|:-----------|
`rpgmaker - RetroArch 64 - easyrpg`|True

<details>
<summary>am start argument</summary>
<br>

```
easyrpg_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`rpgmaker - RetroArch 32 - easyrpg`|True

<details>
<summary>am start argument</summary>
<br>

```
easyrpg_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`rpgmaker - RetroArch - easyrpg`|True

<details>
<summary>am start argument</summary>
<br>

```
easyrpg_libretro_android.so
```

</details>

# ScummVM

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:-----
`scummvm - scummvm debug`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.scummvm.scummvm.debug/org.scummvm.scummvm.SplashActivity
-a android.intent.action.MAIN
-c android.intent.category.LAUNCHER
-d {tags.scummvm_id}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`scummvm - RetroArch 64 - scummvm`|True

<details>
<summary>am start argument</summary>
<br>

```
scummvm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`scummvm - RetroArch 32 - scummvm`|True

<details>
<summary>am start argument</summary>
<br>

```
scummvm_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`scummvm - RetroArch - scummvm`|True

<details>
<summary>am start argument</summary>
<br>

```
scummvm_libretro_android.so
```

</details>

# Sega 32X


Name                      |Kill process|
:-------------------------|:-----------|
`sega32x - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sega32x - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sega32x - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>

# Sega CD


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - com.explusalpha.MdEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.MdEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 64 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 64 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 32 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 32 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`segacd - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>

# Sega Game Gear


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - com.androidemu.gg`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.androidemu.gg/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - MasterGear`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.fms.mg/com.fms.emulib.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 64 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 64 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 64 - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 64 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 32 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 32 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 32 - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch 32 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`gamegear - RetroArch - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>

# Sega Genesis


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - com.explusalpha.MdEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.MdEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - com.androidemu.gens`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.androidemu.gens/.EmulatorActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 64 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 64 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 32 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 32 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesis - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>

# Sega Genesis MSU


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch 64 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch 64 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch 32 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch 32 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`genesismsu - RetroArch - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>

# Sega Master System


Name                      |Kill process|
:-------------------------|:-----------|
`master - com.explusalpha.MdEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.MdEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 64 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 64 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 64 - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 64 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 32 - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 32 - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 32 - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch 32 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch - genesis_plus_gx`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch - genesis_plus_gx_wide`|True

<details>
<summary>am start argument</summary>
<br>

```
genesis_plus_gx_wide_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch - smsplus`|True

<details>
<summary>am start argument</summary>
<br>

```
smsplus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`master - RetroArch - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>

# Sega NAOMI


Name                      |Kill process|
:-------------------------|:-----------|
`naomi - com.flycast.emulator`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`naomi - com.flycast.emulator (dev build)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.flycast.emulator/com.flycast.emulator.MainActivity
-a android.intent.action.VIEW
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`naomi - RetroArch 64 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`naomi - RetroArch 32 - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`naomi - RetroArch - flycast`|True

<details>
<summary>am start argument</summary>
<br>

```
flycast_libretro_android.so
```

</details>

# Sega Pico


Name                      |Kill process|
:-------------------------|:-----------|
`pico - RetroArch 64 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico - RetroArch 32 - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`pico - RetroArch - picodrive`|True

<details>
<summary>am start argument</summary>
<br>

```
picodrive_libretro_android.so
```

</details>

# Sega Saturn


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - YabaSanshiro 2 Pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.devmiyax.yabasanshioro2.pro/org.uoyabause.android.Yabause
-a android.intent.action.MAIN
-e org.uoyabause.android.FileNameUri {file.uri}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - YabaSanshiro 2`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.devmiyax.yabasanshioro2/org.uoyabause.android.Yabause
-a android.intent.action.MAIN
-e org.uoyabause.android.FileNameUri {file.uri}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - YabaSanshiro Pro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.uoyabause.android.pro/org.uoyabause.android.Yabause
-a android.intent.action.VIEW
-e org.uoyabause.android.FileNameEx {file.path}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - YabaSanshiro`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.uoyabause.android/org.uoyabause.android.Yabause
-a android.intent.action.VIEW
-e org.uoyabause.android.FileNameEx {file.path}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - Saturn.EMU`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.SaturnEmu/com.imagine.BaseActivity
-d {file.path}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 64 - beetle saturn`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_saturn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 64 - yabasanshiro`|True

<details>
<summary>am start argument</summary>
<br>

```
yabasanshiro_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 64 - yabause`|True

<details>
<summary>am start argument</summary>
<br>

```
yabause_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 64 - ymir`|True

<details>
<summary>am start argument</summary>
<br>

```
ymir_libretro.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 32 - beetle saturn`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_saturn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 32 - yabasanshiro`|True

<details>
<summary>am start argument</summary>
<br>

```
yabasanshiro_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch 32 - yabause`|True

<details>
<summary>am start argument</summary>
<br>

```
yabause_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch - beetle saturn`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_saturn_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch - yabasanshiro`|True

<details>
<summary>am start argument</summary>
<br>

```
yabasanshiro_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch - yabause`|True

<details>
<summary>am start argument</summary>
<br>

```
yabause_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`saturn - RetroArch - ymir`|True

<details>
<summary>am start argument</summary>
<br>

```
ymir_libretro.so
```

</details>

# Sega SG1000


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch 64 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch 64 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
bluemsx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch 32 - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch 32 - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
bluemsx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch - gearsystem`|True

<details>
<summary>am start argument</summary>
<br>

```
gearsystem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`sg1000 - RetroArch - bluemsx`|True

<details>
<summary>am start argument</summary>
<br>

```
bluemsx_libretro_android.so
```

</details>

# Sharp X1


Name                      |Kill process|
:-------------------------|:-----------|
`x1 - RetroArch 64 - x1`|True

<details>
<summary>am start argument</summary>
<br>

```
x1_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`x1 - RetroArch 32 - x1`|True

<details>
<summary>am start argument</summary>
<br>

```
x1_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`x1 - RetroArch - x1`|True

<details>
<summary>am start argument</summary>
<br>

```
x1_libretro_android.so
```

</details>

# Sharp X68000


Name                      |Kill process|
:-------------------------|:-----------|
`x68000 - RetroArch 64 - px68k`|True

<details>
<summary>am start argument</summary>
<br>

```
px68k_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`x68000 - RetroArch 32 - px68k`|True

<details>
<summary>am start argument</summary>
<br>

```
px68k_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`x68000 - RetroArch - px68k`|True

<details>
<summary>am start argument</summary>
<br>

```
px68k_libretro_android.so
```

</details>

# Sony PlayStation


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Duckstation`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.github.stenzek.duckstation/.EmulationActivity
-e bootPath {file.uri} 
--ez resumeState 0 
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Duckstation (Legacy)`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.github.stenzek.duckstation/.EmulationActivity
-e bootPath {file.path} 
--ez resumeState 0 
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - FPse`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.emulator.fpse/.Main 
-a android.intent.action.VIEW
-d {file.path} 
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - FPse64`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.emulator.fpse64/.Main 
-a android.intent.action.VIEW
-d {file.path} 
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - ePSXe`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.epsxe.ePSXe/.ePSXe 
-a android.intent.action.MAIN 
-e com.epsxe.ePSXe.isoName {file.path} 
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch 64 - beetle psx hw`|True

<details>
<summary>am start argument</summary>
<br>

```
 -n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/mednafen_psx_hw_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
-e QUITFOCUS
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch 64 - beetle psx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.aarch64/cores/mednafen_psx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
-e QUITFOCUS 
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 64 - duckstation`|True

<details>
<summary>am start argument</summary>
<br>

```
duckstation_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 64 - pcsx_rearmed`|True

<details>
<summary>am start argument</summary>
<br>

```
pcsx_rearmed_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 64 - swanstation`|True

<details>
<summary>am start argument</summary>
<br>

```
swanstation_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch 32 - beetle psx hw`|True

<details>
<summary>am start argument</summary>
<br>

```
 -n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/mednafen_psx_hw_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
-e QUITFOCUS
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch 32 - beetle psx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch.ra32/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch.ra32/cores/mednafen_psx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.ra32/files/retroarch.cfg
-e QUITFOCUS 
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 32 - duckstation`|True

<details>
<summary>am start argument</summary>
<br>

```
duckstation_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 32 - pcsx_rearmed`|True

<details>
<summary>am start argument</summary>
<br>

```
pcsx_rearmed_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch 32 - swanstation`|True

<details>
<summary>am start argument</summary>
<br>

```
swanstation_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch - beetle psx hw`|True

<details>
<summary>am start argument</summary>
<br>

```
 -n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/mednafen_psx_hw_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
-e QUITFOCUS
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - Retroarch - beetle psx`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.retroarch/com.retroarch.browser.retroactivity.RetroActivityFuture
-e ROM {file.path}
-e LIBRETRO /data/data/com.retroarch/cores/mednafen_psx_libretro_android.so
-e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg
-e QUITFOCUS 
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch - duckstation`|True

<details>
<summary>am start argument</summary>
<br>

```
duckstation_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch - pcsx_rearmed`|True

<details>
<summary>am start argument</summary>
<br>

```
pcsx_rearmed_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`psx - RetroArch - swanstation`|True

<details>
<summary>am start argument</summary>
<br>

```
swanstation_libretro_android.so
```

</details>

# Sony PlayStation 2


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - Aethersx2`|True

<details>
<summary>am start argument</summary>
<br>

```
-n xyz.aethersx2.android/.EmulationActivity
-a android.intent.action.MAIN
-e bootPath {file.uri}
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - Aethersx2 Turnip`|True

<details>
<summary>am start argument</summary>
<br>

```
-n xyz.aethersx2.custom/.EmulationActivity
-a android.intent.action.MAIN
-e bootPath {file.uri}
--activity-clear-task 
--activity-clear-top 
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - NetherSX2 Turnip`|True

<details>
<summary>am start argument</summary>
<br>

```
-n xyz.aethersx2.tturnip/xyz.aethersx2.android.EmulationActivity
-a android.intent.action.MAIN
-e bootPath {file.uri}
--activity-clear-task 
--activity-clear-top 
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - NetherSX2 Turnip (Classic)`|True

<details>
<summary>am start argument</summary>
<br>

```
-n xyz.aethersx2.cturnip/xyz.aethersx2.android.EmulationActivity
-a android.intent.action.MAIN
-e bootPath {file.uri}
--activity-clear-task 
--activity-clear-top 
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - ARMSX2`|True

<details>
<summary>am start argument</summary>
<br>

```
-n come.nanodata.armsx2/kr.co.iefriends.pcsx2.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task 
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - ARMSX2 (Nightly)`|True

<details>
<summary>am start argument</summary>
<br>

```
-n come.nanodata.armsx2.debug/kr.co.iefriends.pcsx2.activities.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task 
--activity-clear-top 
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - EmuCoreX`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.sbro.emucorex/.MainActivity
-a com.sbro.emucorex.action.LAUNCH_GAME
--es com.sbro.emucorex.extra.GAME_PATH {file.uri}
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - RetroArch 64 - play`|True

<details>
<summary>am start argument</summary>
<br>

```
play_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - RetroArch 32 - play`|True

<details>
<summary>am start argument</summary>
<br>

```
play_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ps2 - RetroArch - play`|True

<details>
<summary>am start argument</summary>
<br>

```
play_libretro_android.so
```

</details>

# Sony PlayStation Vita

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`vita - vita3k`|False|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.vita3k.emulator/org.vita3k.emulator.Emulator
--esa AppStartParameters 
-r,{tags.vita_game_id}
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`vita - vita3k zx`|False|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.vita3k.emulator.ikhoeyZX/org.vita3k.emulator.Emulator
--esa AppStartParameters 
-r,{tags.vita_game_id}
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`vita - EmuCoreV`|False|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.sbro.emucorev/.core.vita.Emulator
-a com.sbro.emucorev.action.LAUNCH
--es titleId {tags.vita_game_id}
```

</details>

# SuperGrafx


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - com.PceEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.PceEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch 64 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch 64 - mednafen_supergrafx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supergrafx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch 32 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch 32 - mednafen_supergrafx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supergrafx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supergrafx - RetroArch - mednafen_supergrafx`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supergrafx_libretro_android.so
```

</details>

# Super Nintendo Entertainment System


Name                      |Kill process|
:-------------------------|:-----------|
`snes - com.explusalpha.Snes9xPlus`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.Snes9xPlus/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - higan_sfc`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - higan_sfc_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes2014_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes2014_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes2014_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes_cplusplus98`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_cplusplus98_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes_mercury_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes_mercury_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - bsnes_mercury_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 64 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - higan_sfc`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - higan_sfc_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes2014_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes2014_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes2014_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes_cplusplus98`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_cplusplus98_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes_mercury_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes_mercury_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - bsnes_mercury_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch 32 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - higan_sfc`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - higan_sfc_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
higan_sfc_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - mednafen_supafaust`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_supafaust_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - mednafen_snes`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_snes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - snes9x2002`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2002_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - snes9x2005_plus`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_plus_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - snes9x2005`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2005_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - snes9x2010`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x2010_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes2014_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes2014_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes2014_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes2014_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes_cplusplus98`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_cplusplus98_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes_mercury_accuracy`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_accuracy_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes_mercury_balanced`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_balanced_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - bsnes_mercury_performance`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_mercury_performance_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snes - RetroArch - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>

# Super Nintendo Entertainment System MSU1


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - com.explusalpha.Snes9xPlus`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.explusalpha.Snes9xPlus/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 64 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 64 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 64 - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 64 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 32 - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 32 - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 32 - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch 32 - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch - snes9x`|True

<details>
<summary>am start argument</summary>
<br>

```
snes9x_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch - bsnes`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch - bsnes_hd_beta`|True

<details>
<summary>am start argument</summary>
<br>

```
bsnes_hd_beta_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`snesmsu1 - RetroArch - mesen-s`|True

<details>
<summary>am start argument</summary>
<br>

```
mesen-s_libretro_android.so
```

</details>

# TIC80


Name                      |Kill process|
:-------------------------|:-----------|
`tic80 - RetroArch 64 - tic80`|True

<details>
<summary>am start argument</summary>
<br>

```
tic80_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tic80 - RetroArch 32 - tic80`|True

<details>
<summary>am start argument</summary>
<br>

```
tic80_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tic80 - RetroArch - tic80`|True

<details>
<summary>am start argument</summary>
<br>

```
tic80_libretro_android.so
```

</details>

# Trifore

Name                      |Kill process|
:-------------------------|:-----------|
`triforce - Dolphin`|False

<details>
<summary>am start argument</summary>
<br>

```
-n org.dolphinemu.dolphinemu/.ui.main.MainActivity
-a android.intent.action.MAIN
-e AutoStartFile {file.uri}
```

</details>

# TurboGrafx 16


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - com.PceEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.PceEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch 64 - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch 64 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch 32 - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch 32 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tg16 - RetroArch - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>

# TurboGrafx CD


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - com.PceEmu`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.PceEmu/com.imagine.BaseActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch 64 - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch 64 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch 32 - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch 32 - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch - mednafen_pce_fast`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_fast_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`tgcd - RetroArch - mednafen_pce`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_pce_libretro_android.so
```

</details>

# Uzebox


Name                      |Kill process|
:-------------------------|:-----------|
`uzebox - RetroArch 64 - uzem`|True

<details>
<summary>am start argument</summary>
<br>

```
uzem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`uzebox - RetroArch 32 - uzem`|True

<details>
<summary>am start argument</summary>
<br>

```
uzem_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`uzebox - RetroArch - uzem`|True

<details>
<summary>am start argument</summary>
<br>

```
uzem_libretro_android.so
```

</details>

# VC4000

Name                      |Kill process|
:-------------------------|:-----------|
`vc4000- DroidArcadia`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.amigan.droidarcadia/.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
-t application/zip
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`vc4000 - RetroArch 64 - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`vc4000 - RetroArch - mess`|True

<details>
<summary>am start argument</summary>
<br>

```
mess_libretro_android.so
```

</details>


# Vectrex


Name                      |Kill process|
:-------------------------|:-----------|
`vectrex - RetroArch 64 - vecx`|True

<details>
<summary>am start argument</summary>
<br>

```
vecx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`vectrex - RetroArch 32 - vecx`|True

<details>
<summary>am start argument</summary>
<br>

```
vecx_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`vectrex - RetroArch - vecx`|True

<details>
<summary>am start argument</summary>
<br>

```
vecx_libretro_android.so
```

</details>

# VIC-20

Name                      |Kill process|
:-------------------------|:-----------|
`vic20 - RetroArch 64 - vice_xvic`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xvic_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`vic20 - RetroArch 32 - vice_xvic`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xvic_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`vic20 - RetroArch - vice_xvic`|True

<details>
<summary>am start argument</summary>
<br>

```
vice_xvic_libretro_android.so
```

</details>

# Video Player


Name                      |Kill process|
:-------------------------|:-----------|
`videos - VLC for Android`|True

<details>
<summary>am start argument</summary>
<br>

```
-n org.videolan.vlc/org.videolan.vlc.gui.video.VideoPlayerActivity
-a android.intent.action.VIEW
-d {file.path} 
--activity-clear-task
--activity-clear-top
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`videos - mpv-android`|True

<details>
<summary>am start argument</summary>
<br>

```
-n is.xyz.mpv/is.xyz.mpv.MPVActivity
-a android.intent.action.VIEW
-d {file.uri} 
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`videos - MXPlayer (Ad-sipported)`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.mxtech.videoplayer.ad/.ActivityScreen
-a android.intent.action.VIEW
-d {file.path} 
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`videos - MXPlayer Pro`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.mxtech.videoplayer.pro/.ActivityScreen
-a android.intent.action.VIEW
-d {file.path} 
--activity-clear-task
--activity-clear-top
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`videos - RetroArch 64 - ffmpeg`|True

<details>
<summary>am start argument</summary>
<br>

```
ffmpeg_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`videos - RetroArch 32 - ffmpeg`|True

<details>
<summary>am start argument</summary>
<br>

```
ffmpeg_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`videos - RetroArch - ffmpeg`|True

<details>
<summary>am start argument</summary>
<br>

```
ffmpeg_libretro_android.so
```

</details>

# Virtual Boy


Name                      |Kill process|
:-------------------------|:-----------|
`virtualboy - vvs`|False

<details>
<summary>am start argument</summary>
<br>

```
-n com.simongellis.vvb/com.simongellis.vvb.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`virtualboy - RetroArch 64 - mednafen_vb`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_vb_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`virtualboy - RetroArch 32 - mednafen_vb`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_vb_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`virtualboy - RetroArch - mednafen_vb`|True

<details>
<summary>am start argument</summary>
<br>

```
mednafen_vb_libretro_android.so
```

</details>

# WASM4


Name                      |Kill process|
:-------------------------|:-----------|
`wasm4 - RetroArch 64 - wasm4`|True

<details>
<summary>am start argument</summary>
<br>

```
wasm4_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wasm4 - RetroArch 32 - wasm4`|True

<details>
<summary>am start argument</summary>
<br>

```
wasm4_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wasm4 - RetroArch - wasm4`|True

<details>
<summary>am start argument</summary>
<br>

```
wasm4_libretro_android.so
```

</details>

# Watara Supervision


Name                      |Kill process|
:-------------------------|:-----------|
`supervision - Retroarch 64 - Potator`|False

<details>
<summary>am start argument</summary>
<br>

```
potator_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supervision - Retroarch 32 - Potator`|False

<details>
<summary>am start argument</summary>
<br>

```
potator_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`supervision - Retroarch - Potator`|False

<details>
<summary>am start argument</summary>
<br>

```
potator_libretro_android.so
```

</details>

# Windows

Name                      |Kill process|
:-------------------------|:-----------|
`windows - Winlator CMod`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.winlator/.XServerDisplayActivity
-e shortcut_path {file.path}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`windows - Winlator CMod Proot`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.cmodded.winlator/com.winlator.XServerDisplayActivity
-e shortcut_path {file.path}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`windows - MiceWin`|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.micewine.emu/com.micewine.emu.activities.MainActivity
-e exePath {file.path}
--activity-clear-task
--activity-clear-top
--activity-no-history
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:---|
`windows - GameNative (GOG)`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-a app.gamenative.LAUNCH_GAME
-n app.gamenative/.MainActivity
--ei app_id {tags.gog}
--es game_source GOG
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:---|
`windows - GameNative (EpicGames)`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-a app.gamenative.LAUNCH_GAME
-n app.gamenative/.MainActivity
--ei app_id {tags.epicgames}
--es game_source EPIC
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:---|
`windows - GameNative (CustomGame)`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-a app.gamenative.LAUNCH_GAME
-n app.gamenative/.MainActivity
--ei app_id {tags.customgame}
--es game_source CUSTOM_GAME
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:---|
`windows - GameNative (Steam)`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-a app.gamenative.LAUNCH_GAME
-n app.gamenative/.MainActivity
--ei app_id {tags.steamappid}
--es game_source STEAM
```

</details>

# WonderSwan


Name                      |Kill process|
:-------------------------|:-----------|
`ws - Retroarch 64 - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ws - Retroarch 32 - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`ws - Retroarch - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>

# WonderSwan Color


Name                      |Kill process|
:-------------------------|:-----------|
`wsc - Retroarch 64 - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wsc - Retroarch 32 - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`wsc - Retroarch - Beetle Cygne`|False

<details>
<summary>am start argument</summary>
<br>

```
mednafen_wswan_libretro_android.so
```

</details>

# Xbox Game Pass

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`XBPlay - Remote Play`|False|True

<details>
<summary>am start argument</summary>
<br>

```
-a xcloudstart
-n com.studio08.xbgamestream/com.studio08.xbgamestream.PWAMainMenuActivity
--es titleId {tags.titleId}
```

</details>


# ZX81


Name                      |Kill process|
:-------------------------|:-----------|
`zx81 - RetroArch 64 - 81`|True

<details>
<summary>am start argument</summary>
<br>

```
81_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`zx81 - RetroArch 32 - 81`|True

<details>
<summary>am start argument</summary>
<br>

```
81_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`zx81 - RetroArch - 81`|True

<details>
<summary>am start argument</summary>
<br>

```
81_libretro_android.so
```

</details>

# ZX Spectrum


Name                      |Kill process|
:-------------------------|:-----------|
`zxspectrum - RetroArch 64 - fuse`|True

<details>
<summary>am start argument</summary>
<br>

```
fuse_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`zxspectrum - RetroArch 32 - fuse`|True

<details>
<summary>am start argument</summary>
<br>

```
fuse_libretro_android.so
```

</details>


Name                      |Kill process|
:-------------------------|:-----------|
`zxspectrum - RetroArch - fuse`|True

<details>
<summary>am start argument</summary>
<br>

```
fuse_libretro_android.so
```

</details>

# XBox360

Name                      |Kill process|
:-------------------------|:-----------|
`xbox360 - ax360e`|false

<details>
<summary>am start argument</summary>
<br>

```
-n aenu.ax360e/aenu.ax360e.EmulatorActivity
-a aenu.intent.action.AX360E
-e game_uri {file.uri}
```

</details>

Name                      |Kill process|
:-------------------------|:-----------|
`xbox360 - ax360e (Free)`|false

<details>
<summary>am start argument</summary>
<br>

```
-n aenu.ax360e.free/aenu.ax360e.EmulatorActivity
-a aenu.intent.action.AX360E
-e game_uri {file.uri}
```

</details>

# Test Platforms

## Magic DosBox

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`Magic DosBox Lite`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-n bruenor.magicbox.free/bruenor.magicbox.free.uiGameStarterActivity
-e intent_msg1 {tags.game_id}
```

</details>

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`Magic DosBox`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-n bruenor.magicbox/bruenor.magicbox.uiGameStarterActivity
-e intent_msg1 {tags.game_id}
```

</details>

## Moonlight Game Streaming

Name                      |Kill process|[DPT](https://github.com/TapiocaFox/Daijishou/blob/main/docs/daijishou_player_template.md)
:-------------------------|:-----------|:--
`moonlight`|True|True

<details>
<summary>am start argument</summary>
<br>

```
-n com.limelight/com.limelight.ShortcutTrampoline
--es UUID UUIDHERE
--es AppId {tags.moonlight_id}
```

</details>
