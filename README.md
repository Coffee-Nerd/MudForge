<p align="center">
  <a href="https://mudforge.org"><img src="media/logo-full.webp" width="340" alt="MudForge: a glowing anvil throwing sparks" /></a>
</p>

<h3 align="center">The best MUD client to play everywhere.</h3>

<p align="center">
  One client, all platforms. The same terminal, map, triggers and plugins in the browser,<br />
  on Windows, macOS, Linux, iPhone, iPad and Android.<br />
  Free, with no ads. Playing never needs an account.
</p>

<p align="center">
  <a href="https://play.mudvault.org"><img src="media/badges/play.webp" height="48" alt="Play in your browser" /></a>
  <a href="#download"><img src="media/badges/download.webp" height="48" alt="Download" /></a>
</p>

<p align="center">
  <a href="https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_x64-setup.exe"><img src="media/badges/windows.webp" height="38" alt="Download for Windows" /></a>
  <a href="#download"><img src="media/badges/macos.webp" height="38" alt="macOS downloads" /></a>
  <a href="#download"><img src="media/badges/linux.webp" height="38" alt="Linux downloads" /></a>
  <a href="https://apps.apple.com/us/app/mudforge/id6758458444"><img src="media/badges/ios.webp" height="38" alt="iPhone and iPad, on the App Store" /></a>
  <a href="https://github.com/Coffee-Nerd/MudForge/releases/download/android/MudForge.apk"><img src="media/badges/android.webp" height="38" alt="Download for Android" /></a>
</p>

<p align="center">
  <a href="https://mudforge.org"><img src="media/badges/site.webp" height="32" alt="mudforge.org" /></a>
  <a href="https://mudforge.org/app.html#/docs"><img src="media/badges/docs.webp" height="32" alt="Documentation" /></a>
  <a href="https://mudforge.org/studio"><img src="media/badges/studio.webp" height="32" alt="Plugin Studio" /></a>
  <a href="https://mudforge.org/app.html#/changelog"><img src="media/badges/changelog.webp" height="32" alt="Changelog" /></a>
  <a href="https://discord.gg/anPQp5sdKF"><img src="media/badges/discord.webp" height="32" alt="Discord" /></a>
</p>

<p align="center">
  <img src="media/badges/free.webp" height="26" alt="Price: free, no ads" />
  <img src="media/badges/account.webp" height="26" alt="Account: not needed" />
  <img src="media/badges/lua.webp" height="26" alt="Scripting: Lua" />
  <img src="media/badges/rust.webp" height="26" alt="Core: Rust" />
  <img src="media/badges/access.webp" height="26" alt="Screen readers: built in" />
</p>

<p align="center">
  <a href="https://mudforge.org/shots/client-docks-wide.mp4"><img src="media/client-docks-wide.webp" width="960" alt="The MudForge client playing a game: the terminal on the left, the map drawn as a pixel-art lake dock on the right as the light and weather change, with party bars and a chat window below" /></a>
  <br />
  <sub>Filmed on the real client. Click any clip for the full-size film.</sub>
</p>

**Contents:** [Download](#download) · [Map](#the-map-draws-itself) · [Graphical map styles](#your-mud-drawn-as-a-living-world) · [Speed](#hyper-fast-with-rust-underneath) · [Plugins](#build-your-own-tools-inside-the-client) · [Themes](#customise-everything) · [Sync](#start-at-your-desk-carry-on-from-your-pocket) · [Accessibility](#built-to-be-played-by-ear) · [Everything else](#the-rest-of-the-toolbox) · [Questions](#questions) · [Bugs and ideas](#bugs-and-ideas) · [Support](#support-mudforge)

> This repository is the public home of MudForge: downloads, release notes and issue tracking. The app's source is kept in a private repository.

## Download

| Platform | Get it |
|---|---|
| **Browser** | [Play now](https://play.mudvault.org). Nothing to install |
| **Windows** (64-bit) | [Installer (.exe)](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_x64-setup.exe) |
| **macOS** | [Apple Silicon (.dmg)](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_aarch64.dmg) · [Intel (.dmg)](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_x64.dmg) |
| **Linux** | [AppImage](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_amd64.AppImage) · [.deb](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_amd64.deb) · [.rpm](https://github.com/Coffee-Nerd/MudForge/releases/latest/download/MudForge_x86_64.rpm) |
| **iPhone and iPad** | [App Store](https://apps.apple.com/us/app/mudforge/id6758458444) |
| **Android** | [APK](https://github.com/Coffee-Nerd/MudForge/releases/download/android/MudForge.apk) · [32-bit APK](https://github.com/Coffee-Nerd/MudForge/releases/download/android/MudForge-32bit.apk) · [checksums](https://github.com/Coffee-Nerd/MudForge/releases/tag/android) |

The desktop apps check for a new version by themselves and show it in the top bar. macOS builds are signed and notarized. All builds are on the [releases page](https://github.com/Coffee-Nerd/MudForge/releases/latest).

**Bring your setup.** Import MUSHclient worlds and maps, TinTin++ highlights and gags, and Mudlet maps.

**Protocol support:** `GMCP` `MSDP` `MXP` `MCCP2` `MCCP4` `MCMP` `MNES` `MTTS` `NAWS` `CHARSET` `OSC 8` `TLS`

## The map draws itself

<p align="center">
  <a href="https://mudforge.org/#mapper"><img src="media/map-live-poster.webp" width="720" alt="The map in Graphical RPG mode: a party of five with name tags and health bars in a cobbled town square, with a minimap in the corner" /></a>
  <br />
  <sub><a href="https://mudforge.org/#mapper">Walk this map yourself on mudforge.org</a></sub>
</p>

MudForge maps each room as you explore. Click any room and it walks you there by the shortest route.

- **Automapping** from the game's GMCP or MSDP room data, with areas, levels and doors.
- **Speedwalk** by click or by typing `#3n2e s`. Routes follow room and exit weights, take custom exits and portals, and avoid locked rooms.
- **Views:** Normal, Grid patches and a 3-D view of stacked floors, plus Node Mode, terrain tile packs, eleven colour palettes and line of sight.
- **Scale:** smooth on maps with tens of thousands of rooms. Map imports are tested at 200,000 rooms.
- **Editing:** move rooms alone or as a group, edit every exit in place, and give rooms colours, symbols, notes and flags.
- **Scripting:** 115 mapper functions in the plugin API, and every map action is also a typed `mapper` command.

## Your MUD, drawn as a living world

Switch on Graphical RPG mode and the map turns into a top-down pixel-art world. You walk it as your own figure, and everything your game reports nearby walks it with you.

<table>
  <tr>
    <td width="50%"><img src="media/level5-dawn.webp" alt="The lake docks at dawn in warm light" /><br /><sub><b>Dawn</b></sub></td>
    <td width="50%"><img src="media/level5-storm.webp" alt="The same docks in a storm, with rain over the water" /><br /><sub><b>Storm</b></sub></td>
  </tr>
  <tr>
    <td><img src="media/level5-night.webp" alt="The same docks at night" /><br /><sub><b>Night</b></sub></td>
    <td><img src="media/level5-snow.webp" alt="A village square under snow, with townsfolk gathered around the party" /><br /><sub><b>Snow</b></sub></td>
  </tr>
  <tr>
    <td><img src="media/level6-interior.webp" alt="A house with its roof lifted: a furnished room lit by the hearth" /><br /><sub><b>Indoors:</b> the roof lifts and the hearth lights the room</sub></td>
    <td><img src="media/level3-creatures.webp" alt="Different creature figures standing on the map" /><br /><sub><b>Creatures</b></sub></td>
  </tr>
</table>

- **Day, night and weather.** The light follows your game's clock. Rain leaves puddles that dry, snow settles and melts, storms flash with lightning.
- **Houses you can walk into.** Homes, inns, shops, smithies, temples and libraries are furnished by what they are.
- **A figure for every creature.** About a hundred creature figures, 54 player races in 15 classes, and three tilesets.
- **Still a real map.** Click a room to walk there. Click a creature to look, talk or attack, or a door to open it.

Love the look of a classic MUD? Draw the same world in full-colour ASCII or one-bit tiles:

<table>
  <tr>
    <td width="50%"><a href="https://mudforge.org/shots/map-lush-ascii.mp4"><img src="media/map-ascii.webp" alt="Clip: a party walks a forest path to a lakeside pier, drawn in coloured text characters" /></a><br /><sub><b>ASCII True Colour</b></sub></td>
    <td width="50%"><a href="https://mudforge.org/shots/map-lush-urizen.mp4"><img src="media/map-1bit.webp" alt="Clip: the same walk drawn in one-bit tile art" /></a><br /><sub><b>1-bit tiles</b></sub></td>
  </tr>
</table>

The full tour is at [mudforge.org/rpg-mapper](https://mudforge.org/rpg-mapper.html).

## Hyper fast, with Rust underneath

<p align="center">
  <a href="https://mudforge.org/shots/client-fight.mp4"><img src="media/client-fight.webp" width="960" alt="Clip: a dragon fight in the client, with colourful combat rounds in the terminal, the fight on the map and the party's health bars below" /></a>
  <br />
  <sub>A dragon fight, filmed on the client as it runs.</sub>
</p>

The part of MudForge that talks to your game is written in Rust. It handles Telnet, compression and the game's data protocols, in the desktop apps and behind the browser version.

## Build your own tools inside the client

<p align="center">
  <img src="media/editor-args.webp" width="960" alt="The plugin editor: Lua code with a parameter hint open for drawRoundedRect, its entry in the Reference panel, and the health gauge it draws running beside it" />
</p>

Write Lua plugins with completion, inline docs and error checks for the whole plugin API. Draw widgets, add triggers and react to game data as it arrives.

- **Completion, parameter hints and hover docs** for over 400 API functions.
- **Linting as you type:** mistyped or unknown functions and wrong argument counts, with one-click fixes.
- **Reference, Outline, Problems and Console** panels beside your code.
- **Widgets you draw yourself:** gauges, panels, buttons and canvases you can dock anywhere.
- **Plugin repositories.** Install and update plugins from repositories, or host your own.

<details>
<summary><b>More of the editor:</b> completion and linting</summary>
<br />
<img src="media/editor-list.webp" alt="The plugin editor with its completion list open" />
<img src="media/editor-lint.webp" alt="The plugin editor marking a mistyped function name with a warning" />
</details>

[Plugin Studio](https://mudforge.org/studio) · [Plugin API](https://mudforge.org/app.html#/docs/api-plugins) · [MudForge-Plugins](https://github.com/Coffee-Nerd/MudForge-Plugins)

## Customise everything

Pick a theme or build your own, then restyle any widget by itself.

- **Themes.** 36 to start from, and an editor with a picker for every interface colour.
- **Borders.** Any colour, width and corner, with glows, gradients, four moving styles and framed borders.
- **Each widget.** Hide its title bar, set its font and colours, make its background see-through or a picture.
- **Game text.** Over 460 colour schemes, or your own palette for all 16 ANSI colours.
- **Command palette.** <kbd>Ctrl</kbd> <kbd>K</kbd> opens one search box for settings, worlds, sessions, plugins, help and your own macros. Start with `>` to send to the game, `#` for a client command, `=` for a calculator, `?` for help.

## Start at your desk. Carry on from your pocket.

<table>
  <tr>
    <td width="53%" align="center"><img src="media/still-desktop.webp" alt="The client on a desktop: terminal, map, party and chat side by side" /><br /><sub><b>Desktop</b></sub></td>
    <td width="30%" align="center"><img src="media/still-tablet.webp" alt="The same world on a tablet" /><br /><sub><b>Tablet</b></sub></td>
    <td width="17%" align="center"><img src="media/still-phone.webp" alt="The same world on a phone, with the map above the terminal and quick-action buttons below" /><br /><sub><b>Phone</b></sub></td>
  </tr>
</table>

With MudVault Sync, sign in once and every world you play comes with you: its triggers, aliases, map, plugins, sounds and settings. Open a world on another device and MudForge tells you what changed there, then brings it in while you play.

- **Your call.** Nothing is downloaded over your data without you choosing it, and a restore point is saved before every download into a world.
- **Save History** keeps restore points for every world: every save for 2 hours, one an hour for a week, one a day for 30 days. Bring back a whole save or only the parts you pick.
- **Backups.** Export any world as one `.mfw` file with its map and plugins.

## Built to be played by ear

Use the screen reader you already know, or have MudForge read the game itself. Nothing is ever removed from the screen to shorten what you hear.

- **Screen Reader Mode.** <kbd>Alt</kbd> <kbd>Shift</kbd> <kbd>A</kbd> turns it on from anywhere, or type `#sr`. Each new line is announced by itself, and focus stays in the command box.
- **Self-Voice.** MudForge speaks the game with a voice you pick, from 0.5× to 3× speed.
- **Review.** Stop on a line and it stays put, however much the game says afterwards. Line recall and chat review step back through what was said.
- **Sound.** Any trigger can play a sound, and a sound pack imports in one go.
- **Keyboard.** <kbd>F6</kbd> leaves the command box for the client's controls, <kbd>Shift</kbd> <kbd>F10</kbd> opens menus, and the command palette reaches everything else.
- **Low vision.** Game text from 6 to 48 pixels, two High Contrast themes, and a colour editor that warns you when a colour is nearly invisible.

## The rest of the toolbox

| Feature | What you get |
|---|---|
| **Triggers, aliases, timers, macros** | Regex and multi-line triggers that highlight, recolour, substitute, gag, send a command or run a script. Right-click any line to build one |
| **Several worlds at once** | Tabs with unread counts, <kbd>Ctrl</kbd> <kbd>1</kbd>–<kbd>9</kbd> to jump, and a workspace overview of every session |
| **Game packages** | A MUD can offer its own interface: triggers, themes, plugins, layout, sounds and map data. You see exactly what is in it and choose whether to install it |
| **Terminal** | Up to a million lines of scrollback, split-screen scrollback, search with match counts, and copy with colours |
| **Chat** | Chat tabs with per-channel mute and routing, timestamps and logging |
| **Sound** | MCMP game audio with fades and captions, sound triggers, and a sound API for plugins |
| **Phones** | Joysticks, quick-action buttons, and a connection that stays alive while you switch apps. On iPhone, your room and health on the Lock Screen and Dynamic Island |
| **Links** | On desktop, a `mudforge://` link opens the app and connects straight to a game |
| **Help** | Guides and the full plugin API reference live in the client. Press <kbd>F1</kbd> |

## Questions

<details><summary><b>What is a MUD, and how do I find one?</b></summary><br />

A MUD, or multi-user dungeon, is a multiplayer game played in text. You read what happens and type what you do. [MudVault](https://mudvault.org) lists MUD games and shows how many people are playing each one.
</details>

<details><summary><b>Is MudForge free?</b></summary><br />

Yes. Every version is free, with no ads and no locked features. Playing never needs an account; sync uses a free MudVault account.
</details>

<details><summary><b>Can I switch from Mudlet, MUSHclient or TinTin++?</b></summary><br />

Yes. You can import MUSHclient worlds, TinTin++ highlights and gags, and Mudlet or MUSHclient maps.
</details>

<details><summary><b>Does my connection go through MudForge's servers?</b></summary><br />

In the browser, yes. A web page cannot open a Telnet connection, so your session passes through MudForge's Rust bridge. The desktop apps connect straight to your game.
</details>

<details><summary><b>How do I install it on Android?</b></summary><br />

Download the APK, allow installs from your browser once, then tap Install. Updating keeps your data.
</details>

## Bugs and ideas

[Open an issue](https://github.com/Coffee-Nerd/MudForge/issues/new/choose) to report a bug or request a feature; the templates ask for what we need. For questions and showing off your setup, use [Discussions](https://github.com/Coffee-Nerd/MudForge/discussions) or [Discord](https://discord.gg/anPQp5sdKF). For help, see [mudvault.org/support](https://mudvault.org/support).

## Support MudForge

**MudForge costs at least $157 a month.** We do our best to keep everything free and ad-free. Servers, app stores, build machines, services like Supabase and GitHub, and the storage and backups behind MudVault Sync all cost money every month, and that figure is the minimum. If MudForge has earned a place in your game, you can help keep it running. We are grateful for every contribution.

<p align="center">
  <a href="https://www.patreon.com/cw/MudVault"><img src="media/badges/patreon.webp" height="38" alt="Give monthly on Patreon" /></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=YTGYYZJNWFBRY"><img src="media/badges/paypal.webp" height="38" alt="Give once with PayPal" /></a>
</p>

| Monthly | What you get |
|---|---|
| **$5 or more** | **Supporter badge:** a supporter badge on your MUD's MudVault listing, and a supporter role in our Discord |
| **$20 or more** | **Featured status:** your MUD featured on MudVault's Sponsors tab, and a supporter role in our Discord |

Donations go to MudVault, the team that makes MudForge. Every feature stays free for everyone. Once you are a supporter, [join our Discord](https://discord.gg/r6kM56YrEV) to claim your badge.

<p align="center"><sub>© MudVault</sub></p>
