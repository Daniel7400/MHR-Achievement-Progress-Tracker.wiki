### 1. How do I install the mod?
This mod has 2 hard dependencies, both of which must already be installed for this mod to work.
* [REFramework](https://www.nexusmods.com/monsterhunterrise/mods/26)
* [REFramework Direct2D](https://www.nexusmods.com/monsterhunterrise/mods/134)

1. Install [REFramework](https://www.nexusmods.com/monsterhunterrise/mods/26).
2. Install [REFramework Direct2D](https://www.nexusmods.com/monsterhunterrise/mods/134).
3. Download [this mod](https://www.nexusmods.com/monsterhunterrise/mods/3169) from Nexus Mods.
4. I personally recommend using [Fluffy Mod Manager](https://www.nexusmods.com/monsterhunterrise/mods/7) to manage the actual installation. If you choose to manually extract the files and install them yourself, refer to the next section in regards to the correct location of the mod.

***

### 2. How do I manually install the mod?
This is not recommended, but if you really want to manually install the files simply extract the contents into your game folder: `.../MonsterHunterRise/`

There should be no file conflicts besides maybe some font files, which you can ignore since they should be the same file.

***

### 3. What files are included with the mod? / Where are the files for this mod?
You can see the full tree of files that are included with the mod below.

```
📦reframework
 ┣📂autorun
 ┃ ┣📜achievement_progress_tracker.lua
 ┃ ┗📂Achievement_Progress_Tracker
 ┃   ┣📜config_manager.lua
 ┃   ┣📜constants.lua
 ┃   ┣📜draw_manager.lua
 ┃   ┣📜language_manager.lua
 ┃   ┣📜sdk_manager.lua
 ┃   ┣📜tracking_manager.lua
 ┃   ┣📜ui_manager.lua
 ┃   ┣📂classes
 ┃   ┃ ┗📜achievement_tracker.lua
 ┃   ┗📂extensions
 ┃     ┣📜d2d_extensions.lua
 ┃     ┣📜imgui_extensions.lua
 ┃     ┣📜math_extensions.lua
 ┃     ┣📜sdk_extensions.lua
 ┃     ┗📜table_extensions.lua
 ┣📂data
 ┃ ┗📂Achievement_Progress_Tracker
 ┃   ┗📂languages
 ┃     ┣ 📜de-DE.json
 ┃     ┣ 📜el-GR.json
 ┃     ┣ 📜en-US.json
 ┃     ┣ 📜es-MX.json
 ┃     ┣ 📜fr-FR.json
 ┃     ┣ 📜ja-JP.json
 ┃     ┣ 📜ko-KR.json
 ┃     ┣ 📜pt-BR.json
 ┃     ┣ 📜ru-RU.json
 ┃     ┣ 📜th-TH.json
 ┃     ┣ 📜vi-VN.json
 ┃     ┗ 📜zh-CN.json
 ┣📂fonts
 ┃ ┣ 📜NotoSans-Bold.otf
 ┃ ┣ 📜NotoSansKR-Bold.otf
 ┃ ┣ 📜NotoSansSC-Bold.otf
 ┃ ┣ 📜NotoSansThai-Bold.otf
 ┃ ┗ 📜OFL.txt
 ┗📂images
   ┗📂Achievement_Progress_Tracker
     ┣🖼️1d3f00d8ad0ce2e6ad17d8982b8f2bba08fbb818.jpg
     ┣🖼️2cf0d44a81c431cff3d5e045e001d8d9a6b9d5d1.jpg
     ┣🖼️12c28189df096e6d1d4a913936d77431635a0d5a.jpg
     ┣🖼️51ff886f1f521f776b3133288f13aa7ceff3f6ee.jpg
     ┣🖼️651ae29f3cc7b5c594ebf4d0c4a9c21ea071f1ec.jpg
     ┣🖼️26496d8203a5f58878194a9a1b8757cfad4df140.jpg
     ┣🖼️b32d311bcfe2e40af789c1806716b512fb1ac7f7.jpg
     ┗🖼️fc85009f4ba5ff9b9f6e81ec63f04942a2512bb7.jpg
```

***

### 4. Where is the config file located?
You can find the config file here: `.../MonsterHunterRise/reframework/data/Achievement_Progress_Tracker`

***

### 5. Where are the language files located?
You can find the language files here: `.../MonsterHunterRise/reframework/data/Achievement_Progress_Tracker/languages`

***

### 6. Where are the font files located?
You can find the font files here: `.../MonsterHunterRise/reframework/fonts`

***

### 7. Where are the image files located?
You can find the font files here: `.../MonsterHunterRise/reframework/images/Achievement_Progress_Tracker/languages`

***

### 8. Can I change the way the mod looks or behaves?
Yes! There are a bunch of options in the REFramework UI mod menu that can change the look of the mod as well as how it behaves. See more on the [Configuration](Configuration) wiki page.

***

### 9. Can I change the text or translations?
Yes! This mod uses language resource files to load and display all the text in the menus and notifications. All languages other than English have been machine translated with Google Translate so it's very likely they not the best translations. See more on the [Language](Language) wiki page.