# AM Start Cheat Sheet

* Examples used are not used for everything and completely made up. Read the original apps documentation for options that can actually be used.

Option|Info|Example 1|Example 2|
:-----|:---|:--------|:--------
`-n`|component to start|`-n com.example.test/com.example.test.MainActivity`|`-n com.example.test/.MainActivity`
`-a`|action that's performed|`-a android.intent.action.VIEW`|`-a android.intent.category.LAUNCHER`
`-d`|data that's passed|`-d {file.path}`|`-d {file.uri}`
`-e`|extra key (extra value) that's passed|`-e ROM {file.path}`|`-e GamePath {file.uri}`
`--es`|extra key (string value) that's passed|`--es UUID MICRO-WAVE-ED-BANA-NA`|`--es PCName CHICKEN-TENDERS`
`--ez`|extra key (boolean value) that's passed|`--ez resumeState 0`|`--ez resumeState 1`
`--activity-clear-task`|Clears current activity|
`--activity-clear-top`|Brings activity to top|

## AM Start Example

```
-n com.example.test/.MainActivity
-a android.intent.action.VIEW
-d {file.uri}
--activity-clear-task
--activity-clear-top
```

# How to find component activity

There's various ways to find out the activity you need to launch

## Daijishou

> Daijishou > Apps tab > Touch & Hold App > Activities > Tap activity to copy

## ADB

Step #|Step|Type/Info/Link
:-----|:---|:-------------|
1|Enable developer settings & USB debugging|[How-to enable USB debugging](https://developer.android.com/tools/adb#Enabling)
2|Plug device in to computer via USB|
3|Download & extract adb.exe|[Download](https://developer.android.com/tools/adb)
4|Open cmd/terminal in the folder of the adb.exe & type|`adb.exe adb start-server`
5|Confirm USB debugging on the device|
6|Launch emulator/app & game/file on the device|
7|Now type the following in the cmd/terminal|`adb.exe shell dumpsys window \| findstr "mCurrentFocus"`
8|Copy the activity 

# Creating Players

* There's two ways to create players for Daijishou

## Daijishou Player creator

> Daijishou > Settings > Library > Add a Player

* Fill in the details & Save:

Option|Field
:-----|:----
Player Name|Name of player
Player am start arguments|The start argument that will be passed
Player accepted filename regex|The files that will be searched
Kill package processes before am start|Enable/Disable killing the package

* Example

Option|Field
:------|:------
Player Name|test - Test Player
Player am start arguments|-n com.example.test/.MainActivity -a android.intent.action.VIEW -d {file.uri} --activity-clear-task--activity-clear-top
Player accepted filename regex|`^(.*)\.(?:zip\|7z\|rar)$`
Kill package processes before am start|Enabled

## Daijishou Platform JSON

* You can find the official platform json files [here](../../Daijishou/tree/main/platforms)
* First you need to create the platform and information about it

Tag|Example/Toggle|Info
:--|:-------------|:---
databaseVersion|`14`|
revisionNumber|`1`|This is tied to the index.json and used to properly update platform
name|`Example`|Players Name
uniqueId|`example`|This is tied to the index.json and used to properly update platform
shortname|`example`|What shows up on the lower third of the platforms tab
description|`null`|Unused for now
acceptedFilenameRegex|`^(?!(?:\\._\|\\.).*).*$`|Can be used in conjunction with player regex
scraperSourceList||Used for scrapeing
boxArtAspectRatioId|`0`|
useCustomBoxArtAspectRatio|`false`|
screenAspectRatioId|`0`|
useCustomScreenAspectRatio|`false`|
customScreenAspectRatio|`null`|
retroAchievementsAlias||
retroAchievementsSystemId||
extra||Unused for now

* Next you need you playerList:

Tag|Example/Toggle|Info
:--|:-------------|:---
name|`Player Name Example`|
uniqueId"|`example.id`|This is tied to the index.json and used to properly update players
description|`Example description`|Unused for now
acceptedFilenameRegex|`^(.*)\\.(?:example)$`|What the player searches when syncing
amStartArguments| `-n com.example.test/.MainActivity\n -a android.intent.action.VIEW\n -d {file.uri}\n --activity-clear-task\n --activity-clear-top` |\n is used for line breaks for easier viewing within app|
killPackageProcesses|`true`|
killPackageProcessesWarning|`true`|
extra||Unused for now


<details>
<summary>Example json</summary>
<br>

```
{
    "databaseVersion": 14,
    "revisionNumber": 1,
    "platform": {
      "name": "Example",
      "uniqueId": "example",
      "shortname": "example",
      "description": null,
      "acceptedFilenameRegex": "^(?!(?:\\._|\\.).*).*$",
      "scraperSourceList": [],
      "boxArtAspectRatioId": 0,
      "useCustomBoxArtAspectRatio": false,
      "customBoxArtAspectRatio": null,
      "screenAspectRatioId": 0,
      "useCustomScreenAspectRatio": false,
      "customScreenAspectRatio": null,
      "retroAchievementsAlias": "Example",
      "retroAchievementsSystemId": 99,
      "extra": ""
    },
    "playerList": [
    {
      "name": "Player Name Example",
      "uniqueId": "example.id",
      "description": "Example description",
      "acceptedFilenameRegex": "^(.*)\\.(?:example)$",
      "amStartArguments": "-n com.example.test/.MainActivity\n -a android.intent.action.VIEW\n -d {file.uri}\n --activity-clear-task\n --activity-clear-top",
      "killPackageProcesses": true,
      "killPackageProcessesWarning": true,
      "extra": ""
    }
  ]
}
```
</details>