### Change Logs

#### 1.5.0 (2026.12.14)

- Fix: Animation behaves abnormally in some case after lyrics playing window opened
- Fix: In version 1.3.0, there is a feature that window will become less transparent at some condition; There's a visual bug while window is resizing, that less transparent color is not applied to window
- Fix: Plugin's local hotkey does not register properly
- Optimize: Change appearance of active preset indicator on lyrics playing window, and it also supports to switch presets now
- Localization: Update Indonesia localization to latest (by @naturbrilian)
- Chore: no longer targeting .NET 8

#### 1.5.0-rc.3 (2026.11.24)

- Feat: Add sub-menuitems to "Floating Lyrics" menu item on AIMP's main menu, allows to:
    - Create new window
    - Close all windows
    - Open presets & preferences window
- Optimize: Plugin's option frame within AIMP's preferences dialog

#### 1.5.0-rc.2 (2026.11.22)

- Fix(#13): Embedded lyrics were not loaded with the refactoring of lyrics obtaining logic while implementing multiple window feature

#### 1.5.0-rc.1 (2026.11.21)

- Feat(#8): Multiple lyrics playing windows feature is now implemented!
    - You can easily create new lyrics playing windows with "Floating Lyrics" menu item on AIMP's main menu
    - Preference window also has a button for that
- Feat: Implement preference presets —— I think this is quite a convenient feature to have if user would like to switch among their pre-configured preferences quickly.
    - A preference preset, as its name suggests, stores a set of preferences user configured.
    - Each lyrics playing window can only bind to 1 preset, user can toggle presets freely on each window's context menu
    - Preference window now implemented as a presets manager in which you can edit presets' preference and add, duplicate or remove presets
    - Allows to conveniently apply a preset to all windows
- Feat: Drop "Enable/Disable Resizing" on lyrics playing windows' context menu, now windows can be resized out of the box easily
- Fix(#12): Lyrics playing window and preference window did not remember their positions across multiple screens
- Other code refactors, optimizations, minor bug fixes and maintenance

#### 1.4.0-rc.3 / 1.4.0 (2026.09.27)

- Feat: Plugin's local hotkeys will now work
    - Lyrics editor's 3 hotkeys now defaults to register locally
    - Lyrics playing window click-through hotkey must still be global in order to work
    - A single letter key stroke(e.g. 'A' key) registered locally will not work due to limitation by underlying WPF framework: please always resort to `F1 ~ F12` keys or modifier keys when setting local hot key
    - Local hotkeys may not take affect immediately after modifying them in AIMP's preference window, which is due to temporary lacking of plugin API features provided by AIMP to aware if hotkey configurations have been changed, please restart AIMP if that happens. I may contact Artem to add support for this.
- Fix: In rare case lyrics playing window may fail to load lyrics player properly due to some race condition
- Other minor optimizations

#### 1.4.0-rc.2 (2026.09.14)

- Fix: Plugin does not respect absolute path in "AIMP's Preferences - Player - Additional Information - Lyrics" section

#### 1.4.0-rc.1 (2026.09.12)

> This is an accumulated pre-release version that brings a few enhancements, fixes and code refactors committed past month.

- Feat: Lyrics editor now also caches metadata(e.g. artist) information while editing
- Feat: Add a preference to ignore empty lyrics lines
    - The preference can be set separately among different play styles
    - Two-Line play style enabled this by default because it should be more acceptable behavior
- Feat: Allows to change character encoding used for reading lyrics files
    - It can be accessed via lyrics playing window's context menu
    - It also supports setting per-file
- Optimize: Majority part of plugin's translation now changes immediately after user changes AIMP's language
- Optimize: Plugin's theme color now changes immediately after user changes AIMP's theme color
- Optimize: Better with plugin windows' closing behavior when AIMP exits
- Fix: Some fonts(like 幼圆YouYuan) failed to render their bold variation
- Fix: Horizontal scroll play style's fade in/out appearance is incorrectly affected by text shadow
- Fix(#11): The switch on preference window to toggle lyrics playing window will cause exception if user toggled on/off quickly
- Refactor: Whole lyrics player window implementation, prepare for multi-window feature(#8)
- Chore: Removes lyrics editor's icon from AIMP's context menu, as it renders not well under different themes and skins
- Other minor optimizations and fixes

#### 1.3.4 (2026.08.16)

- Feat: Introduce dark/light theme for sub-windows(preference window and etc.), currently it follows AIMP's night mode preference
- Feat(windows 11 only): Sub-windows now set mica backdrop as default, on windows 10, it falls back to pure color
- Feat: Ever annoyed by the fact that lyrics playing window will reload after preference applied? Good news is, since this release, only partial preferences will trigger the reloading(which is necessary)
- Feat: Add "toggle click-through" on lyrics playing window's context menu
- Fix: Incorrect position calculation when two-line placement is "center"
- Fix: Plugin crashes if user closes lyrics playing window while preference window is also open
- Optimize: As automation tests go further, crash is spotted on a fresh new windows installation, that's because a basic Visual C++ Redistributable installation is still required, to get away trouble installing it, plugin has included required dlls(msvcp*.dll and vcruntime*.dll), for technical information, please refer to https://learn.microsoft.com/en-us/cpp/windows/determining-which-dlls-to-redistribute?view=msvc-170
- Chore(dep): Upgrade "Microsoft.Web.WebView2" to 1.0.4129.50
- Chore: change lyrics playing window's default background to black, which in my opinion looks better
- Other minor optimizations and fixes

#### 1.3.3.1 (2026.08.10)

- Fix: Add back missing lyrics scroll window resizing resources before v1.3.3, they are accidentally removed by me while enhancing WPF.UI related resources in v1.3.3

#### 1.3.3 (2026.08.08)

> This is majorly a maintenance version which introduces UI automation tests, which helps identify bugs.

- Feat: Happy to announce that plugin's brand icon is finally added, which is designed by **杨桃 Yiting**
- Feat: Add about dialog, so there is a place to show plugin's icon and credits
- Feat: Preference window now adds "reset to default" buttons for each group
- Feat: Add localization file entries for Lyrics Editor
- Feat: Add a preference to configure text alignment for multi-language lyrics
- Feat: Add a preference to configure two-line placement(center, left-right or right-left) for Two-line play style, thus "two-line reverse" preference is dropped
- Feat: Aware of precise lyrics(or enhanced lyrics with A2 extension), precise timestamps will only be removed at current version, (in future version, karaoke mode will add support for it)
- Fix: Fade duration preference not being applied immediately when "Apply" button is clicked
- Optimize (Better with lyrics playing window positioning): reset itself back to edge of screen instead of center screen if its position is out of screen when startup
- Optimize (Preference Saving logic): Preference with default value no longer writes to "AIMP.ini"
- Other minor optimizations and fixes

#### 1.3.2.1 (2026.07.23)

- Fix(#10, AIMP6): Plugin's newly added gatekeeper layer failed to load underlying .NET plugin on AIMP6
- Feat(#9): Add Indonesian Localization (by @naturbrilian)

#### 1.3.2 (2026.07.19)

> Since this version, plugin will be mainly dispatched as `.aimppack` formats, to get plugin files without installation, rename it to `.zip`.

- Feat: Add a preference to control non-synchronized lyrics playing behavior, user can choose to stack such lyrics vertically(default behavior) or horizontally, play with current play style(old behavior), or even do not show them at all (Suggested by many people including Soolo and Kenji Wolfgang)
- Fix: Under karaoke mode, some font text gets incorrectly truncated at the edge, e.g. character `g`'s tail gets truncated on some fonts
- Fix: Incorrect theme color under AIMP 6
- Optimize: Lyrics Editor now reads non-synchronized lyrics
- Optimize: Add a gatekeeper layer which prevents plugin from crashing if corresponding .NET Desktop Runtime is not installed or plugin confliction occurs, a notification will be displayed at that time, which is friendly for new users
- Add(CI): As .NET 8 will soon reach its end-of-support date, plugin files targeting .NET 10 is added since this release. It is recommended to install .NET Desktop Runtime 10 and use corresponding plugin files
- Optimize: Dispose webview process completely if user closes lyrics playing window
- Other minor optimizations

#### 1.3.1 (2026.07.05)

- Feat(#7): Allow "Fade Animation Max Duration" preference of One Line Fade-In-Out play style able to be set down to 0, at that time, lyrics player acts like movie subtitle player (Suggested by **@The-Fae-Sorceress**)
- Feat: Add a preference to disable lyrics playing window always showing on top (Suggested by **Kenji Wolfgang** on AIMP forum)
- Fix: Letter spacing animation of One Line Fade-In-Out play style will not play the first line after user seeks playback
- Other minor optimizations

#### 1.3.0 (2026.07.04)

- Feat: Add Karaoke Mode alongside these features
    - Ability to style karaoke inactive parts' font color, shadow color and text stroke color, corresponding configurations appear on preference window when karaoke mode is enabled
    - Ability to change karaoke transition area width. If set to 0%, there is no transition area, which many people may prefer
    - Karaoke mode supports all 3 play styles
- Feat: Add an preference which enables outer text stroke, which in my opinion looks better than inner text stroke(the old one)
    - Limitation(s):
        - In karaoke mode, outer text stroke is always enabled
        - Outer text stroke does not support hollow text, i.e. if setting font color to a transparent value, text stroke inner part will not be transparent
- Feat: Enhance text shadow settings, add shadow implementation preference:
    - The default text shadow implementation does not look well when text stroke is enabled, so "stroke shadow" is introduced in this version, which looks better when text stroke is enabled
    - The default value of shadow implementation preference is "Automatic", which enables "stroke shadow" only when text stroke is enabled and is recommended
    - For advanced users, you can choose to enable one or both of them.
    - Limitation(s):
        - In karaoke mode, only "stroke" shadow implementation can be enabled, this preference has no effect under karaoke mode
- Feat: Allow negative value for letter spacing preference, because some font family is spotted to be very loose even if letter spacing is 0
- Optimize: Letter spacing animation in one line fade-in-out play style
- Feat: when user sets transparency of background color to a very small value, mouse hovers on lyrics floating window will make background less transparent, because transparent floating window is not transparent for mouse clicks(as Artem previously points out), which may confuse users. If you don't want this feature, just enable "click-through" preference.

#### 1.2.5.fix2 (2026.06.19)

- Fix an issue that Two-Line play style may not play the lyrics line whose preceding line duration is too small (bug reported by Soolo)
- Fix an issue that lyrics scroll window will not re-appear if user switches song quickly

#### 1.2.5.fix1 (2026.06.16)

- Fix Two-Line play style will not clean up stage if switching to a song without lyrics (bug reported by **Soolo**)
- Fix an issue that Two-Line play style may not play first lyrics line if its starting time is too small
- Make lyrics scroll window fades in/fades out if window is about to change visibility

#### 1.2.5 (2026.06.14)

- Implement Two-Line play style, which plays lyrics in two-line
- Optimize One-Line play style: when playback pauses/resumes, animations will also pause/resume
- Optimize animations when user starts/restarts/seeks/stops playback
- Add `Fade Duration` preferences for both One-Line and Two-Line play styles (note that they did not share same preferences)
- Optimize overall stability

#### 1.2.4 (2026.06.14)

- Optimize plugin's low native C++ layer to have better memory management
- Drop the necessity of installing VC++ 2012 runtime
- Optimize "edge feather width" preference implementation to prevent lyrics from being blocked by it
- Support playing non-synchronized lyrics in `.txt`/`.lrc` files or embedded tag (suggested by **Artem**)
- Fix .NET string formatting behaves inconsistently across different systems with different regional formats (bug reported by **Soolo**)

#### 1.2.3 (2026.06.04)

- Fix(#6): At the edge of playing lyrics, shadow effect may be blocked by an invisible area, this happens because lyrics playing area is not set to full width of owner window
- Fix inconsistent .NET `System.Convert` behavior among Windows OS with different regional format (Thanks for **Soolo** reporting the issue!)
- Fix some memory leak issues as **Artem** points out (Thank you AIMP creator!), and with the help of CRT Library, some native C++ code is refactored in this update to get away such issue as much as possible

#### 1.2.2 (2026.05.31)

- optimize(#6 related): Add lyrics window edge feather effect and a corresponding preference to set feather width
- Add a hotkey that allows to toggle lyrics window click-through behavior
- Make preference window layout responsive, alongside some minor adjustments
- Fix an issue happens when user toggles/restarts playing song, window would blink once when "Hide if No Lyrics" preference is enabled
- Other minor fixes and optimizations

#### 1.2.1.1 (2026.05.26)

- Fix an issue when "Hide if No Lyrics" preference is enabled, there is a chance lyrics window not showing even if playing song has lyrics
- Optimize option dialog implementation to embrace AIMP's Automatically Localization feature
- Add some localization entries

#### 1.2.1 (2026.05.20)

- Add a preference, when enabled, floating lyrics window will not appear on taskbar
- Add a preference, when enabled, floating lyrics window will be hidden when no lyrics are found
- Add text stroke preference, which means outlined/hollow text is supported now
- Font family picker now respects AIMP's language: font family name now displays as AIMP language if possible
- Preference window's size is remembered now in case some user's screen is too small
- Other minor bug fixes and optimizations, and modified some localization entries

#### 1.2.0 (2026.05.10)

- Migrate plugin's floating lyrics window implementation to Edge Webview2 to achieve better animation performance.
- Add letter spacing preference as web platform supports them out of the box.
- Add an experimental preference that allows you to animate letter spacing under "Fade In Out Play Style", which looks fancy.
- Other minor bug fixes and optimizations, and modified some localization entries.

#### 1.0.3 (2026.04.21)

- Support multi-language lrc file as 17hapi on AIMP forum suggests
- Change default font family to make UI look better
- Optimize lang files entries, enhance Chinese translations

#### 1.0.2 (2026.04.19)

- Re-write preference window user interface to make it have a modern look
- Add an option to enable/disable click-through lyrics playing window(note that when background is set to a transparent color, the click-through feature is always enabled)
- Fix an issue causing context menu's text and icon blurry
- Other minor stability optimizations and adjustments

#### 1.0.1 (2026.04.15)

- Now supports both AIMP 5 x86 and x64! Make sure to download corresponding zip file and install corresponding runtime packages (see "How to Install & Use" section below)
- Fix an issue causing lyrics editor to crash when user clears "offset" input
- Add option panel in AIMP's preference window, provides functionality to open plugin's preference window or reset lyrics playing window's position there
- Optimize code originally porting from .NET Framework to ensure better compatibility with .NET 8.0
- Update project dependencies: WPF.UI from 4.0.3 to 4.2.0; my dotnet-lrc-parser 0.3.0 to 0.3.1(minor changes concerning .NET 8.0)
- Other stability optimizations and adjustments

#### 1.0.0 (2026.04.12)

> Initial Release

Includes 2 play styles, basic preference window and lyrics editor implemented before v1.0.0 .
