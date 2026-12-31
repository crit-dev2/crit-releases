# What stays on your PC

Effective 31 December 2026 · Crit 1.1 and later, and Anti-Gravity 1.0, and this website

**The short version:** Crit has no account, no ads, no analytics and no tracking. It sends nothing about you to us, and we run no server that receives your data. What the app keeps stays on your PC, in files you can delete.

## Who we are

Crit is made by the Crit team ("we"). For any privacy question or request, write to [critapp.help@gmail.com](mailto:critapp.help@gmail.com).

## What the app reads on your PC

- **Your installed games:** the install records that Steam, Epic Games, Xbox (apps registered for your Windows account), Battle.net and other game launchers keep on this PC, and Windows’ own list of installed programs: names, install folders, sizes and store IDs, plus pictures those stores already saved here. It never reads saves, messages, payment details or passwords, and never signs in to a store.
- **Your Steam accounts (My PC › Accounts):** Steam's own list of accounts that signed in on this PC (`config\loginusers.vdf`: names, sign-in names and whether Steam remembers them), each one's small picture from Steam's folder, and which games each one has played here. Steam keeps every password and sign-in itself; Crit never reads, copies or keeps one. Epic Games and Roblox sign-ins are never read: Crit only opens their own account switchers.
- **The programs running:** to notice when one of your games starts and stops (for playtime and Boost) and to list apps Boost can close, with how much memory each uses.
- **Your PC's parts and load:** processor, graphics card, memory and its speed, screens, drives and temperatures, for My PC, Specs and the stats overlay, only while they are on screen.
- **What's playing:** only with the Crit bar on and its Music and videos switch on: the title, artist, picture and place in the song that apps and browsers tell Windows. The bar shows it and forgets it. Nothing is kept or sent.
- **Windows' crash log:** only when you select Why did it crash? on a game's page, to find that game's last crash or freeze. It stays on your PC.
- **Your home network’s address for this PC, and whether Windows’ firewall lets phones reach Crit:** only for Phone (My PC › Phone).
- **Your controller:** only while Controller check is on screen, and for moving around the app with it.
- **Anti-Gravity's folders** (Crit's earlier name): on first start, what Anti-Gravity 1.x kept in `%LOCALAPPDATA%\Anti-Gravity` is copied into Crit's folder. The older Anti-Gravity's folder (`%LOCALAPPDATA%\CHIP`) is read only if you choose to bring your playtime and lists over. Neither is ever changed.
- **Your screen and sound, while a game runs and clips are on:** Crit keeps the last moments in short files in its data folder and deletes them as it goes and when the game closes. Your mic is recorded only if you turn it on. A clip is saved only when you press the clip key or Save clip, to `Videos\Crit`. None of it leaves your PC.

## What the app keeps, and where

Everything below stays on your PC, in `%LOCALAPPDATA%\Crit` unless noted, protected by your Windows account like your other files.

| What | Why | How to turn it off or remove it |
| --- | --- | --- |
| Settings and the lists you make (`settings.json`) | So the app remembers your choices | Delete the folder |
| Favorites, Play Later, hidden and renamed games, games you added (`shelf.json`) | Your own lists | Change them in the app, or delete the folder |
| Playtime (`playtime.json`, `session-live.json`) | Stats, and time played on each game's page | Preferences › Playing › Count playtime turns it off; Preferences › Data › Clear playtime history removes it |
| How each game ran (`runs.json`), kept only while the stats overlay shows: average and lowest FPS, temperatures, and what your PC was like then (the game's version, graphics driver, Windows version, screen size and rate, memory speed, and if Boost or the battery was on) | So a game's page can show when it gets slower and what changed | Turn off the stats overlay or Count playtime; Preferences › Data › Clear playtime history removes it |
| A backup you save yourself (Preferences › Data) | To bring your settings, lists and playtime to another PC | Saved where you choose; delete it like any file |
| Game pictures (`art\`) and the list of games found (`library-cache.json`) | So covers and your games show at once, without going online again | Delete the folder |
| How things were before Boost, Tune-up or WARP (`leases.json`, `tweak-undo.json`) | So every change can be put back exactly, even after a crash | Turn the switches off first, then delete |
| Sound levels you set over a game (`mixer.json`) and how apps sounded before (`mixer-before.json`) | So a game's levels come back next time, and other apps go back to how they were when it ends | Put back in the sound panel forgets a game's levels; or delete the files |
| A short log and crash reports (`logs\`) | If something breaks, a report you can choose to send us. File paths and your Windows user name are taken out, and at most 10 reports are kept. | Delete the logs folder; turning crash reports off deletes unsent reports |
| A picture you use as your crosshair (`crosshair\`), a small copy of yours | So it stays when you move or delete your own file. It never leaves your PC: copying a crosshair as a code never includes the picture | Pick another crosshair and delete the ones you saved with it, or delete the folder |
| The results of your Boost tests (`boost-tests.json`): the game, when, and its FPS with Boost and without | To show what Boost did for that game | Delete the file |
| Which apps you stopped from starting with Windows under Crit already does this (`swapped.json`), and which graphics card each game used last (`graphics-cards.json`) | So they can be turned back on, and so My PC can say when a game runs on the weak card | Turn them back on first, then delete the files |
| Your before and after tests (`before-after.json`): the game, when, the FPS of every second of both runs, and which apps were closed | To show both runs side by side | Delete the file |
| A report you save yourself (`logs\Crit report.txt`) | So you can send it your own way | Delete the file |
| The picture you choose as Crit's background (`backdrop\`), a copy of yours or of your desktop background | So it stays when you move or delete your own file. Copying a look as a code never includes the picture | Delete the folder, or pick another picture |
| Smaller copies of game pictures (`art\thumbs\`) | So cards and lists use less memory | Delete the folder; copies unused for 60 days are removed by themselves |
| Screenshots you take | Kept in `Pictures\Screenshots\Crit`, and clips in `Videos\Crit` | Delete them in the app (they go to the Recycle Bin) or in Explorer. Listening to one sound of a clip makes a copy in Crit's data folder, deleted when you close the clip. A copy you make to share is saved beside the clip, and the picture or video of a match in `Pictures\Crit`. What Crit makes only to send to a friend from your phone stays in its data folder until the next one takes its place |
| Clips and screenshots you mark as favorites (`captures.json`) | So the ones you love are easy to find | Press the heart again; or delete the file |
| The phones you let in (`phones.json`): what kind of phone, when you allowed it and when it was last here, and a scrambled copy of the key that phone keeps | So you allow a phone only once | Remove it on the Phone page; or delete the file |
| A downloaded update (`updates\`) | Kept until it is put in, then removed | Preferences › Updates and about; or delete the folder |
| The Windows web view's own cache | Windows' web view draws the app's window and keeps its cache in `%LOCALAPPDATA%\gg.playcrit.app` | Delete that folder |

## When the app goes online

| When | Who it talks to | What is sent |
| --- | --- | --- |
| Getting a game's official pictures | The store it came from: Steam, the Microsoft Store's catalog, or GOG | That game's store ID |
| Finding the official cover of a game whose own store gives none | The searches of Steam, the Microsoft Store and GOG, then Twitch's box pictures | The game's name. Pictures are used only when the answer has exactly the same title |
| Seeing whether a game's cover changed, about twice a day while Crit is open | The store or service each cover came from | The store IDs of those games, or the name the cover was found by. Only changed pictures are downloaded |
| Looking for a cover yourself (game page › Pictures) | The same four | The words you type, or the game's name |
| Opening Discover, or pressing Check again | The Epic Games Store's public list of free games, and Steam's public news | Nothing about you to Epic; the store IDs of your Steam games to Steam |
| Showing the pictures in Discover | The Epic Games Store's and Steam's picture servers | Nothing about you |
| Running the connection check | Cloudflare (`1.1.1.1` and `speed.cloudflare.com`) | A plain ping, then test data the app makes up |
| Pinging your games' servers, as part of the connection check | Steam (`api.steampowered.com`) for Valve's list of relay servers, then those relays; Amazon's cloud regions (`dynamodb.<region>.amazonaws.com`) | A plain ping to each Valve relay. For Amazon, a connection opened and closed at once, with nothing sent, to time it |
| While you play, only if you turn on Lag guard (off until you turn it on) | Your own router, Cloudflare (`1.1.1.1`) and, in Roblox and ROB RUN, the game server you are on | A small ping every second, with nothing about you in it |
| While a game runs, only if you turn on Use Cloudflare WARP for that game (off until you turn it on, and only there when WARP is on your PC) | Cloudflare WARP, a separate app you installed | Crit only turns WARP on and off, with a plain ping to `1.1.1.1` to see that the internet still answers. While it’s on, WARP sends your PC’s internet through Cloudflare, under Cloudflare’s own terms and privacy policy |
| Looking for a new version of Crit, a minute after it opens and then every few hours (Preferences › Updates and about turns it off) | GitHub, where Crit's setups are published (`github.com/crit-dev2/crit-releases`) | Nothing about you. The app reads one small file, and when it names a newer version, downloads that setup and checks it is exactly the expected file before keeping it |
| Sending a crash report, only if you turn on Preferences › Data › Send crash reports (off unless you turn it on) | Sentry (`ingest.sentry.io`), the service Crit uses to collect crash reports | What went wrong (the error text with file paths and your user name taken out), where in Crit's code, the Crit and Windows versions, and the time. Never your name, PC name, games, playtime, settings or files. Sentry sees the PC's IP address, as any website does; Crit doesn't send it, and Crit's Sentry project is set not to store it |
| Reporting a problem (Preferences › Data › Report a problem), only when you press Send in your own mail app | The app you use for mail, then us | What you wrote, the Crit and Windows versions and, unless you leave it out, the last lines of Crit's log without your user name. Crit shows all of it first and sends nothing itself |
| Opening a link or starting a game | Your browser or the game's own store | Their own privacy policies apply |

**Crit on your phone** doesn’t use the internet. While you have it on, your PC answers phones on your own network only. A phone gets in after it has the code from your screen and you press Allow. It then sees your games, their pictures, how they ran, your PC’s name and readings, the names and volume of apps making sound, and the clips and screenshots Crit saved, and can start games, save clips, change the sound and put the PC to sleep. The phone keeps one cookie, so you allow it only once. Your PC and phone talk over your own network without HTTPS, so use it on a network you trust. The Android app comes from your PC too. It shows that same page, finds your PC on your own network, keeps your PC’s address and that key, and connects to nothing else. When your PC has a newer version of it, it brings that from there and gives it to Android to install. When you press Send there, it brings that one clip or picture to the phone and hands it to the app you pick. That copy is replaced the next time you send one.

Every server on the internet you connect to sees your IP address, as with any website, and handles it under its own privacy policy. All connections to the internet use HTTPS.

## What it changes on your PC

Only what you turn on or press: Boost (the power plan, and closing the apps you picked by asking them, never forcing), the sound panel (each app's volume in Windows, put back when the game ends), Tune-up (settings for your Windows account), Startup apps (which apps open by themselves when Windows starts), the fixes on My PC (a screen's speed, and which graphics card a game uses, each with a way back), Storage (removes temporary files and caches after you press Clear; files in use and the folders themselves stay), uninstalling a game you choose (its store, its own uninstaller or, for Xbox games, Windows does it, after Crit asks), switching Steam accounts (Steam is closed the way its own Exit does, told which remembered account to sign in with next, and started again; Steam's list as it was first and the account it used to sign in with are kept in `steam-switch-before.json`), Start with Windows, Phone (one rule in Windows’ firewall that lets devices on your own network reach Crit, after Windows asks you; Take back Windows’ permission or uninstalling Crit removes it), and Crit's own updates, which replace Crit's program files when Crit opens (Preferences › Updates and about lets you choose when instead). Crit saves how things were first, and every change can be put back.

## This website

This website sets no cookies, keeps nothing about you in your browser and runs no analytics, advertising or social-media pixels, so there is no cookie banner. Everything on it, fonts included, comes from this website itself. The look back at your visit near the end of the features page is a picture made inside the page. It is gone when you close the page, unless you save it to your PC. A link that sends a friend your crosshair carries the drawing itself, after the # sign. Browsers don't send that part to the website, so we never see it. GitHub hosts this website and Crit's downloads. Like any host, it may keep standard server logs (IP address, browser, pages requested) for security, under GitHub's own privacy statement.

## Saudi Arabia (Personal Data Protection Law)

We follow the Kingdom of Saudi Arabia's Personal Data Protection Law (PDPL). Crit does not collect, receive, sell or transfer your personal data: what the app keeps is stored only on your own PC, under your control. The only personal data we may receive is what you choose to send us by email (your address and message). We use it only to answer you, keep it no longer than needed and never share it. You may ask us at any time to see, correct or delete it, and you may complain to the Saudi Data and AI Authority (SDAIA).

## Other countries

If you live in the European Union, the United Kingdom or another place with a data-protection law, you have similar rights to be informed, to access, correct or delete personal data and to complain to your local authority. Because the app keeps your data only on your PC, you can use most of them yourself.

## Children

Crit is a general-audience app and does not collect personal information from anyone, including children under 13 (or the age set by your country).

## Removing everything

- In My PC, turn off Boost and the Tune-up switches you turned on, so your settings go back.
- Uninstall Crit from Settings › Apps › Installed apps, and turn on Also delete playtime, settings and pictures. That removes `%LOCALAPPDATA%\Crit` and `%LOCALAPPDATA%\gg.playcrit.app`.
- Delete `Pictures\Screenshots\Crit` if you want your screenshots gone too. If you used Anti-Gravity 1.x, its old copy in `%LOCALAPPDATA%\Anti-Gravity` can be deleted as well.

## Changes

If a new version reads, keeps or sends something new, we update this page before that version is released, with a new effective date.
