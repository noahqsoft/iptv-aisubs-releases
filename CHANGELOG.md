# Changelog

All notable changes to IPTV AiSubs, newest first. The number in parentheses is the build number
shown in the app under Settings and in the web interface sidebar.

## 2.6.4 (4409)

This release adds live channels from web pages to your private lists, a VPN for each channel, YouTube live channels inside the app, and a page of its own for subtitle translation, with a voice that reads the subtitles aloud. You choose what the EPG shows, colour the app on the TV's real picture, and save nearly every setting in a backup.

If you use Soniox, please update before January 15, 2027: from that day Soniox accepts only the new sign-in, which this version already uses.

## New Feature

### Channels from web pages

- **Live channels from a web page:** on the WebUI, a private list's + Add has a Web page / JSON tab. Give it the address of a live page: it finds the streams there, tries them, and lists what plays with its quality; tick the ones you want. An overview page gives its channels' pages, and one scan can add them all. Where a page hands out a new address every time, the channel asks for it at each start. Where only the page's own player can start the stream, the page opens in a hidden browser on the device: the first start can take 10–20 seconds, switching back takes a second or two.
- **Sign-in window:** for pages that play only after signing in. It opens on the WebUI, with nothing to do on the TV. The sign-in stays on that device, and the window can keep the e-mail and password, encrypted, and fill them in next time. Google sign-in does not work in it. Where a site checks the browser first (Cloudflare), switch on Plain browser and do the check yourself.
- **Stream sniff:** in the Sign in window of the channel search, start a video and the streams it plays are collected. One button adds them to the search results.
- **Protected channels:** a licence that runs out during live playback is renewed by itself. The channel's row in the private list shows a DRM badge, and its editor shows how long the page's licence is good.

### Finding channels for private lists

- **iptv-org with websites:** + Add › iptv-org shows each channel once, with its streams and its official website; a stream found on the website through Sign in joins the channel's row. The main channels of a country come first. Every choice filters the list at once, the menus show how many channels they leave, and geo-blocked channels can be left out or listed alone. Free-TV can show only the channels that iptv-org does not have.
- **GitHub tab:** finds channel lists in public GitHub projects and Gists, also from the channel names of a folder; logos and EPG IDs come along.
- **Link checker:** checks the ticked links, or a single stream, on the iptv-org and Free-TV tabs, and shows why a server refused a link.
- **Web sources in Maintenance:** a private list's Maintenance can take channels from web sources too.

### VPN

- **VPN per channel:** a channel can have its own VPN; without one it uses its favorite folder's, its folder's or its provider's. One favorite folder can mix channels from several countries, each on its own VPN. Opening a channel connects its VPN first, and the screen says which one; channels on the same VPN switch without reconnecting. Set it with a long press of OK on a channel or a folder → VPN, or on the WebUI.
- **VPN groups:** VPN connections can be grouped, each group with its own order, set by dragging on the WebUI; the first one is the group's VPN. A folder's group passes to its channels.
- **VPN picker on the WebUI:** the VPN button in the header opens a window where you can search your VPNs, pick one, also from a group, put a group in order, or switch the VPN off, without leaving the page. A VPN you switched off by hand stays off.
- **NordVPN profiles:** with an access token made in your Nord Account the app makes the VPN profiles itself: the recommended servers of the countries you tick, or the cities and servers you choose. NordVPN has a menu of its own, in the app and on the WebUI.
- **VPN test:** measures every channel, channels from web pages too, and its suggested order can be applied after saving as well.

### Subtitle translation with its own voice

- **One page for everything:** Quick settings → Subtitle translation has the subtitle to translate, the translator, its model, the language, the output, and the voice that reads the subtitles aloud (Google, Soniox or the device's own). It works for films and for live captions, and the voice is set apart from the AI voice translator's. The WebUI has the same settings on its Subtitle translation tab.
- **What is on shows at the top:** Quick settings have a switch each for the AI voice translator and the AI subtitle translator. While one of them runs, only its own settings can be changed; the others are grey, with a line saying why.
- **Subtitles read aloud, at an even pace:** the voice keeps one calm tempo instead of hurrying and falling silent. How much earlier than its subtitle it starts is automatic, or your own value. A film's subtitles can be read aloud without translation too.

### YouTube live channels

- A channel with a YouTube address plays in the app, and Up or the CH buttons step through the list's YouTube channels. One that cannot be embedded opens in the YouTube app. The iptv-org and Free-TV searches mark the channels that have one.

### Colours and size

- **Colours on the TV's real picture (WebUI):** the Colors page shows what the TV shows right now (the video, an open menu or window) instead of sample pictures. Click an element on it to see its colours and change them; the TV follows at once, and keeps on screen what would otherwise hide itself.
- **Many more elements have colours of their own:** the player's bar, panels and menus with their opacity, the dock, the selection in menus, pop-up windows, the seek bar, the quick list and the programme list. A text colour changes only text, a frame or a background only itself. On the WebUI the opacity can be typed, and codes are shown as HEX, RGB or HSL.
- **Interface size:** the whole app larger or smaller (lists, boxes, text, windows and menus); the video and the subtitles stay as they are. On TV, Standard TV size gives a standard Android TV or Fire TV interface, also on a box that shows everything smaller. In Settings → Interface & controls → Layout & appearance → Size, and on the WebUI's Appearance page.

### TV guide and channel lists

- **EPG customization:** 26 details of a programme, each shown or hidden by itself, from the episode number to the cast, beside a sample that shows what a switch takes away. In the app's settings and on the WebUI, under TV guide → EPG customization. It replaces the EPG mode.
- **Quick list with programme list (TV):** a second layout for the live player's quick channel list. The running programme shows under each channel's name with a large logo, and the focused channel's programmes appear beside the list at once; Right steps into them. Choose it in Settings → Playback & picture → Player → Player controls (Quick channel list), or on the same WebUI page.
- **Channel info on a channel switch:** a tidier card in two fixed columns, so every detail is always at the same place. You can set how long it stays (2 to 30 seconds), put it in any of nine places, and arrange its details on a small picture of the card, in the app or on the WebUI. The folder's name can stand beside the playlist's, and a bitrate the stream does not tell is measured (≈).
- **Quality versions:** a channel's 4K, HD and SD rows become one wherever they stand in the folder, not only next to each other. On the WebUI, Merge channels in Lists & folders shows the list the same way, and ▸ opens a channel's versions: drag them into order, and the top one starts.

### Timeshift and rewind

- **Timeshift asks first:** before anything that would end an unsaved timeshift (changing channels, leaving the player, a reminder, the WebUI), a window offers to save it, to save it and keep recording, or to stop without saving. With the Home button it is saved at once and goes on recording: come back and continue where you left off, or it stops by itself after three hours. Its buttons step forward too: -5m, -1m, -10s, +10s, +1m, +5m.
- **Rewind:** where a live stream itself can be rewound, the player shows a Rewind button. It opens the seek bar, with pause and ±10 seconds; Live closes it.

### Cloud sync and backup

- **Cloud sync in the app:** every sync setting has its page in the app, matching the WebUI's tabs, and the storage can be set up there too. To add a device, scan the QR code with your phone, and the phone sends its settings over; every QR says which way it works.
- **Backup of nearly everything:** colours and palettes, menus, sizes, remote buttons, playback and EPG settings, VPN groups and the VPNs of favorite folders, addons, sign-ins such as OpenSubtitles and Simkl, renamed channels, hand-picked EPG matches, Multiview and the viewing history. Make a new backup after updating: older files do not have these. What belongs to the device stays out, and the backup page lists it.
- **Parts of a backup:** the WebUI saves and restores everything by default; "Only selected parts" opens a list to choose from.

### Multiview

- **Single-connection providers, all at once:** a layout can play every screen of a provider set to one connection together, as with 4+, instead of letting them take turns. Choose it per layout under Single-connection provider (Rotation or All at once). Pick it if your provider lets more than one stream in; if it does not, its screens report the provider busy.
- **Overwrite a saved layout:** saving offers the layout on screen first and lists your saved layouts; a name already in use turns Save into Overwrite. The menu shows the name of the layout on screen.
- **Fresher stills:** a screen that is not live shows a new picture at every keyframe, and the set interval is the longest a picture stands.

## Added

- **Remote: last channel on full screen:** a new action for the short or long press of any button under "Elsewhere (menus and lists)". Set on a long press of Back, holding Back in a menu or list opens your last channel on full screen. A "?" on the Remote control page tells what Default behavior does.
- **AI subtitles:** Gemini Transcribe Live as a live model, and live AI without the relay on encrypted (AES-128) HLS channels and, where the provider allows two connections, on DASH channels. On the Streaming layout the AI subtitles button lists your presets, and pressing one starts the translation with it.
- **Gemini live interpreter (experimental):** a voice-over that hears the programme and speaks the translation itself, up to about $2.2 an hour.
- **Subtitles:** search in several languages at once, with the filters in one row; MP4 tracks show their names from the file, and tracks show the language name instead of a code. The custom subtitle file window can select, delete and sort. Subtitle timing is a small slider bar at the top of the screen instead of a window over half the picture.
- **Live Sport:** the TV list shows the sport after the time, with its icon and name.
- **My media:** the source windows have a Scan My media button, and a file played from one of its folders joins without a scan.
- **Private lists:** a channel added by hand gets its EPG id and logo by itself when the match is clear. An address that answers with JSON plays with `#json` at its end, and the answer's other streams are in the player's Quality menu.
- **On-screen notices:** the "Loading…" label and the refresh rate notice can be turned off.
- **Error screen:** a Reload button, and it says when a server sent an empty playlist or a message instead of the stream, or a protected stream came without a licence.
- **WebUI:** type a folder's number to move it, also to another page of the list. A "?" explains every field of subtitle translation and voice-over.

## Changed

- **WebUI, Lists & folders:** private lists open here too, with their Channels, + Add, Maintenance and Settings tabs. Moving, starring, hiding, editing or deleting a channel changes only its row, at once; the page does not reload and stays where you were.
- **Changing channels:** the last picture stays until the next channel starts, also while the channel's address is looked up.
- **"Unavailable"** shows only on a real error, not when a time limit runs out.
- **Live captions:** their translation and its voice stay on after a Reload.
- **Full screen:** stepping through live channels wraps around at the ends of the list, and so do the player's track menus.
- **EPG view:** titles on up to two lines and a time bar under them; the grid's time bar shows the date and the day's name at midnight, and the side menu's date has the day's name too.
- **Quick list:** longer programme descriptions, and long text on the focused row scrolls through.
- **1080i:** an interlaced channel shows as 1080i with 50 fps (its fields), as other apps show it. The channel info shows 8-bit pictures too.
- **Refresh rate:** switching on Android 8–10 too; Stream info's Display row shows the real output.
- **Renamed folders:** renaming a private list folder that Favorites follow asks whether to rename it there too or stop following it.
- **Cloud sync** also carries the source chosen for addon films.
- **Settings:** Left steps onto the open page's own menu.
- **AI costs:** the estimates count with Gemini's prices from January 1.

## Fixed

- Live HLS and DASH, protected channels, live captions, timeshift and recording sound, 1080i playback, EPG refresh and source order, VPN, proxies with a password, cloud sync, private lists, History, Move in lists, settings pages on TV, the WebUI's Overview and number fields, translations.

## 2.6.3 (4116)

This release brings selectable player layouts — Floating dock, Cinema, Streaming and Classic+ — with every button free to move, native Usenet with your own indexers and SABnzbd, a built-in WireGuard VPN for folders, providers and servers, and private list favorites that collect channels and whole folders from any provider. Lists wrap around on TV, a new provider's live channels are ready first, and recordings and downloads can go to a USB drive.

## New Feature

### Player layouts

- **Player layouts:** besides the Classic bar, the player can use the Floating dock, Cinema, Streaming or Classic+ layout, chosen separately for live TV and for films and series (Quick settings → Display, Settings, or the WebUI's Control bar page). Classic stays the default.
  - **Floating dock:** a compact card at the bottom with the channel, the programme, its progress and the buttons, in Dark or Neon.
  - **Cinema:** a large title at the top, a thin progress line and a few buttons; Down (⋯ on a phone) opens a second row with the rest.
  - **Streaming:** a large title and big buttons at the bottom (Channels, TV guide, AI subtitles, Settings). Down opens your recently watched channels on live TV, and on a series the playing season's episodes, with the previous and the next season at the row's ends.
  - **Classic+:** the classic top bar, middle and bottom bar, with every button free to move.
- **Arrange the buttons freely:** each layout has its own editor (Quick settings → Display → Controls shown on picture, or the WebUI's Control bar page). Move any button to any row, to its left or right side; on Classic+ the playback and Reload can go to the middle. Speed, Download and Rating are buttons like the others, so they move and switch off too. The clock moves as well: to any row, or before or after the title; on Classic it has three places.
- Five button sizes per layout, Classic included (Large, Medium, Small, Tiny, Mini), and a switch for every player control, the Quality and the Subtitles & audio menus and the Streaming buttons included.

### Usenet

- **Native Usenet:** the app itself fetches the articles from your news server and opens RAR and 7z releases — RAR inside RAR or 7z, password-protected 7z with the release's password — with the parts in the right order, and it gets past a few missing articles. While a release opens, Details shows what it is doing. An addon's Usenet streams play on the same engine.
- **Your own indexers and news servers:** add your newznab indexers and news servers (WebUI → Network & integrations → Usenet), no addon needed. The Sources list searches the indexers in parallel, by the title's ID and by its name, and the built-in Usenet can take any place in the Sources order. Up to five news servers and five indexers, one tab each: a piece the main server lacks comes from the next one, so a block account on another backbone helps with taken-down releases.
- **SABnzbd:** a Usenet release's sheet gets Send to SABnzbd. The app fetches the NZB on the device and uploads it, so SABnzbd needs no indexer key, and your server downloads and unpacks the whole release at the line's full speed. Before a send, a sample check holds back a release too incomplete to finish; Send anyway is there if you want it. SABnzbd's own page shows the queue with progress, size, time left and speed, a Cancel for each download, and the latest finished and failed jobs. It can be a menu item and a Library tile.
- **Check on a Usenet release's sheet:** whether every piece is still on your news servers (a sample, nothing downloaded), then the file's tracks, its video (codec, resolution, HDR, frame rate), the NZB and the archive's layout — or why it could not be opened.

### Built-in VPN (WireGuard)

- **VPN profiles:** add your WireGuard configurations as VPN profiles (WebUI → Network & integrations → VPN, or the app's settings) and give one to a private list's folder, a provider, or an Xtream provider's server. A folder's VPN connects when you open the folder; a server's VPN follows whichever server is the main one. It runs only for that provider's own TV and VOD, and local network addresses (a NAS, SMB) stay outside the tunnel. The new provider form can set the VPN too, and it is up before the first import.
- **VPN speed test:** from a folder's long-OK menu or the WebUI's VPN page, pick a channel and a few VPNs (no VPN included). Each is tested on the device's own line, and a working result can be made the folder's, the main server's or the provider's VPN.
- **VPN label and details:** while a VPN runs, the live preview's info box shows "VPN" and the profile, and the menu's VPN item opens what the app knows: the state and what connected it, the server, the tunnel's addresses, DNS and routes, the last handshake and the traffic. No key is shown. Stream info and the channel info show the profile, its state and its server.
- VPN profiles go into the backup, and all of them can be exported to one file and imported, a WireGuard `.conf` too.

### Private lists and favorites

- **Private list favorites from any provider:** a private list's favorite folders can hold channels and whole folders from any of your providers (Xtream, Stalker, M3U or another private list). They show when you switch to that private list's Favorites. Add them in the WebUI under Favorites → + Add, by folder or by searching channels.
- **Copied favorite folders follow their source:** a whole folder copied into the favorites follows its source folder. New channels come in at each refresh and removed ones go out, while a channel you took out yourself stays out. Its long-OK menu has the source folder's rows: EPG order, Deep search, Check links, VPN and VPN test.
- **Ad filter for private list channels:** some free addresses hand out the real stream only now and then and an ad the rest of the time. Switch on Ad filter in the channel's editor (WebUI → Private lists → ✎ → Advanced): the player accepts only the real stream, asks the address again when an ad comes, and stays on the real stream's server while you watch. Off by default.
- **Big private lists in parts:** a list with more than 20,000 channels continues in further private lists ("– part 2", "– part 3"…, up to ten), and a file or address up to 48 MB is read.

## Added

- **Lists wrap around on TV:** Down on the last row goes to the first, Up on the first row to the last, in the channel and folder lists, the folder column, the country bar, the Quick list and the TV guide. A held button stops at the end. Settings → Interface & controls → Layout & appearance → Navigation & previews → Lists wrap around.
- **Episodes as S01E01** on screen everywhere: detail pages, Discover, posters, the TV guide and the player.
- **Rating for files from the file browser:** the player looks the file's name up on TMDB, so the Rating button works for SMB, WebDAV and local files too.
- **M3U lists: Kodi 22 DRM lines** (`inputstream.adaptive.drm`): channels whose key comes only in that line now play.
- **DRM details:** Stream info shows a protected channel's DRM system and level, where its key comes from, the license state, the encryption and HDCP; the channel info can show the DRM system too.
- **Recordings and downloads to a USB drive:** the drive's app folder can be chosen directly in the app and on the WebUI, with no system folder picker. Uninstalling the app deletes those files.
- **Downloads from Usenet, and to WebDAV:** the Download button works on Usenet releases, and any WebDAV server can be a download target; the file goes up while it downloads, in the background with a notification.
- **Backups carry the player's look** (layouts, button places and sizes, clock), and it can be restored on its own.
- **WebUI:** several folders at once from another list, an editable channel position in private lists, private lists' order and bulk delete, and channel search in Favorites → + Add.

## Changed

- **Faster first load:** a new provider's live channels are usable first, its films and series load in the background, and a dead server gives up within seconds.
- **Refresh rate on TV:** the display follows the frame rate the channel declares (25 interlaced → 50 Hz), with one switch per channel start, and the TV says what it matched. While you browse channels the broadcast's rate stays.
- **Player long-OK menus** are the same as in the lists, with every row.
- **Smaller backups:** the backup is packed, so the file is much smaller and a big one no longer runs out of memory. A backup made with this version restores in 2.6.3 or later.
- **A new install starts with a fresh look:** the Original navy–cyan colours, the Oxanium font, futuristic Library artwork and the Streaming player layout for live TV and for films. Existing installs keep their settings.
- **Faster downloads to SMB:** several writes travel at once, about two to three times faster.
- **Cloud sync waits for playback:** no automatic sync round runs while something plays or loads to play.
- **Speed** shows only where it works: not while Dolby or DTS goes undecoded to the TV or receiver.
- **Sources:** addon source rows have no filler characters, always show the source line and up to six lines of description; the list opens with the focus on its filter chip, and the chosen addon chip stays when you come back.
- The subtitle button shows the number of subtitles; the separate CC badge is gone.
- **Channel info** stays for its set time from the first picture, not from the zap.
- The clock shows a dot between the date and the time, and the focused button in the player's bar is drawn above its neighbours (community requests).
- **WebUI:** an icon-rail menu on desktop that opens on a click, with a search icon; two-column Lists & folders, Favorites and Private lists pages; Search in columns; List changes with the newest first; the VPN pages as separate menu items.

## Fixed

- Stability, Live Sport, DASH live channels, SMB, server switching, refresh rate switching, live preview, E-AC-3 audio on phones, country detection, List changes, expiry warning, the phone's player bar, translations.

## 2.6.2 (3966)

This release reworks recording: a red dot and a window for the running recordings, scheduled recordings that start in the player, ask before they take the live picture, wake the box in time and carry on after an update or a power cut. Private lists grow up with M3U import, refresh reports, deep search, backup servers that take over and Free-TV's lists. The player gets an AI info box, AI subtitles on DRM live channels, live captions detected by themselves, a quality that follows your connection, and a faster timeshift.

## New Feature

### Recordings

- A small red dot blinks at the top of the picture while a recording runs, on TV and on phones. Quick settings → Display → Timeshift/DVR (WebUI: Player → Timeshift/DVR) switches it for an unsaved timeshift (off by default) and for recordings.
- On TV the side menu's Recordings item blinks red while a recording runs, and a badge counts the scheduled recordings you have not watched yet. The blinking item opens a window with the running recordings (channel, time window, elapsed time, provider), each with its own Stop.
- A scheduled recording of the channel you watch in full screen starts in the player, like a DVR started by hand, and Pause pauses the recording.
- When a recording would take the live picture's connection, a window asks about 10 seconds before: Start recording or Don't record.
- Two minutes before a scheduled recording the box is woken and kept awake until the recording runs, so boxes that drop their network in standby record too.
- A recording that an update or a power cut interrupted continues on its own, without opening the app.
- Schedules show their real state (Starting…, Reconnecting, Recording), and a running one can be stopped or deleted, in the app and on the WebUI. Stopping keeps what was recorded.
- When the provider sends no data for 30 seconds, a notice says so, and the lists show "No data from the provider" until data comes again.
- The Recordings list says how much of a recording is missing and how many dropouts it had. It is compact, and Select deletes several recordings at once.

### Private lists

- **M3U import** keeps the file's TV guides, folders and each channel's stream headers (Referer, User-Agent, cookie), and reports what was read, added, duplicated or invalid. The TV guides a file named show in the list's editor, each can be switched on or off, and an import adds them only when ticked.
- **Refresh report:** refreshing a private list shows, folder by folder, which channels are new, changed or removed; on the WebUI, List changes keeps every refresh's changes.
- **Deep search** tries the neighbouring numbers of the list's numbered addresses and adds every channel that answers: on the whole list, a folder or a server (with the streams iptv-org knows there), each with its own limit of 3000 addresses. It shows an estimate, goes on where a stopped run ended, and keeps what it found.
- **Backup servers** (WebUI): a server of the list gets its backups as `host:port`. When the server fails, the player tries the same address on the backups at once, with a notice; a backup that plays for a minute takes over for the whole list.
- **Free-TV's lists** beside iptv-org's (From Free-TV), with the same window, search and following.
- **Folder menu** (long-press OK on a folder): Deep search and Check links. Addresses that answer with an error that may pass (403, server error, timeout) are counted apart from the dead ones.

### AI

- **AI subtitles on DRM live channels**, from the channel's own sound, without delaying the picture. It needs two connections; on a one-connection list the AI bar says so.
- **AI info box:** costs, providers and the AI details in a box that comes with the controls while an AI runs; three sizes and four positions (Settings › Display › AI info box).
- **Live captions:** rolling broadcast captions, written word by word as on SVT, ITV or BBC, are detected automatically and put together into whole sentences before translation.
- The AI cost estimate learns from your real usage, per recognizer and model, and the audio menu's AI row shows the recognizer, translator, language, output and TTS.

### Player

- **Quality menu → Auto switching** (on by default): the quality you pick becomes the target. When the buffer runs low the player steps down without stopping and comes back later. After a broken download the next piece comes from another quality, and the measured speed is remembered per network type.
- **Error panel:** the player's own short error code under the reason; Try with MPV when Media3 cannot start a live channel, and Open with Media3 back.
- **Catch-up for M3U lists** that give catch-up details (`catchup`, `catchup-source`, `catchup-days`).
- **Timeshift** starts faster after a pause.

## Added

- EPG search: exact phrases in quotes, external EPG sources chosen one by one, search in an external source without a provider.
- Stream info: for an address that redirects, the Server row shows the server that answers too.
- Channel list on TV: Right switches to the focused provider or view, as OK does.
- iptv-org: the country filter follows each feed's broadcast area.
- Recording error messages in your language.
- WebUI: group editing by country code, select all, a Favorite on/off button for the selection, and DRM in the channel editor.

## Changed

- A recording keeps to its set format (HLS, or the direct TS where set) for a minute before it switches; a switch shows on screen and as "TS stand-in" in Recordings, and a scheduled one goes back to HLS once HLS works again.
- The nightly refresh skips a provider with a running or imminent recording, and refreshes it afterwards.
- iptv-org following: adding a followed search again brings back the channels you deleted by hand; picking a country makes a country folder by default.
- WebUI ordering: ↑ sends a row or folder to the top, ↓ to the bottom.
- The folder menu's Choose provider is gone; the provider button of the bottom bar picks the provider.
- While you step through the channel list, the info panel waits until you let go of the key.

## Fixed

- Recording
- Timeshift
- HLS channels
- In-app update
- Backup server, subtitle translation, favorites, EPG search
- Private lists, iptv-org

## 2.6.1 (3875)

This release lets you choose which TV guide comes first — for every provider, a folder or a single channel — and keeps each programme's full details and pictures. Private lists bring channel lists of your own, in the app and on the WebUI, with iptv-org's free channels. Teletext arrives as subtitles and as full pages, AI-translated too. The AI voice-over can speak with the device's own voice, for free, and notices on the picture tell you whenever something changes behind the scenes.

## New Feature

### TV guide order on four levels

- A channel's own assigned guide comes first, then its folder's order, its provider's, and the global one.
- Settings → IPTV → EPG sources: an added guide can stand before the providers' own guides, for every provider.
- A provider's editor lists its guides in order, in the app and on the WebUI; a folder can have its own order (long-press OK on a folder → EPG order).
- Where an added guide comes first, a channel is matched by its exact name first, so provider-tailored guides match without assigning the channels one by one.

### Full EPG, on by default

- The guide keeps each programme's episode, category, age rating, live/new/repeat marks and cast; the marks show in the channel rows, on the programme cards and in the programme window.
- The guide's programme pictures show in the Live TV panel, the TV guide's side panel and the player's programme card, whole, never cropped.
- Channel logos can come from the guide: first, or only where the provider has none.
- Settings → IPTV → EPG settings → EPG mode → Fast keeps the lighter guide.

### Private lists

- Channel lists of your own, with no provider behind them: Settings → IPTV → Private lists, and IPTV › Private lists on the WebUI.
- Add a channel by its address (one stream address is one channel, its qualities its variants), from text or an M3U file; edit, number, hide, move and delete channels and folders, several at once.
- Copy channels from an M3U provider or another private list; a whole folder can follow its source at every refresh. Save the list as an M3U file.
- iptv-org's free channels, with the AiSubs iptv-org addon (WebUI → Addons → Browse addons → Recommended): search by name, country and category, then add the ticked ones or every one found. A followed search keeps its folders up to date: new channels come in, the dropped ones leave.
- Link check: the channels whose address no longer answers are marked, and can be hidden or deleted at once.

### Teletext

- Teletext subtitles as a subtitle track.
- The full teletext viewer in the player (Subtitles → Teletext…): subpages, Fastext links, a page number typed in, and a transparent view over the picture.
- Teletext pages translated by AI.

### Free voice-over with the device's voice

- "Device voice (free)" speaks the voice-over with the device's own speech engine (usually Speech Services by Google): no cost, no key. Settings, the player's AI menu, the AI subtitle translation window and the WebUI.
- It always speaks the target language you set; where the device has no downloaded voice for it, the engine's free online voice speaks, and a notice says so.
- With multiple voices, every speaker gets their own voice by gender; where a language has no male voice, men get a deepened one. With one voice, the voice can be chosen.
- Google Cloud's monthly free tier: how much of it this month's voice-overs used, with a notice at 80% and when it is used up.

### Notices on the picture

- Voice-over falling behind: more than 3 seconds late, a notice says by how much, in a place you choose.
- Server switch: when playback moves to another server of the provider, a notice names both servers and the reason.
- AI audio track: when the AI does not get the audio track you set, a notice names the one it gets, and the AI says so when the set track is back.

### Streams

- A stream with several versions (for example HEVC and MPEG-2) lists every one on the Quality chip; a version that did not play is marked, and playback returns to Automatic.
- Every audio and subtitle track on HLS streams with TS segments, with their roles in the menus (audio description, original language, hard of hearing).
- Live AI subtitles and voice-over on HLS streams with fMP4 segments (for example NHK's HEVC version) and on channels whose sound comes as a separate audio track, without the relay.
- Automatic zoom by the broadcaster's AFD: by default the black frame goes, without cropping.

### Phone: the player's channel list as on TV

- A tap plays the channel behind the list, which stays open; a tap on the playing channel goes to full screen.
- A swipe from right to left on a channel opens its programmes for the day; on a programme, its full information.
- The menu can be customised: the side bar and the bottom bar follow Settings → Side menu.

## Added

- **Text size of the app's own:** 50–150% of the device's text size (Settings → Interface & controls → Layout & appearance → Appearance), so the device can keep its large text for every other app.
- **Fonts for large text:** Atkinson Hyperlegible (made for low vision) and Roboto Condensed.
- **Soniox:** all of its 60 languages in the source and target lists.
- **Side menu:** Recordings, My media, File browser, RSS releases and Torrent can be added.
- **Multiview:** saved and default layouts can be edited in Settings → IPTV → Multiview.
- **Exact frame rate** read from the stream, with the measured one beside it; **Stream info → Tracks** lists the stream's audio, subtitle and teletext tracks.
- The audio and subtitle chips show how many tracks there are.
- **Channel info on switching:** choose the details it shows.
- Channels that ask for a Referer or User-Agent play.
- The cost counter names the models in use for speech recognition, translation and voice-over.
- Remove all failed recordings at once.
- **WebUI:** search and bulk moves in favourite folders, a Copy button beside each API key.

## Changed

- **Player:** the programme strip opens the EPG list — the playing channel's programmes in the channel list's place — in place of the old EPG window; the remote's Info key too.
- **Recording and timeshift take the version you watch;** a scheduled recording takes the best one. A quality you chose stays when the player restarts.
- **Watching while a download runs:** on a provider of two or more connections, a catch-up download leaves one free.
- **Live TV:** when the buffer runs dry, the player reloads at once, at most three times in ten minutes per channel.
- **Voice-over voices:** a speaker keeps the voice they started with, a new speaker starts on a free voice, and gender is recognised better in fast dialogues.
- The AI follows the audio track chosen on MPV too.
- The Live TV panel and the player's programme box change in place, without flashing; the player's quick list opens at once.
- Soniox and Gladia: their whole price shows as speech recognition, their own translation as $0.
- Faster provider refresh on large lists.

## Fixed

- DVR recordings
- Recording and timeshift on fMP4 HLS channels
- Seeking on TV
- Live Sport
- Voice-over voices and cost booking
- AI audio-track notice
- Frozen live picture
- Stream address added as a provider
- iptv-org window on TV
- Library tiles and folder hiding with large text
- Quick settings on phones
- Translations

## 2.6.0 (3786)

This release rebuilds Settings — the WebUI's menu with a search, and much that could only be set in the browser now on the TV too — and the player's Quick settings. The player buttons are arranged on a picture of the screen, separately for live TV and films; Right on a channel shows its programme list; channel search comes to Settings with the stream's quality; and manual EPG matching lets you pick the source. Live Sport, the "Live" guide rows and large provider refreshes are much faster.

## New Feature

### Settings, rebuilt

- The app's Settings follow the WebUI's menu, grouped by use: IPTV, Addons & TMDB, AI subtitles & voice-over, Playback & picture, Interface & controls, Network & integrations, Profiles & device, and Languages at the bottom.
- Pages that could only be managed on the WebUI now work on the TV and the phone too:
  - TV guide › EPG sources: the provider's own guide and the global sources, with their channel count, last refresh and how far each reaches. Download, switch on or off, reorder or delete a source, or add an XMLTV address.
  - Network & integrations › WebDAV: add, edit and delete sources.
  - Addons & TMDB › Film data services: each service's key status. The Movie of the Night, MDBList, TMDB and OMDb keys can be saved, checked and deleted, the IMDb package refreshed, and Simkl connected with a code (QR), synced and disconnected.
  - AI presets: listed in the player menu's order, the active one marked. OK on a name opens Edit, Move and Delete; editing works in a window, as on the WebUI.
- IPTV › Lists & folders holds the channel list and VOD list editors and the channel search; Favorites starts with the favourite list editors.
- The AI settings come in a new order: languages, recognition and translation, subtitle translation, subtitles and voices, context.
- Languages: the app and WebUI languages in a menu item of their own, with links to the audio and subtitle, film data and AI languages.
- Layout & appearance is split into separate pages, and "TV browsing" is now "Navigation & previews".
- Where a page is edited on the WebUI, the WebUI's switch, address and QR code are right there.

### Quick settings, rebuilt

- AI engine and Subtitles & voice are split into submenus, and Context is the AI engine's last one. The Display items are grouped by what they do.
- Two switches always stay in the header: "AI translator" and "Persistent" (the AI stays on across channel switches).
- Channel search is here too, under Settings.

### Player buttons, arranged on the screen

- The player's buttons are arranged on a small picture of the screen — top, middle and bottom, in order — in a window of their own, so the whole picture stays in view. From the Quick settings, from Settings and on the WebUI, where they can also be dragged.
- Live TV and films/series have their own buttons, switches and default aspect ratio. The film player starts as a copy of the live one.
- On live TV, Timeshift is one item: Pause in the middle starts it and the "Timeshift" button sits at the bottom; switched off, neither shows.
- Films can have a central Play/Pause on TV too, so ±10 s can go in the middle.
- New: a Recently watched channels button, Reload as an icon (its word can be added), and the clock and the playback time placed on the same picture.

### Timeshift: save when stopping

- Stopping an unsaved timeshift asks what to do: save it and stop, save it and keep recording in DVR mode (the live picture comes back), or stop without saving. Until now it could only be saved with the DVR button.
- A running recording shows a blinking red REC mark on the bar when the DVR button is not there; OK on it stops the recording.

### The channel's programme list on Right

- On TV, Right on a live channel shows its programmes in place of the channel list, in the same rows: time and title, a header at each new day, LIVE on the one airing now.
- OK opens the programme window (catch-up, recording, reminder). Another Right starts the channel, as OK on its row does. Left and Back return to the same row.
- In the player's quick list and in the Live TV and Favorite TV browsers.
- The quick list also shows the focused channel's current programme in a small window beside the channels. The live list is a little narrower to make room.

### Channel search in Settings

- Channel search — the Live TV search window — also opens from Settings › IPTV › Lists & folders and from the player's Quick settings, at full size.
- Under the small picture: the stream's resolution, frame rate and bit rate, so you see the quality a channel comes in.
- Without a search, browsing works like Live TV's folder column: providers and their country codes on the left, folders and channels on the right.
- On TV the small picture keeps its space: a second OK on a channel offers Open and Add to favourites. On touch screens the buttons stay under the picture.

### Channel menus and a new EPG window

- The All channels long-press menu has the same items as the favourites': Programme (EPG), Add to Multiview, Rename and Edit, with Hide at the bottom. In Live TV and in the player's quick list too.
- A renamed channel shows its new name in every list, in channel search and in the quick list, not only in the favourites. All channels rows show the provider's own channel number.
- Programme (EPG) opens a new window with the channel's programmes in single rows. "Assign" in its header shows where the guide comes from (source, channel, manual or automatic match), with "Assign another EPG" and "Remove the assignment". A channel without programmes offers the assignment at once.

### Manual EPG matching by source

- Matching a channel by hand lists every source's channel on its own row, with its current programme and how far its guide reaches; exact name matches come first.
- A channel in the list can be opened to see that source's programmes before assigning it.
- The source you pick becomes the channel's primary guide.
- The search is much faster — on a TV box under a second instead of up to a minute — with a real progress count, in the app and on the WebUI.

### Multiview

- The Multiview entry opens on the player menus' panel above its button, and the control bar stays.
- Saved layouts can be edited — order, delete, rename, add a channel from the navigator — and deleted. The channel playing can go into an existing or a new layout.
- "Add to Multiview" is in every channel's long-press menu, below Add to favourites, and in the history panel's long-press menu.
- Multiview can be shown in the side menu; it is hidden by default.

### WebUI

- The settings have a menu ordered by use; the side bar, the top tabs and the menu search follow it. After signing in, the page you asked for opens.
- The live rows of a provider's channel table have the alias field and the EPG column (status, source, manual mark, current programme, programme list, EPG matching), as in Favorites. The alias and the match belong to the channel, so the favourites show the same.
- The EPG matcher lists every source's channel on its own row, with how far its guide reaches and which one is in use.
- SMB: when adding a source, the servers, shares and folders the device can see are browsed and picked right there. A saved password is used only with its own server and account.
- The WebUI's access protection is set on the device, and signing out of the browser's session is in the profile menu.

## Changed

- Pickers and drop-down lists open on the current choice, not on their first row.
- Addons: OK on an installed addon opens its menu (switch on or off, settings page, remove), "Install new addon" only adds, and Import and export is an item of its own. The installed list takes one row per addon.
- Live Sport: downloading the schedule is the search's first visible step, and after a restart of the same version an unchanged schedule starts no new search. The search takes well under half the time it did.
- Live Sport settings (provider, countries, sources, TV guide) can be set before the match list loads, the same in the app and on the WebUI.
- Channels without a guide show their "Live" rows at once, and a real guide replaces them as soon as it arrives.
- A large provider's refresh takes about half the time, and the TV stays usable meanwhile.
- "Prefetch without AI too" shows only when an AI key is set: without AI it kept decoding in the background.

## Fixed

- Multiview
- TV guide matching
- Timeshift controls
- Channel search
- Providers list
- Channel loading message
- Translations
- WebUI channel search

## 2.5.5 (3709)

This release rebuilds Multiview — up to twelve channels, saved layouts you can also edit on the WebUI — shows a channel's quality variants as one row, and makes the TV guide many times faster. A live channel reloads by itself after a stream error, Settings open over the playing picture, M3U lists play DRM-protected channels, a subtitle you pick comes on without stopping the film, and the app is fully translated in every language.

## New Feature

### Multiview, rebuilt

- Start it from the channel playing, or continue a saved layout by its name.
- Up to twelve channels: from seven on, the small pictures stand beside and below the highlighted one.
- The focused picture has the sound and its own quality choice.
- ECO settings: how many channels keep moving and how often the still ones refresh. The last layout and every named one keep their own.
- On leaving, the chosen picture grows from its place to full screen and plays on in the same player.
- Adding a screen opens the channel picker in your favourites.
- WebUI: the saved layouts can be edited in the browser too — the same named layouts as in the app, with the starting focus, the enlarged screen and the ECO settings. If a layout changed after you opened it, the editor says so instead of overwriting it. The channel picker can start in All channels instead, per profile.

### Quality variants as one row

- Providers often list a channel in several qualities one after another ("Rai 1 4K", "Rai 1 HD", "Rai 1 SD"). The channel lists now show them as one row, with the qualities after the name: in Live TV's provider folders, in Favorite TV and in the player's quick list.
- The provider's own word stays ("UHD" beside "4K"). A name without a quality mark joins its marked variants as "Basic", and a quality listed twice is numbered ("HD · HD 2").
- The row plays your preferred quality: Best, Up to FHD, HD or SD, in the player's quick settings, in Settings › Playback & interface and on the WebUI under Picture. "Best" stops at FHD on a device that cannot decode 4K. A quality you pick by hand is kept for that channel.
- A quality button at the top of the player, after the aspect ratio, switches between the variants, in Live Sport too. When a variant gives no picture, the next one starts by itself, with a short note.
- CH+/CH− passes over the variants of the channel playing and lands on the next channel's preferred quality.

### Automatic reload after a stream error

- A live channel that was playing and stops with an error no longer waits on the error panel. The app first retries on the spot, with the last picture kept on screen, then reloads the channel with a fresh link, as Retry does.
- Up to three automatic reloads per channel in ten minutes; after that the error panel shows as before.

### A much faster TV guide

- Each guide source is stored in a file of its own, read and written at the same time. On a TV box a large provider guide (about 290 000 programmes) now refreshes in about 30 seconds instead of several minutes, and it stays quick while you watch.
- The first start after the update clears the old guide data once, on the startup screen, with its progress shown. The guides then come with their next refresh: at dawn, or right away with the refresh button.

### TV guide storage: full, or favourites and visible channels only

- A new "TV guide storage" choice in Settings → TV guide, in the refresh window, in Live Sport's settings and on the WebUI's EPG settings page: keep every channel's programmes (as before), or only those of your favourite channels and/or the visible ones (neither the channel nor its folder hidden). A hidden channel keeps no guide unless it is a favourite.
- The whole guide is still downloaded; the other channels' programmes are skipped, so the guide files stay smaller and the refresh is shorter.
- Changing it offers to refresh the guide right away.
- Live Sport: the matches come from the sport addon and stay, but on a hidden channel no match is found in the TV guide.

### M3U: DRM channels

- Channels of an M3U list protected with Widevine, PlayReady or ClearKey (#KODIPROP licence lines) play. AI subtitles, recording and Multiview are not available on them yet.

### Edit from the long-press menus

- Every folder's and channel's long-press menu has an "Edit" row: in Favorites, in All channels and in the player's quick list.
- It opens where you were. From Favorites: in the favourites' own folder list, at the folder, or with a channel's folder open, at the channel. From All channels: on the favourites side, at the folder, or among the folder's channels, at the channel, to put them into the favourites.
- In the player the window opens over the picture, and the film plays on.

### Own subtitles without stopping the film

- A subtitle picked from the search or from your own subtitles comes on the picture the way a stream's own subtitle does: the window closes at once, the film plays on, and another pick replaces it the same way.
- Provider films and series, debrid and network-share (SMB) files. DASH and DRM-protected streams still reload once.

### Complete translations

- The app and the WebUI are fully translated in every language. Until now many texts fell back to English.
- Misleading translations were corrected, and the form of address is now consistent within each language.
- Português (Portugal) is a separate app language beside Português (Brasil). On first start a Brazilian device gets Português (Brasil) and every other Portuguese device Português (Portugal); a language you chose earlier stays.
- The What's new notes and the user guide stay in English.

## Added

- Settings open in their own window over the current screen, from the quick settings and from a remote key set to open Settings, in the player too. The picture keeps playing, and closing the window returns the focus where it was.
- Player: a Reload button reloads the stream without leaving the channel; a remote key can be set to it too.
- Pause live TV: Play/Pause sits in the middle of the controls, and pausing live TV continues in timeshift.
- Live TV: the EPG refresh button in the channel view too, with the same choices as in the EPG view.
- Live Sport › Assign a channel: the small picture shows the stream's resolution, frame rate and bit rate. The bit rate is measured; on a TS stream it comes a few seconds after the start.

## Changed

- A provider's server change keeps its TV guide. When a provider moves to another server (a backup taking over, a quicker one chosen at night, one set by hand), its guide stays, and the next refresh downloads it from the new server: no more question, no full download.
- Live TV starts and switches providers much faster, most of all with large providers: Favorite TV no longer loads the provider's whole channel list first. Channel switching does less work in the background, so the new channel starts loading sooner.
- Saving the favourites from the Edit window is much faster on large lists, with a small "Updating favourites…" note, and cloud sync handles large favourite lists several times faster.
- Live Sport › Assign a channel stays open after a channel is assigned. Assigned channels are marked, and back on the match the focus lands on the list's first row, where the assigned channel stands.
- Every language list starts with English, then the app's language, then all the others in alphabetical order, in the app and on the WebUI alike.
- The long-press menus fit the screen: on a short screen the rows move closer, and if they still do not fit, the list scrolls. The live folder menu no longer has "Open history".
- Timeshift: OK opens the whole control row, with the focus on Play/Pause.

## Fixed

- Timeshift controls
- Favourite folder sync
- Channel list under the player
- AI subtitles
- Settings
- Channel switching
- Live Sport

## 2.5.4 (3639)

This release adds a search window to Live TV, favourites in three orders — Original, ABC and Custom — that you can arrange everywhere, and an Edit window to hide countries and folders and to arrange your favourites. Phones play Dolby, DTS and MP2 sound, films can jump to the scene after the credits, a crash report shows as a QR code on TV, and live AI voice-over gets in sync sooner, with less lag.

## New Feature

### Live TV: search window

- "Search" in the Live TV header opens a window that searches every provider's channels and folders by name. "Search in" chooses the providers, and your earlier searches stand as buttons: one press searches again.
- OK on a channel plays it in the small picture on the right. OK on it again asks: open it, or add it to your favourites — an existing favourite folder or a new one.
- A found folder opens to its channels; "The whole folder to favourites" adds it at once.
- Hidden folders and channels stay out, as in the list, unless "Show hidden" is on. The search window takes the place of Live TV's channel filter; Favourite TV keeps its filter.

### Favourites: Original, ABC and Custom

- Three orders for favourite folders and their channels. Original starts in the order they were made, and you can arrange it — it stays Original. ABC is one button whose arrow shows the direction; press it again to turn it round.
- Moving something while ABC is shown makes a new Custom order from the ABC order. Custom keeps its own arrangement until the next move in ABC replaces it.
- Arrange in whichever order is shown: the folder and channel menus on TV, "Arrange by hand" on a phone, the player's quick list, the Edit window and the web interface. Settings and the web interface list the orders as Original, ABC ↓ (A–Z), ABC ↑ (Z–A) and Custom.
- The arranged Original order syncs between devices that have this version; an older one keeps its own Original order.

### Edit window: hide and arrange

- Live TV, Favourite TV, Films and Series have an "Edit" button in the list header: a wide window with two lists. "Full list" hides folders: the shown ones on the left, the hidden ones on the right. "Favourites" manages your favourites — the same favourites as everywhere else.
- A "Countries | Folders" switch lists the folders by country or as one list. Tap a name to open it; the button beside a row moves a whole country or a single folder, and "All" moves a whole side. On Live TV, open a folder to move its channels one by one.
- In Favourites with Folders, the right side is your favourite list, in the same order as outside: ↑ moves a folder to the top, ↓ to the bottom, and OK on its name picks it up so the remote's up and down carry it until the next OK. › opens a folder to arrange its channels the same way. Films and Series favourites can be arranged too.
- A provider choice at the top switches to another provider's lists. There is no Save or Cancel: leaving the window, or switching provider, asks whether to save your changes.
- "Show hidden" brings the hidden folders back for now, and your edited list stays as it is.

### Phones: Dolby, DTS and MP2 sound

- Channels and films whose audio the phone cannot decode now play with sound: MP2 on many raw broadcast channels, Dolby (AC-3, E-AC-3), DTS and TrueHD. Before, they were silent, with "No audio tracks available".
- Devices that decode these formats themselves, like most TV boxes, keep doing so; Dolby passthrough over HDMI is unchanged.

### Films: jump to the extra scene after the credits

- During a film's credits, a "Skip to the extra scene" button appears where TheIntroDB knows when the credits end. It is always a button, even when skipping is set to automatic, so slightly wrong community times can never skip the ending.
- Where only a credits addon knows of a scene, a short reminder shows instead. It is switched off together with "Skip intro and recap".

### Crash report as a QR code on TV

- After a crash, the next launch shows the report, on a TV also as a QR code: scan it with your phone, and the report opens on the project site, ready to copy or share. The app sends nothing — the report travels in the part of the link the browser does not send — and addresses and file names are left out of it.

### EPG refresh, with a choice of what to update

- The EPG view's header has a refresh button (⟳). The provider's Refresh and the ⟳ button open a chooser: channel list, movies, series, the provider's EPG and each added EPG in its own row.

### Live Sport: assigning a channel with search and preview

- The manual channel assignment opens in a wide panel: search by any part of the channel name, choose which providers to search, and check a match in the small picture before you assign it. The WebUI's assignment page has the same search.

## Added

- Hidden folders and channels are per profile, like favourites, and can sync too, as an option per profile (off by default).
- Profile menu: "Add new profile".
- Country filter: country and language names and platforms (Netflix, HBO, Disney…) are recognized in folder names without a country mark, and Arabic folders go under AR.
- A remote button action, "List: back to the last watched channel": the list goes back to the channel in the small picture, in the list you watched it from.
- Cloud sync pairing: the TV's QR opens the phone app directly and carries the sync storage settings; cloud sync shows detailed progress and has a Stop button.
- AI translation with context: with an external translator (OpenAI or Gemini), each sentence goes with the two before it, only to help understand it (about 20% more input tokens; on by default, switchable).
- The player's recently watched channels show their provider's mark, in a wider panel.
- WebUI: a switch for the app's hidden groups; favourites transfer to several groups of the new provider.

## Changed

- Cloud sync recognizes an Xtream provider by its name and user name, no longer by its server: favourites come across even when two devices use different main servers. Update every device that syncs: an older version does not receive Xtream favourite changes from this one until it is updated.
- Live AI voice-over gets in sync sooner and lags less: it builds its lead before it starts, a long sentence goes to the translator at a comma, and each speaker gets their own voice more reliably. Subtitle voice-over pauses with the picture.

## Fixed

- Stability
- Cloud sync
- Live AI
- Voice-over
- Small picture
- Live TS playback
- Channel list after History and Favorite TV

## 2.5.3 (3561)

This release translates image subtitles (Blu-ray PGS and DVB) with AI, adds a per-channel volume boost up to +12 dB, and moves a provider whose main server fails to a working backup server in full. On the WebUI, favorites can now be carried over to another provider, and Live Sport switches providers faster.

## New Feature

### AI translation of image subtitles

- Blu-ray subtitles in MKV files (PGS) and the DVB subtitles of live broadcasts are pictures, so until now they could not be translated. The subtitle translator's own service (Gemini or OpenAI, with your key) now reads the picture first, and the text goes on to the usual translation. No extra library is added: the picture goes where the subtitle text already went.
- Pick the image track in the Subtitles menu, then the AI translation as before; the track is marked "Image subtitle (OCR)". A two-line subtitle sent as two pictures is translated as one.
- Teletext subtitles are not supported: neither player engine can decode them.

### Volume boost up to +12 dB

- For channels and films that are too quiet: the audio (♪) menu → Volume boost offers Off, +3, +6, +9 and +12 dB. Like the aspect ratio, it can be remembered for the channel, and one value can be the default for every channel without its own.
- A limiter keeps loud parts from distorting, and the ♪ button shows the boost while it is on.
- With Dolby audio (AC3, E-AC3) the app decodes the sound itself while a boost is on: a receiver gets PCM instead of Dolby, and surround over ARC becomes stereo. Without a boost nothing changes.

### Backup servers

- **A full switch.** When a provider's main server fails at a refresh (it refuses, gives a server error or does not answer), the provider moves to a working backup server: the channel list, the TV guide and the channels all come from there. The backup becomes the main server and the failed one a backup; favorites and History stay.
- **A channel that does not start opens from a backup.** The player quietly tries the backup servers, and the one that works becomes the main server. Not with the AI relay or the MPV engine.
- **Servers checked at every refresh.** At the nightly refresh the quickest server becomes the main one; at a manual refresh only when it is clearly quicker. The backups are ordered by speed.

## Added

- **WebUI: favorites transfer.** Favorites → Transfer carries a provider's Favorite TV folders to another provider, for example to a new subscription. Lists of the same service go over exactly; with another provider the folders are paired by name, and a list shows what paired before anything is written. Nothing is deleted.
- **WebUI: favorites file.** A provider's Favorite TV folders can be saved to a file, without the provider's address, account or stream links, and loaded onto any provider later.
- **WebUI: server status and notes.** Each server in a provider's form shows its login time, its last success and its last failure, and can hold a note.
- **Stream Info: the stream's measured bitrate.** A new row shows the stream's real data rate over the last 30 seconds; the Download speed row is the speed of your line, not of the stream. The Playback path row now shows only with the AI relay.

## Changed

- **Live Sport: faster provider switching.** After a provider switch, the channel search reads only the new provider's part of the TV guides, and switching back to a provider searched shortly before shows its result at once.
- **Phone: folders by swipe in the EPG view.** A swipe right on a channel's name opens the folder column, in Favorite TV too; a further swipe goes up a level, up to the providers.

## Fixed

- TV guide and EPG download
- History and recently watched channels
- Programme info in the player
- Live Sport
- One-connection accounts
- AI subtitles
- Subtitle track names

## 2.5.2 (3534)

This release adds skip intro and recap for series, channel switch info that can be smaller, a transparent control bar, folders in your provider's own order, and an up-to-date Live Sport list with channels you can assign by hand. The app's code is also leaner, and files on more network shares (SMB) now play.

## New Feature

### Skip intro and recap in series

- While an episode's intro or recap plays, a button shows in the corner of the picture; on a TV remote, OK presses it. The times come from the community database of TheIntroDB (theintrodb.org), so not every episode is known.
- Settings → Playback & interface → Playback UI → **Skip intro and recap**: With a button, Automatically or Off; also on the WebUI's System → Playback page.

### Less in the way of the picture

- **Channel switch info: size and position.** The channel card at the top and the programme bar at the bottom that show when you switch channels now come in three sizes (Large, as before, Medium and Small) and three positions (left, centre, right). Player quick settings → Display → Info shown on channel switch; also on the WebUI's System → Playback page.
- **Transparent control bar.** The player's bottom bar can drop its dark panel: only the controls keep a light background, and the focused button gets a stronger highlight. Player quick settings → Display → Controls shown on picture → Control bar; also on the WebUI's System → Playback page.

### Folders in your provider's order

- Live TV, movie and series folders now come as the provider sends them: an Xtream panel's or a Stalker portal's category order, an M3U file's own order. A–Z is still there: Settings → Favorites and lists → Provider folder order, or Folder order on the WebUI's Channels page.
- **M3U: Live TV only.** A switch in an M3U provider's settings: every entry of the list is a live channel, whatever its folder is called.

### Live Sport

- **An up-to-date list on opening.** Opened hours later, Live Sport no longer shows last night's matches as live: a panel checks the events at once. When several matches are past their time, the list is refreshed, and an entirely outdated list stays blurred until it is done. After a short break the list is simply shown.
- **Assign a channel by hand.** "Assign a channel" at the end of a match's channel list picks one of your channels for the match, or for every match of its league. It stands first under the match; a long OK on it removes it. Also on the WebUI's Sport page.
- **More channels for a match.** Channels whose program guide comes by name — for example a 4K feed without an EPG id — now appear among a match's channels, with their TV listing, and rank by their measured quality.
- **Stadium background.** The page has a softly blurred stadium behind it.

## Added

- **Actors and directors: In my list.** A chip in the filmography window keeps only the movies and series your provider has.
- **My media: genre filter.** A Genre chip beside the others, remembered separately for movies and series.
- **Discover: addons' own titles.** An addon's catalog in Discover also shows the titles that have no TMDB page, such as live channels, with the addon's own poster and name.
- **Programme picture in the EPG window.** When your XMLTV source gives a picture for the programme, its window shows it. The window is wide now, and its text scrolls with the remote.
- **Favorite TV star in the folder columns.** A provider folder that is already in Favorite TV gets a star in the folder column of the quick list and of Live TV, and a long OK on it offers Remove from Favorite TV.
- **AI keys checked when you save them.** A key saved in Settings → AI subtitles & voice-over or on the WebUI's API keys tab is tried with its service right away, and the answer shows under the field.
- **AI prefetch switch in the reserve panel.** While AI keeps the picture downloaded ahead, the player's network reserve chip shows "AI", and its panel has the Prefetch without AI too switch.
- **Stream info on a remote button.** A new action in Settings → Playback & interface → Remote control → Customize remote buttons: during playback it opens the Stream info panel.
- **Optimization notice after an update.** On the first start after an update the app's code is still being optimized, and until then the picture can stutter. A panel shows what is still running and closes when it's done.
- **Network share errors: technical details.** When a file on a network share fails to play, the error screen shows what the share negotiated, how long opening and reading took, and the last error. A photo of it is enough to find the cause.
- **WebUI: remove a group from favorites.** On the Channels page a group that is already in favorites offers Remove from favorites instead of To favorites, and an opened group has the same button in its heading.

## Changed

- **Full code optimization.** The app's code is optimized more thoroughly when it is built: about 16% less program code and half as many classes to load.
- **Voice-over keeps a steadier pace.** After catching up with the picture it no longer slows down below 1.1×, so it doesn't drag after a fast stretch.
- **My media and RSS: filters in the header.** Every filter is its own chip now, as elsewhere in the app; the Filter window is gone. Decade (both pages) and Title age (RSS) were removed.
- **Provider series: wider episode window.** An episode's info window is as wide as for TMDB series, with TMDB's picture and description first and the provider's as a fallback.
- **Episodes in English when untranslated.** If TMDB has no description or title in your language, the English one is shown.
- **Player quick settings: the Other tab is now Display.**
- **Help follows the current app,** with new chapters on the folder column and side menu, quick settings, Discover, addons and Live Sport; in English and Hungarian.
- **WebUI: "New addon" is now "Install addon",** and the Help page points to Settings → Web interface for the address and QR code.
- **The advanced reserve range (target and tolerance) is off for now;** a saved setting no longer applies.

## Fixed

- Playback from network shares (SMB)
- EPG download
- Live HLS playback
- Live AI on TS streams and on TS/HLS switching
- Channel navigation in Live TV and the side menu
- Picture stalls during playback and when AI subtitles start
- Folders on tablets and phones in the EPG grid view
- The last list and channel when you come back to the app
- M3U film and series detection
- Forced subtitles
- Window buttons on narrow screens, refresh progress on phones
- Translations in the folder menu
- WebUI

## 2.5.1 (3479)

This release completely renews AI subtitles and voice-over: switching them on no longer stops the picture, and within about 3 seconds the translated subtitles and voice-over arrive and catch up with the picture by themselves — on live TV, provider movies and downloaded files alike, on single-connection accounts too. Arabic arrives as a new language, laid out right to left, and Multiview works over the connection limit.

## New Feature

### Renewed AI subtitles and voice-over

- **No interruption.** Switching AI subtitles or voice-over on no longer stops or delays the picture: in about 3 seconds the first translated line arrives, and the voice-over catches up with the picture by itself.
- **Movies and downloads too.** On provider movies and series, downloaded files and your own media, AI starts just as fast, and again quickly after seeking.
- **No extra connection.** The AI listens to what the player already receives, so it works with providers that allow only one connection: live TV on HLS and TS, and provider movies, HLS included.
- **No buffer to set.** The app keeps the head start the translation needs by itself; the AI buffer setting is gone.
- **Prefetch for an instant start** (AI settings → **Prefetch without AI too**, on by default): with an AI provider set up, the app keeps a little audio ready even before AI is on, so the translation starts at once. It can be switched off.
- **Sync indicator.** Right after the AI countdown, a small **Syncing…** label shows how far the voice-over (or the subtitles) trails the picture, as measured, and **In sync** once it has caught up. Within the first minute it comes back if the voice-over falls behind again; after that it stays away. It follows the **AI warm-up status** switch.

### Arabic, right to left

- **Arabic interface.** The app can be switched to Arabic, and the whole layout is mirrored: the side menu, the folder column and the quick list stand on the right, and Left and Right on the remote follow what the screen shows. Seeking, the playback bar and the TV guide's timeline stay left to right. Numbers use Latin digits. The web interface stays left to right and is still mostly in English.
- **Film data in Arabic.** Titles, descriptions and the rest of the film data can be shown in Arabic.

### Multiview over the connection limit

- When the account allows fewer connections than the Multiview has tiles — even just one — the tiles take turns, and between their turns each keeps playing what it has already loaded. The turn time can be set.

## Added

- **Keep AI on when switching channels.** A new switch keeps AI running on the next channel: in the player's Quick settings → Presets, under AI subtitles & voice, and in the AI settings of the app and the web interface. Off by default.
- **Quick settings: original volume under the voice-over.** In the player's Quick settings, under AI output, a slider sets how much the original sound is lowered while the voice-over speaks, adjustable while watching. It shows only with voice-over on.
- **WebUI: film data language.** It can now be set on the Preferred languages page too.

## Changed

- **Voice-over keeps up.** It starts together with the speech, reads faster while it is behind — up to 1.7× until it is first in sync, 1.55× after — and the silence around each sentence is trimmed.
- **Speaker voices.** Each speaker keeps their voice more reliably, and male and female voices are told apart much more accurately.
- **Subtitles and voice-over in sync with the speech,** with the Gemini and OpenAI translators too.
- **Changing the translator** during playback brings the voice back in a few seconds instead of about half a minute.
- **Soniox v6.** The new Soniox real-time model: more accurate recognition, speaker separation and translation.
- **AI models.** Newer Gemini and OpenAI models replace the ones being retired; a retired model in your settings or presets switches to its successor.
- **Live TV plays HLS by default** where the provider offers it, so switching AI on or off or changing channels no longer jumps between TS and HLS. A TS choice you made for a channel stays; the provider default is called **Automatic (prefer HLS)**.
- **Live TV: AI never delays the picture.** It no longer falls back to the delayed relay on its own; where it cannot listen in, AI stays off and the banner says why.
- **Single-connection accounts:** when the provider still counts the previous channel, the player shows **Provider busy, waiting…** and tries again, instead of an error.
- **On phones, upright:** subtitles sit under the picture, and the channel card and programme bar stay clear of the camera cutout and the navigation bar.
- **Provider movies and series: no translation of the stream's own captions (CC) for now.** AI stays off and the banner says so; AI subtitles from the audio work as above.

## Fixed

- AI subtitles and voice-over start
- Channel switching on single-connection accounts
- AI on 5.1 audio
- Channel list with many hidden groups
- Gemini and OpenAI translation
- Chinese and Japanese translation
- Arabic and Hindi AI subtitles
- Live AI after switching channels

## 2.5.0 (3404)

This release makes getting around smoother on TV and phone: the hidden side menu comes over the picture on every page, phones get the TV's channel navigation, the folder column gets a provider level, Live TV offers to match the screen's refresh rate to the broadcast, and Live Sport's favourites switch by section.

## New Feature

### Live TV: refresh rate matched to the broadcast

- **Live TV measures the broadcast's frame rate** while it plays. When it does not sit evenly on the screen's refresh rate, a window asks: **Match the refresh rate?** — for example **Switch to 50 Hz** for a 25 fps broadcast on a 60 Hz screen.
- **Don't ask again:** ticked with the switch, it matches without asking from then on; ticked with **No**, it stays off.
- **A yes is kept per channel:** the next time that channel starts, the switch comes with the loading.
- **It asks sparingly:** 5 seconds after a channel switch, never over an open menu, and after a No not again for the same rate while the player stays open.
- **Settings → Playback & interface → Resolution and refresh rate → Live TV and catch-up:** Ask first (the default), Match automatically, or Off. Also in the player's quick settings (Other) and on the web interface (System → Picture). TV only.

### TV: the hidden side menu, over the picture

- **Auto-hide the side menu on TV** now hides the menu on every page, Movies and Series too.
- **Back at a page's top, or a long Back anywhere,** brings it over the current picture, as the quick menu does: the page does not move aside, and the screen does not change — on Live Sport, Favorite VOD, Settings and Discover too.
- **It hides again** as soon as the focus leaves it. Back on the menu still asks whether to exit.

### Phone: the TV's channel navigation

- **The small picture upright too:** Live TV and Favorite TV have the live picture on top of the channel list in portrait as well, as Live Sport does.
- **Folders with a swipe right** on the channel list: under the picture in portrait, on the left beside it in landscape. Swipe right again for the TV's levels (country, mode, provider), left to go back. Live TV and Favorite TV open in the last folder; the full-page folder view is gone.
- **Favorite folders:** a long press in the folder column gives the TV's menu — Move up, Move down, delete.
- **The player swipes like the TV's arrow buttons** on a live channel: from the left for the quick list, from the right for the quick settings (before: a swipe up), up and down to change the channel. A live channel you can rewind seeks with a sideways swipe, as on TV.

## Added

- **A provider level in the folder column:** past folders, country and mode, one more Left lists your providers — in the channel list and in the player's quick list.
- **Live Sport: favourites switch by section.** The top row of the Favourites window has a chip for each section — **Players, Teams, Sports, Leagues** — that turns its whole section on or off. Before them, **All favorites** turns every section on; while any favourite is on, it reads **Clear** and resets the page: no favourite picked, and All sports again, whatever the page's own sport chip had picked. Each section's **+** stands right after its title, and favourites still switch one by one.
- **Live Sport: IPTV** in the views menu (Live, Today, Upcoming, Results): ticked, only the matches with a channel found in your lists show. "· IPTV" on the chip shows it is on, until the app restarts.
- **Live Sport, tennis: each set's loser in red.** A finished set's loser's games are red and the winner's light, whoever won the match — in the match rows and on the draw's cards.

## Changed

- **Deleting a provider runs in the background.** The window has a **Run in background** button (Back closes it too), and the menu bar shows where the deletion is, step by step, with counts — for example "Removing movies (3/5)". Deleting from the provider's page or from the web interface shows the same.
- **Live Sport's Favourites window:** the section chips replace the Every match, All sports and Favorite sports & leagues chips.
- **The "TV broadcasts at 50 Hz" switch** gave way to the refresh rate matching above; where it was on, Live TV now matches automatically.

## Fixed

- Favorite TV on phones

## 2.4.5 (3383)

This release gives Live Sport a new look with one channel list and the channels' picture quality measured and ranked, adds favourite leagues, brings the folders into the player's quick list, loads the programme info of the channel lists at once, keeps your favourites' RSS releases for later, lists History from every provider, and can start the app on boot.

## New Feature

### Live Sport: channel quality, measured

- **In Live Sport, hold OK on a match's channel** (touch and hold on a phone) for its menu: the channel's qualities to choose from, the order of the match's channels, and **Measure their quality**.
- **The measuring** opens each channel of the match for about two seconds and reads its picture: resolution, frame rate and bit rate (for example **1080i/25** over **4.8 Mbps**), shown at each channel's right edge. Providers are measured side by side, each within its own connections. Results are kept for 30 days.
- **Best on top:** when the measuring ends, the list orders anew, the best picture first, focused and playing in the small picture.
- **Channel order:** Language, Language then quality, or Quality then language (the default).
- **Web interface:** Live Sport → **Channel order**, and a **Measure the channels' quality** button in each match's details.

### Live Sport: favourite leagues

- **+ League** in the Favorites window picks a league or a tour from the sports' tree — the Bundesliga in football, the ATP in tennis — with a search above it. Its chip shows how many matches it has; OK shows them, a long OK removes it.
- **Favorite sports & leagues** marks all your favourite sports and leagues at once.
- **A favourite and the leagues together:** with Carlos Alcaraz picked and the Bundesliga chosen, the matches of both show — one never hides the other.

### Folders in the player's quick list

- **Left opens the folder column** beside the channels, and every further Left goes a level up: folders → country → mode (Favorites, All channels, Channels with catch-up). OK picks, Right steps back down. A provider group's folders are merged, each with its mark.
- **Long OK on channels and folders,** as in the channel list; on a channel, the player's programme window, where past programmes play from too.
- **The programme beside the name** with a progress strip; the header always reads "Provider · Folder".
- **The live quick list stays open:** OK plays a channel and keeps the list; OK on the playing channel, or Right, closes it.
- **One list:** the folder and the channel you pick in the player are where the channel list stands when you go back, and the other way round.

### Start on boot

- **Settings → System & data → Boot,** at the top: **Start on boot**, off until you switch it on. The app opens by itself when the device starts up fully (after a restart or unplugging), not when it wakes from standby.
- **Android 10 and later** let an app open by itself only with the **Display over other apps** permission. Switching on opens the system's page for it, and the line under the switch says whether the app has it.
- **No such setting on the device (Fire OS 8)?** Grant it once from a computer: `adb shell appops set com.qsparks.iptv.aisubs SYSTEM_ALERT_WINDOW allow`
- **Web interface:** System → Boot.

### RSS releases kept for later

- **Your favorites' releases are saved.** When an RSS feed lists a release of a film or series in your Favorites, it goes into a saved list as well, so it stays downloadable after the feed has dropped it. Where to watch shows it as before, marked **saved** once it has left the feed.
- **A series, episode by episode.** In a series' episode list, an episode with RSS releases has a small RSS icon, and its ▶ source picker has an **RSS releases** row with that episode's releases only.
- **Nightly scan.** RSS → Feeds: **Nightly scan** at an hour you choose, off until you set one. Web interface: Network → RSS.
- **Web interface: Torrent → Saved RSS releases.** The saved releases by title: send one to a torrent client, or delete it.

## Added

- **TV: a navigation tip on the channel list:** Left for the folders (while watching too), Up and Down to step through the channels, Right for the quick settings while watching — and every button can be set on the web interface's Remote control page. It shows once a start until "Don't show this message again" is ticked.
- **The clock and the playback time at the top or bottom center** too, besides the corners. At the top center they step aside while the channel info shows after a switch; at the bottom center, while the programme bar does.
- **Live Sport: Days ahead** (Live Sport settings, and the web interface): how many days after today the matches are listed — 1, 2, 3 (default) or 7. Fewer days: a quicker page, less memory.
- **Live Sport: a one-time tip** tells about the channel menu, at the first match with more than one channel.

## Changed

### Live Sport

- **One channel list.** The list beside the matches and the match view's channels work the same now: OK puts a channel in the small picture, OK again plays it full screen through it.
- **An info box over the small picture** with the match's few facts; OK on it lists every TV channel showing the match.
- **The page's head:** a cup instead of the title, Settings by its icon; the search moved into Favorites (**+ Player**, **+ Team**).
- **CH+/CH− steps through the match's channels** when you start one from Live Sport, and the quick list shows them too.
- **Picking a whole sport keeps your leagues:** marking football keeps the leagues you picked in it, and they come back when football is unmarked.
- **The league and the Favorites chips keep their width:** a long name shortens, its "+2" stays.
- **Listed channels under their other names too:** a channel a TV listing names one way and your list another, or only by its guide ID.
- **A tennis draw opens at the running match.**
- **On phones:** upright, a match's page has the small picture on top and the channels under it; on its side, the first tap shows a match on the right with its picture, the second opens its page.

### Elsewhere

- **The programme info of the channel lists loads at once,** for every row in view together — in the quick list too, much faster.
- **A stale TV guide asks first:** browsing no longer downloads every outdated guide quietly; a window asks (Refresh now, Not now, Not today) and names the provider. The nightly round no longer gets stuck on a provider that does not answer.
- **History lists the channels of every provider of your profile,** the latest first, each with its provider's mark. The player's recent channels list shows the same channels.
- **Web interface: addons in groups** (sources, catalogs, subtitles and more), each in an order you set; the source list and the subtitle results follow that order.
- **The player's TV lists have a darker shade,** easier to read over a bright picture.

## Fixed

- Live Sport, phone preview picture, web interface Changes page

## 2.4.4 (3296)

This release brings search and favourites to Live Sport — a Favorites window with each team's and player's info and news — more leagues and tables from TV listings, places beside the names, ±10 s buttons and the playback time on the picture, and a faster Xtream refresh that falls back to a backup server.

## New Feature

### Search and favourites in Live Sport

- **Teams and players by name.** A search field beside Favorites looks through every view and league at once: "man city", "sinner" or "psg" find the team or the player, and the list shows their matches live, to come and played. The sport addon's search finds players with no match on the page too — "szobo" finds Dominik Szoboszlai · Liverpool — and the list shows his club's matches.
- **Follow from the search.** Every team and player found has a star. A player can be followed on his own (his club's matches come with him) or with his club.
- **The Favorites window.** The Favorites chip opens a window like Settings: Every match, All favorites and Favorite sports on top, then your Players, Teams and Sports. Picking a favourite shows its matches and switches on the views they are in (Live, Today, Upcoming, Results).
- **Favourite sports as a filter.** + Sport adds any sport, not only those with a match now — netball, field hockey or padel too — found by typing.
- **A favourite's info.** A long OK on a favourite offers Remove or Info. Info shows what is known of it: playing now, the next and the last match, the last results, a team's record, place and news, a player's profile and news — for a club with no match in the schedule too.
- **Web interface:** the Sport page searches the same way, with the same stars.

### More leagues from TV listings

- **Matches the schedule lacks** — Serbian and Croatian leagues, lower divisions and more — come from TV listings, with the channels that show them, country by country ("TV listing: Arena Sport 1").
- **Their league tables too,** with promotion, play-off, play-out and relegation in colour.
- **A second opinion on the kick-off:** another source's start shows when it differs ("Other source: TDB 18:30").
- **EuroLeague with live scores** and its table.
- **A source chooser** (ESP, TDB, SRC, ELA, EPG): each source alone or several together.

### Places and rounds

- **A place beside every name** where a table or a ranking has one: a team's place in the table of the match's own competition — its league, or the European cup it plays in — and a tennis player's world ranking, "(150+)" for one outside its top 150. On the web interface too.
- **The tennis round in the match header:** "ATP Basel · Round 1 (R32)", the qualifying rounds too.
- **The match's own rounds on the draw chips** (QR1, R32, R16, Quarterfinal, Semifinal, Final); a tournament's full draw under Tables keeps every round, doubles too.

### ±10 s and the playback time on the picture

- **±10 s buttons beside Pause,** for phones above all, where there is no remote: Quick menu → Other → Controls shown on picture (off by default). On VOD, recordings, DVR timeshift and most catch-up.
- **The playback time on the picture,** like the clock: remaining, elapsed / remaining, elapsed / total, the end, or clock / end, in the corner you choose — Quick menu → Other → Playback time on picture, or Settings beside the clock. Only where the end is known.

### A faster Xtream refresh

- **Only what changed is written:** a big list's refresh no longer rewrites every entry, and the movie and series lists are processed on several cores at once.
- **A failing server falls back to the provider's backup servers,** one after the other.

## Added

- **Addons: a new version is shown and taken in one press.** In the addon browser (app and web) "Update" stands in place of "Installed" when the addon's server runs a newer version, and the Refresh chip says which version it brings in. Live Sport offers to update the sport addon when its server runs a newer one; Settings shows its version.
- **Live Sport: Guide events on or off** (Settings chip): the programmes found only in your TV guides. Many of them are not live, so a new install has them off, and switching them on shows a short warning. The sources' matches are still matched with your guides.
- **Live Sport: the Settings chip** holds the provider, the countries and the sources in one window; the league chooser narrows by typing; the chosen sports and leagues are kept per profile.
- **Every match has a time span and a progress strip:** the guide's end when a channel's guide names the match, else the sport's usual length.
- **Reminders:** a bell in the TV guide, and a reminder from the player's guide too.
- **Phone: reminders and recordings with the app closed.** The exact alarm needs no permission, and Settings → Recordings / DVR → Background recording shows the notifications, the exact alarm and the battery state, each leading to its system switch.
- **Provider groups: the Favorites folders merged by name,** like the group's other folder lists; an order you set yourself still comes first.
- **Live Sport on TV:** a refresh or a channel search shows its progress in the In progress window, and the TV menu's progress icon turns.

## Changed

- **Live Sport: the match you watch stays** in the list even when it is over; it goes a minute after you pick another.
- **Live Sport: more accurate channel hints:** from a TV listing only on the listing's own country's channels; a channel named for several matches at once comes after the sure ones; a match in your guide and in a TV listing shows under both sources, once.
- **Live Sport on TV: a denser right panel,** so more channels fit; on phones the match header shows the surnames.

## Fixed

- Fixes in Live Sport, provider groups, the provider picker, the addon manager, the refresh progress and memory use.

## 2.4.3 (3240)

This release brings reminders for programmes and matches — with a DVR recording for a match — the channel changes after a list refresh, new movies and series in the Library, tennis draws and more sports in Live Sport, and a longer, more accurate TV guide from the EPG sources you add.

## New Feature

### Reminders (TV guide and Live Sport)

- **A programme or a match, one reminder away.** In the TV guide's programme window, and in Live Sport's match view on the bell beside the start time: when it comes (at the start or up to an hour before) and what it does — an alert, or a switch to the channel at the start after a 15-second countdown. Your last choice is the next reminder's default.
- **With the app in the background,** Android does not let an app come to the front by itself: a notification comes instead, and when you open the app it tells you the programme is already on.
- **A match's DVR recording too.** The match's reminder window has a Recording chip: it records the match's best channel for as long as the sport usually takes (football 2:00, tennis 3:00, others 2:30), changeable from 1:30 to 4:00. When the schedule moves the match, the recording moves with it. A red dot marks the recorded matches.
- **A Telegram message as well.** A reminder can also message your Telegram through a bot of your own: set it up on the web interface under Integrations → Telegram, linked per profile.
- **Web interface:** a bell in the programme lists, Media → Reminders, and the reminder and recording on each match of the Sport page.

### Channel changes

- **What a list refresh changed.** After a provider's list is refreshed: the new channels, the gone ones (marked when they were a favourite) and the renamed or moved ones, for the last five refreshes of each provider. In the Library on the Channel changes tile; on the web interface under Providers → Changes.

### New movies and series

- **New movies and New series tiles in the Library:** the titles added since you last acknowledged them, whatever folder they are in, with every filter and order of the folder grid.
- **Favourites filter on the VOD grids:** your Favourite VOD, or the titles of your favourite folders.

### Tennis draws (Live Sport)

- **Every running tournament, round by round.** Under the Tables chip, Tennis has the draws next to the rankings: singles and doubles, from qualifying to the final, opening on the round in play. Each match on a card with the games of every set in one line; a live match shows its live score, and OK opens the match view.
- **From the match view.** On a tennis match the draw is the default view on the left, on the match's own round; the Draw chip beside the tournament name opens it too. On the web interface: Sport → Draws.

### More sports in Live Sport, from the TV guide

- **The sports the schedule does not carry** — water polo, swimming, athletics, handball, volleyball, cycling, golf, snooker, gymnastics, figure skating and more — come from your own TV guides. A programme whose title opens with the sport's name, in the guides' many languages, is a broadcast; one competition at one time, on whichever channels, is one event, with its own row in the sport chooser.
- **One race, one row.** The same competition named in different languages ("Il Lombardia", "Tour de Lombardie", "Lombardei-Rundfahrt") is one event, and so is a channel's broadcast that two guides title differently.

### A longer TV guide

- **EPG days ahead, 1 to 14 days** (Settings and the web interface's EPG settings, 8 by default): how far ahead the guide is stored.
- **The next source continues a channel.** When a channel's guide ends in one source, the next source that has it continues from there, so a short provider guide no longer hides a longer one you added.
- **Your added sources, in your order.** On the web interface's EPG sources page each added source shows how far its guide reaches, and the ↑/↓ buttons set their order: per channel, the first source with a programme wins and the next ones continue it. The provider's own guide stays first, and it can be switched off on its own while the added sources keep matching its channels.

### Always-on clock

- **The time, or the date and time, always on the picture,** in the corner you choose: from the player menu or Settings → Player interface. Faint and without a box, it drifts a few pixels each minute against OLED burn-in.

## Added

- **Live Sport shows each event's time** in place of "Live": its start and, where the TV guide says, its end — red while it runs, with a bar of how far it is. A running match's clock or time on court stays beside its league.
- **Live Sport lists the channels in your languages first:** the audio track's first and second language from Settings, then the rest.
- **Live Sport offers a refresh** when the channel lists or TV guides behind it are a day old, and asks about a provider whose guide or live channel refresh is switched off; the channel search runs again after the refresh.
- **Running tasks on the TV menu:** every refresh, download and backup in progress shows above the clock on the side menu; OK opens them with their progress and Cancel. The provider window shows its providers' refreshes on top.
- **Web interface:** Sport → Matching lists the event channels that matched no match; the EPG "Refresh now" can refresh the active provider (or provider group) only; the IMDb ratings refresh moved under Integrations → IMDb.

## Changed

- **More accurate matching of the TV guides you add.** A channel's country comes first — from its name, a trailing country mark or its group — so it never takes another country's channel of the same name. Provider labels and accents no longer hide a name; a look-alike name with another number, or a "+" channel, is not taken for the channel; stand-in "No Data" programmes are left out.
- **A channel change loads the stream once,** instead of up to three times: less work for the box's decoders and no extra provider connection while switching.
- **A decoder that does not start says what to do:** when the device's hardware video decoder fails and no fallback can play the stream, the error suggests restarting the device if other streams fail too.
- **Live Sport:** a tennis channel showing the match on court is listed first, a doubles broadcast is no longer a singles match's channel, and a tour's general broadcast is listed only on channels that hold the tour's rights in their area. Arabic-named event channels are matched to their matches, and F1 Academy races are no longer listed as Formula 1. The tabs are Live, Upcoming, Today and Results; the Tables menu folds by sport.
- **Chips:** an active chip is marked by its thin frame with white text; yellow means the focused one.

## Fixed

- **The folder header search works again** in Movies and Series, and the Favourite movies view searches your favourite folders only.
- **Presets no longer change the subtitle languages:** a preset describes the AI engine only; the source and target language stay as you set them.
- **A tennis draw that failed to load** is tried again after 30 seconds instead of five minutes.

## 2.4.2 (3194)

This release brings a quick menu for the remote and a beta channel for the Fire TV build: switch it on, and new features arrive for testing before they go out to everyone. The remote's "Open main menu" now opens the menu where you are, and forced subtitles can be kept on.

## New Feature

### Quick menu

- **Your own places, one button away.** Set any button to "Quick menu" (Remote control → Elsewhere, a long press works too). It opens a small window with the places you picked, two to a row with their icons; OK goes there, Back closes it.
- **Pick and order the places.** Library, Live TV, the TV guide, Movies, Series, Favorite VOD, Discover, Live Sport, History, Settings and every other place of the app's navigation. Ten common ones are in it from the start; choose and order them on the Remote control screen or on the web interface (System → Remote control → Quick menu).

### Beta updates (Fire TV)

- **Try new features early.** Settings → Version and updates → Beta updates (on the web interface: System → Updates). Switched on, the in-app update also offers the pre-releases published here on GitHub, marked "beta"; the normal download link stays on the released version.
- **Leaving the beta.** Switched off, a beta build stays until the next normal release passes it. Going back at once needs a reinstall, as Android does not install an older version over a newer one: make a backup first, remove the app, then install the normal release.

## Added

- **Live Sport on a button.** Live Sport can be set to a remote button of its own, as the other places.
- **Forced subtitles always on.** A new switch turns on a stream's forced subtitle track (the foreign-language lines and on-screen signs) even when no subtitle was chosen, whatever its language. In the app under Language, on the web interface under Subtitles → Settings.

## Changed

- **"Open main menu" stays where you are.** On Live Sport, Favorite VOD, Discover and Settings the focus steps onto the page's own menu item, and the page stays open. On a title page it goes one level up, to the place it was opened from, and opens the menu there in the same press.
- **Library from a button or the quick menu** puts the focus on the Library's tiles, not on the menu.
- **Web interface:** the Subtitles page has a Settings sub-tab (the subtitle style moved there too).

## Fixed

- Opening Live Sport from the menu no longer moves the focus onto the menu's Library item a moment later.

## 2.4.1 (3177)

This release brings Live Sport: the day's matches, paired with your own channels and EPG, with a live picture, live scores, tables, player profiles and followed teams, on TV and phone. Around it, the TV menu opens over the content with its names, addons can be browsed and added inside the app, and Live TV's EPG view behaves like the channel list.

## New Feature

### Live Sport

- **The day's matches, on your channels.** Live Sport is a new place in the menu. It reads today's matches from a sport addon and looks them up on your own channels and in your EPG: event channels named after the match, programmes naming both sides, and a tour broadcast while a match of that tour is played. Every match shows which channels carry it, best first, with the provider and the quality.
- **A sport addon is needed.** Live Sport works with a Stremio-style addon that serves a sport catalog. Fire TV builds list one in the addon browser's Recommended row; the menu item appears once an addon is installed.
- **Match view.** OK on a match opens it: the live picture of a channel on the right, the channels under it, and on the left a live scoreboard, the live data or the league table, switchable at the head. OK on a channel shows it in the small picture, OK again goes full screen.
- **Live data.** Events, minute by minute, statistics, lineups with player profiles, form (last five and head to head), and the match report after the final whistle, where the addon has them.
- **Tables and results.** League tables from the Tables chip or from a match; a side's results and its coming matches from its own menu. The tennis world rankings as a table.
- **Follow teams and players.** OK on a name follows it; a small star marks them everywhere, and the Favorites filter shows only their matches.
- **Filters.** Live / Today / Upcoming / Results views, a sport and league tree, your followed teams, the providers to search (all, the active one, a group, one provider) and the countries of the channels.
- **Tennis.** ATP and WTA tours as groups, a tennis scoreboard in the row and in the match view (sets in order, the running set in the live colour), time on court from the moment the match was seen running, and tour broadcasts ("ATP/WTA Tennis") in a section of their own.
- **Formula 1.** Race weekends as sessions with their channels, the championship standings and driver profiles.
- **Live scores as they change.** An addon that pushes sends every change at once; the page reads the others every 30 seconds while something is live.
- **Fast.** The channel search runs with several providers and guides at once in a window of a day and a half, and the last result is kept on disk: the page opens with it at once, even after a restart, and refreshes behind "Refreshing…".
- **On the phone too.** The same page by touch; a match opens as its own page, the tracker goes full screen with a tap.

## Added

- **Addons: browse in the app.** The Addons list has "Browse addons" next to Add; it shows the same catalog as the web interface, and an addon can be added from it.
- **Backup** includes Live Sport's followed teams, country filter and provider scope.
- **Web interface:** a Sport page with the same matches, filters and channel lists.

## Changed

- **TV menu opens over the content.** On Back to the menu, the narrow side menu opens to the right with the items' names beside the icons and a soft edge; the content behind it does not move. It closes as the focus leaves.
- **Chips.** A chip that is on has a thin frame and a yellow label; the focused chip has a thicker frame.
- **Live TV, EPG view.** Back on a programme goes to the channel name first, then to the folders; after choosing a folder the folders stay up until OK on a channel, as in the Channels view; the programme description sits on the same card as the channel info.
- **Channel list.** The focused row shows the running programme alone, a size larger; the next programme is in the panel above.
- **Live Sport icon.** A trophy instead of a ball in the menu and on the web.

## Fixed

- Leaving Live Sport closes its channel; Live TV starts with the logo video, and no second connection is opened.
- Back from a side's match list keeps the focus in the match view.
- A match with only tour broadcasts starts with the live scoreboard in the picture and the focus on the first broadcast; a tour channel starts only on OK.

## 2.4.0 (3102)

This release turns Favorite TV into Live TV, one place with a channel scope and a guide view that swaps only the list for the grid, on TV and phone. It adds provider groups that work as one provider, IPTV favourite movies and series, hiding of folders and channels, a refresh schedule of its own for every provider, and a TV menu you arrange yourself. It is also faster: source and subtitle searches fill in as the answers arrive, the start is lighter, and the menu's pages come back at once.

## App

### Live TV

- **One place for live TV.** Favorite TV is now Live TV. At its top, a scope dropdown (Favorites, All channels, Channels with catch-up) and a Channels / EPG switch.
- **Only the list changes.** In the EPG view the channel list turns into the guide's grid; the header, the folders and the live picture stay, nothing reloads. The switch shows where there are channels for the grid: in an open folder.
- **The guide lives here.** The separate EPG menu item is gone; the remote's EPG button opens Live TV's EPG view in the current scope.
- **Catch-up channels as a list.** "Channels with catch-up" lists the provider's channels that have an archive, played live like the others.
- **Back on TV.** From a channel, Back goes up to the folders, then to the view switch, then to the menu. In the grid, the time row is the top.
- **On the phone too.** The same scope and view switch at the top of Live TV, by touch.

### Provider groups

- **Several providers as one.** Put providers in a group and activate it: Live TV, Movies, Series and catch-up show every member's folders in one list, each marked with its provider. A folder always opens with its own provider.
- **Across the group.** Channel search, number jump, Continue watching and Discover's "available" badge cover every member.
- **Shared favourites.** Favorite TV shows every member's folders in one list, in the group's own order; arranging it leaves the providers' own orders as they are.

### Favorite movies and series

- **Per provider, beside Favorite TV.** Every provider has its own Favorite movies and Favorite series. A provider folder added there is a live link: new titles show up by themselves, with the same counts and "new" marks.
- **Your own folders.** A film's long press offers your favourite folders, where single titles can be collected; a new folder can be made there too.
- **One switch.** "All movies | Favorite movies" in the folder list's header, remembered per kind. Continue watching leads both views.
- **Long press on a folder** adds it to the favourites or takes it out.

### Hiding folders and channels

- **Long press to hide.** On TV, a folder's or a live channel's long press offers to add it to the favourites or to hide it. Hidden items count nowhere, and nothing is deleted: the web interface restores them.

### Provider refresh

- **An hour of its own.** Every provider can refresh at its own hour, or not at all.
- **Choose the parts.** Live channels, movies, series and the EPG can be refreshed or skipped one by one; a skipped part stays as it is.
- **Expiry warning** per provider.

### TV menu

- **Your items, your order.** Choose which items the side menu shows and in what order, in Settings next to the Library's blocks or in the web interface. By default: Library, Live TV, Movies, Series, Favorite VOD, Discover, Live Sport, History.
- **Movies and Series.** They open the Library's catalogue at once and show how many new titles arrived; on the favourites view, only the favourites' new titles.
- **Live Sport.** A new place, coming soon.
- **Everything fits.** Smaller icons at rest and full size on focus; the version number moved under Settings.
- **Phone.** Movies and Series in the bottom bar too, and a tighter narrow side bar in landscape.

### Faster

- **Sources as they arrive.** The addon source list fills in as each addon answers instead of waiting for the slowest one, and up to eight addons are asked at once. An addon still searching shows "…".
- **Subtitle search.** Subtitle addons are asked at once instead of one by one, and every source's results show as they come.
- **A lighter start.** Favourites from another device or a backup that cannot be linked here yet are no longer retried at every start, which removes a long background sync job.
- **Instant returns.** Going back from Favorite VOD, Live Sport or Settings is immediate.
- **Favorite VOD.** The first opening shows placeholders until the order is ready, never an empty or half list.

### Addons

- **Titles without an IMDb ID** are searched by their TMDB ID at the addons that accept it.
- **Add a release by torrent ID.** When nothing is found, a release can be added by its tracker torrent ID at an addon that offers this; a season pack lists its episodes.
- **File size** in the ranked list and in the media info, so releases can be compared before you play or download.

### Fire TV

- **Updates with less space.** The update downloads straight into the system installer as a single copy, after a space check, and a failed attempt leaves nothing behind.

### Fixes

- Discover opened from the menu starts on its first card, also with an addon source, without the Library flashing up first; the same for Favorite VOD.
- History opened from a page's menu or the remote goes into its list.
- Movies and Series opened from the menu show their catalogue on the first try.
- The AI subtitles have an even background without the banded shadow.
- Poster cards have the same size in Favorite VOD, My media and RSS as in the VOD grid.
- The VOD folder header no longer has a "← Groups" chip; Back does the same.

## Web interface

- **Provider groups** in their own submenu after Providers: create, edit, activate.
- **IPTV movie and series favourites:** the Channels page adds VOD folders as live links, and the Favorites page has their own tab.
- **Hide and restore channels** on the Channels page, one by one or in bulk; a hidden row is greyed.
- **Side menu:** its items and their order.
- **Providers:** refresh hour, parts and expiry warning per provider; the VOD customisation moved next to the VOD lists under Channels.
- **Backup** includes provider groups, provider marks and hidden items (they can be left out); restoring adds them without removing anything.

## 2.3.3 (3046)

This release rebuilds the provider VOD grid in the Favorites style, with poster cards that show release, added and episode dates, the Discover filters and rating sorts, and a title index that makes repeat sorting fast. After every list refresh it shows what is new, down to the folder.

## App

### VOD poster grid

- **Favorites-style cards.** Provider movies and series now use the Favorites poster grid with its S/M/L size; the poster stays the provider's. Under the title, a film shows its release date and, where the provider gives it, the day it was added; a series shows its newest aired episode and the newest one available at the provider ("Available: S2E5").
- **The date of the details page.** A card identifies its title by the provider's own TMDB id, as the details page does, so the date on the card is the date on the details page.
- **Chip header.** The category list has a compact chip header (count, Country, Lists, Search); inside a folder: Year, Order, Search and the Discover filters.

### Order and filters

- **One row per criterion.** The order menu lists Original, Title, Date, Added, Date digital, Popularity, TMDB rating and IMDb rating once each; picking the active one again reverses it, as on Favorites and Discover.
- **Discover filters.** Time window, genre, minimum IMDb score, original language and "not watched", the same chips as on Discover.
- **The Date order follows the cards.** Titles are ordered by the day shown on their card.
- **Original by default, or one order for every folder.** Every device switches once to the provider's own order as the default; "For every folder" at the bottom of the order menu makes the chosen order the default of all folders. Settings and the web interface name the orders as the chip does ("Title ↑" instead of "ABC").
- **Repeat sorting is fast.** A title index keeps what was resolved for each title. The first sort of a folder still asks the provider and TMDB; every later order or filter on it is near instant, also after a restart.
- **Starts at the top.** A new order, filter, year or search starts the grid at the top of the new list, and the filters reset when you open another folder.

### New titles

- **What came with the refresh.** After a list refresh the Library tiles show how many new films and series arrived, and the folder cards their share ("757 movies · 12 new"). A filled "N new" chip at the end of the top row shows only the folders that hold something new, and inside a folder only its new titles. A series counts as new when the provider adds an episode.
- **Got it.** "Got it" acknowledges what is there now: in the folder list for all folders, inside a folder for that folder only. Films and series are acknowledged separately, per profile.
- **Straight to them.** When something is new, opening Movies or Series and entering a folder start on the "N new" chip, and a folder opened from the filtered list shows its new titles at once. With nothing new, the focus goes where it always did.
- **One-time database update.** The first start after updating optimizes the channel database once; on very large lists this takes a few tens of seconds.

### Navigation on TV

- **Back on the menu always exits.** On the side menu, Back always offers to exit; inside a page it first steps to the page's header or switch, then to the menu.
- **Back in the VOD grid goes to the header first**, as on Favorites and Discover.
- **The focus stays put.** After switching provider it stays on the provider item of the menu, and opening History no longer throws it onto Library.

### Details page

- **Compact media info.** The media info is a small chip ("4K DV") that leaves room for the date and length; frame rate and tracks open on press.

### Fixes

- Titles named like "EN -4K EN -4K Title 4K (2022)" are found on TMDB again.
- An empty answer from the provider is no longer kept for long, so the details page fills in on the next look.

## Web interface

- **Default title order:** every order the app offers, named as in the app.

## 2.3.2 (3026)

This release makes the web interface opened inside the app on a TV roomier, with a side menu that scrolls and a Back button that closes it.

## Web interface

### On a TV, inside the app

- **Roomier layout.** The web interface opened from the app on a TV is laid out wider, like on a laptop, and scaled to the screen, so tables and forms fit instead of breaking their headings letter by letter. Phones and browsers are unchanged.
- **Side menu scrolls.** Pushing the pointer down at the bottom of the side menu now scrolls it, so the lower menu items can be reached.
- **Back closes it.** The Back button leaves the web interface at once instead of stepping back through every page you opened. On a phone Back still goes to the previous page, and the close button leaves.

### Progress

- Cloud sync, addon import and export, and creating a backup now show their progress.

## 2.3.1 (3019)

This release turns the player's Stream Info into a full diagnostics panel with health dots, lets MKV films and episodes from addons and providers play at their own refresh rate, adds an optional 50 Hz mode for TV broadcasts, and switches every device to the compact lists, FIX navigation and the narrow menu.

## App

### Stream Info

- **Everything in one panel.** The Stream Info chip in the player's top bar opens five sections: Source, Video, Audio, Network and System. A row shows only where the source has a value: a live channel has no file name or size, and with the MPV player there are no dropped frames or underruns.
- **Source:** the addon's name, the server's host name only (never an account or password), the file name, its size and the average bitrate.
- **Video:** resolution, frame rate, the TV's current mode with its refresh rate, codec and bit depth, the HDR type with the Dolby Vision profile and its base layer, HDR metadata (mastering, MaxCLL, MaxFALL), bitrate, decoder and dropped frames.
- **Audio:** the track, the output (passthrough or decoded PCM), the output device (HDMI, ARC/eARC, Bluetooth, USB, speaker) and underruns.
- **Network and System:** download speed, buffer ahead, live delay and playback path; the app's share of the CPU, memory, chip temperature and CPU clock. The system values are measured only while the panel is open.
- **Health dots.** Measured values carry a green, yellow or red dot: dropped frames, underruns, download speed, CPU, memory and temperature. The display row turns yellow when its refresh rate does not divide into the video's frame rate, which makes pans judder.

### Refresh rate

- **MKV from addons and providers.** MKV films and episodes from addons (TorBox, Real-Debrid and others), Xtream series and M3U or Stalker VOD now switch the TV to their own refresh rate (24, 23.976, 25 or 50 Hz), as files from network shares already did. The frame rate is read from the bytes the player downloads anyway, without an extra request, so single-connection providers are not affected. Stream Info shows the exact value, 23.976 instead of 24.
- **TV broadcasts at 50 Hz.** A new option under Settings → Playback & interface → Playback UI → Resolution and refresh rate: live TV and catch-up switch the TV to 50 Hz once, when playback starts, and stay there while you change channels. Broadcasts in Europe run at 25 or 50 frames per second, so motion is smooth instead of juddering at 60 Hz. The switch blanks the screen for 1–2 seconds once. Off by default.

### Layout

- **Compact, FIX and narrow on every device.** Updating switches every device once to Compact spacing, the narrow icon menu and FIX navigation in the channel lists, also where an earlier version had stored the old look (changing the palette alone used to store it), and in your saved appearances. A choice you make afterwards is kept.
- **The same Discover header for every catalog.** An addon with a single catalog now gets the shared filter bar at the top with the list's title under it, like addons with several catalogs. Its buttons used to sit next to the title, on the same line.

## Web interface

- **Picture:** TV broadcasts at 50 Hz, with its explanation behind the "?".

## 2.3.0 (3014)

This release brings fully customisable colours with your own palettes, a rebuilt TV guide with a live picture, folders and three channel lists, a one-row TV Discover with service logos, programme info that follows the focus in Favorite TV and Live TV, Discover in the side menu, and a much lighter background load on TV boxes.

## App

### Colours

- **Change every colour.** Settings → Playback & interface → Appearance → Own colours starts from the colour scheme you use and lets you change any of its 88 colours: backgrounds, cards, accents, text, the folder and group tiles. The app shows the result as you go, and Cancel restores what you had. Remote-friendly colour grid on TV.
- **A whole theme from five colours.** Pick a background, card, accent, AI and text colour, and the other shades are mixed from them.
- **Your own palettes.** Save your colours under a name: they appear in the colour scheme list next to the built-in ones, and can be exported, copied and imported.
- Brand colours (IMDb and TMDB badges), subtitle colours and the shades over videos stay as they are.

### TV guide

- **Live picture in the corner.** The top bar is half as tall, without ‹ Now ›, and the live picture sits in the top-right corner. By default the first OK on a channel's name shows it in the small picture and the second opens it full screen with the same player, without restarting it; until then our video logo plays there. A new setting (Settings → Playback & interface → TV browsing → TV guide live picture) starts it as soon as a row has the focus. The channel playing is marked in the grid.
- **Stays as it was.** Back from full screen, the guide is where you left it instead of loading again, and when you change channel in full screen, the guide and the small picture follow.
- **Folders as in Favorite TV.** The folders open in the programme panel's place: the guide opens on them, Back on the channel names brings them back, and OK loads a folder with the focus on its first channel. Back on the folders goes to the list switch, and Back there to the menu.
- **Three lists.** A small drop-down switches between Favorites, All channels (every Live TV group of the provider, hidden groups left out) and Channels with catch-up. The guide remembers the list and the open folder for each provider.
- **Time span on the time row.** Step up from the first channel onto the time row and change the span shown with Left/Right, from 1 to 6 hours. A long OK on a channel's name brings the guide back to now.
- **Easier to read.** A wider channel column where long names take a second line, a taller programme panel whose description fills it, and twice as many rows with Compact spacing, on phones too.
- **Faster start.** On a cold start, rows the stored guide covers show their programmes at once instead of waiting for the whole guide to be prepared, and "Loading EPG" shows only while a full guide downloads.

### Favorite TV and Live TV

- **Programme info on focus.** The panel beside the live picture shows the focused channel's programme at once, even when the picture starts only on OK, as in the guide. Settings → Playback & interface → TV browsing → Programme info beside the picture brings back the old behaviour, where the panel follows the picture. The description now fills the panel instead of stopping after two lines.
- **Programme (EPG) in the channel menu.** A long OK on a Favorite TV channel opens the player's EPG screen for it: every programme with its full text, catch-up for past programmes and DVR recording for coming ones.
- **Guide progress on every row** in Compact lists, not only on the focused one.
- The "add channels" welcome screen no longer flashes up when Favorite TV opens.

### Discover

- **One row at a time on TV.** Discover shows a single row, with its title and picture above it and the names of the following rows below, with an arrow; the rows you passed follow the title. The filter bar keeps the row you were on.
- **Service logos.** Rows named after a streaming service show its logo, matched against TMDB's list of about 900 services, with the service's App Store icon where there is one. The logos are stored once on the device.
- **Minimum IMDb rating** drop-down after Genre (any, 5+ to 9+). It uses the IMDb score, and the TMDB score where IMDb has none.
- **Watched filter:** off it reads All (open eye), on Unwatched (closed eye), in Favorites and My media too.

### Side menu

- **Discover in the menu,** and a new order: Library, Favorite TV, EPG, Favorite VOD, Discover, History. Opened from the menu, Back steps onto its menu item and the page stays, as with Favorite VOD; opened from the Library's tile, Back returns to the Library.

### Addons

- **Version and updates.** The addon list shows each addon's version, when it was last updated, and New version when the addon's server offers a newer one. The app checks once a day; Update applies it.

### Performance

- **Much lighter cloud sync.** A sync round no longer builds its whole package twice when nothing has changed. On TV boxes each build took up to a minute and a half of a full processor core, every few minutes, and made everything sluggish. Data with no change since the last round is checked again every 30 minutes; a sync started by hand still compares everything.
- **No repeated name matching.** A channel whose name matches no guide entry is no longer searched for again on every request, which kept the processor busy with large guides.

## Web interface

- **Appearance and Colors** under System → Interface: set the colours by clicking on a picture of the app, save named palettes, export and import them.
- **TV browsing:** TV guide live picture (on focus or on OK) and Programme info beside the picture.
- **EPG settings:** the TV guide's time span.
- **Integrations → TMDB:** the stored service logos can be cleared.
- **Addons:** version, update date and the New version alert.

## 2.2.2 (2973)

This release brings a live timeshift you can rewind for hours and keep as a recording, a compact TV layout with twice as many rows on screen, a slimmer icon menu that can stay beside every page, the compact layout and the TV's quick channel list on phones, a single History timeline, and a simpler Discover filter.

## App

### Live timeshift

- **Rewind live TV.** Start timeshift, a new button in the player on live channels and a programmable remote action, records the channel into your recordings location (internal storage, USB drive or network share) and switches the player to that recording. From then on you can pause, rewind and fast-forward back to the moment you started it, however long ago. Live jumps to the newest part, about 10–20 seconds behind the broadcast.
- **Keep it if you want.** DVR → Save current timeshift turns it into an ordinary recording, from its start until you stop it. An unsaved timeshift is deleted when you change channel, stop it or leave the player, and it never shows among your recordings.
- It replaces the earlier timeshift chip, which kept only about five minutes. Timeshift needs the Media3 player and does not run alongside AI subtitles.

### Compact layout

- **Twice as many rows.** Settings → Playback & interface → Appearance → TV spacing has a new choice, Compact. Live TV and Favorite TV then use one-line rows of equal height: as many whole rows as fit (about twelve), eight under the live preview, and 2×5 folders with their names in the small folder list. The focused row opens up as a larger card over its neighbours (a channel with a bigger logo and two lines of guide, a group or folder with its channel count and buttons), while its place on the grid stays, so whole-row stepping works as before. The header of the preview browser is half as tall, and its info box takes a single line.
- **What is playing stays marked.** The channel you are watching and the open folder keep a light highlight, also when the focus is elsewhere.
- **Compact everywhere.** With Compact spacing the player's quick list, the recently watched channels panel, History and the file browser get compact rows as well, and the list shown while channels load has the compact size, so nothing jumps when they arrive. The compact folder grid steps whole rows like the channel lists and never shows a cut-off row.
- **The new default.** Compact spacing and the narrow icon menu are the starting point on new installs, on devices where these settings were never changed, and after resetting the appearance. A choice you made earlier is kept.
- Live TV: starting the preview no longer makes the channel list jump.
- Stepping through a channel list no longer flashes a placeholder "Live" on the focused row before its programme appears.

### Side menu

- **Slimmer icon menu.** The icon-only menu (Settings → Playback & interface → Appearance → Left menu → Icons only — narrow) is about as wide as a channel row, with the version at the top and the clock and date in the middle. The focused item shows its name under the icon, a little wider than the menu. The menu stands slightly away from the screen edge, so the focus frame stays fully on screen.
- **Stays beside every page.** Auto-hide the side menu on TV (Settings → Playback & interface → TV browsing) now applies everywhere. When it is off, the menu stays next to Favorite VOD, Discover, My media, RSS releases, the TV archive, the TV guide, TMDB pages, Settings and the other full-screen pages, and each page fits whole cards into the remaining width. When it is on, these pages fill the screen as before.
- **A working menu on Favorite VOD and Settings.** Back moves from the page to the menu; Right or OK takes you back to where you were, OK on another item opens it, and Back on the menu asks whether to exit.
- **Instant hiding.** The auto-hiding menu now disappears and returns in one step instead of a stuttering slide.

### Remote control

- **Favorite VOD shortcut.** A new action opens Favorite VOD; the action that opens your TV favorites is now called Favorite TV.
- **Discover opens Discover.** The Discover action used to open the release notes; now it opens Discover.
- **Start timeshift** is a new action for Live TV buttons. The rewind and forward actions can now be put on Live TV buttons as well, where they seek in a running timeshift.

### Phone

- **Menu on every page.** The side menu in landscape and the bottom bar in portrait stay beside Favorite VOD, Discover, My media, Settings and the other pages too, with the page's own item selected. In portrait the bottom bar always shows the names; the icon-only style is for the side menu in landscape.
- **Compact mode.** Settings → Playback & interface → Appearance → List spacing → Compact (the default): channel, group and folder rows are about two-thirds as tall and still easy to tap. In Favorite TV's folders, Select and Sort move into a channel's long-press menu, and their bar shows only while you select or reorder.
- **Small-screen view in landscape.** With Small-screen mode in landscape (live preview) switched on (Settings → Playback & interface → Browsing), Live TV and Favorite TV open straight in the last folder when the phone is in landscape: the live preview and the folders on top, the channels below, as on TV. Back goes to the full list.
- **The TV's quick channel list.** The player's quick list of channels and episodes is now the TV's side panel: on the left in landscape, with the picture beside it, and full screen in portrait with a close button. The panel has a stronger background, the current channel is cyan, large system fonts no longer cut off a row's second line, and the player controls step aside while it is open.

### History

- **One timeline.** Films, episodes and channels are in a single list by the time you opened or watched them, latest first, so the top is always what you did last. Under All, a small TV or VOD mark tells them apart; catch-up programmes count as TV.
- **A live channel opens in its own list.** Started from History, a channel opens in its favorites folder, with the folder's name and numbering, or else in its own group, so the quick list shows that list with its guide.

### Player

- **Steady recently watched panel.** Moving through the recently watched channels no longer makes the selected row jump to the edge and back, and the panel lists the last 20 channels instead of 10.

### Favorite VOD, Discover and files

- **Watched / Unwatched with an eye.** The watched filter in Discover, Favorites and My media switches between Watched (open eye: watched titles are shown too) and Unwatched (closed eye: only titles you have not seen). The watched toggle on a film's TMDB page uses the same eyes.
- **Favorite VOD:** the header reads Filter, Date, Any time, Genre, and Watched / Unwatched at the end. The provider line under the cards is gone, so the cards are shorter; availability is shown on the TMDB page.
- **Simpler Discover filter.** Title age, minimum rating, minimum votes and decade are gone, and values saved earlier no longer hide anything unseen. Original language has its own drop-down after Genre, and Any time offers Last 12 months. The Filter button stays only on rows where it still has something to set (date, region, release type, provider, runtime). Series work the same way.
- **Files:** whole-row stepping as in the channel lists, thinner rows with Compact spacing, and My media and Pin to home as buttons next to the sort instead of two rows at the top of the list.

### TMDB pages

- **Smoother opening on TV.** The blurred backdrop is made once, in software, so opening and scrolling no longer stutter on bigger TVs, and devices without GPU blur show it blurred too.
- **Readable title bar.** The title bar sits on a slight shade, and on TV the scrolled list fades out softly under it instead of being cut off.

## Web interface

- **Interface mode** (TV or touch) moved from the Remote control page to System → Interface → Interface mode. It stays reachable from a browser, since the wrong mode can lock you out of the TV's own settings.
- **TV spacing** offers the new Compact choice under System → Interface → TV browsing.

## 2.2.1 (2938)

This release brings a jump-back button and a recently watched channels panel for the remote, fixed whole-row navigation for channel lists, the TV guide and cards (now the default), a cleaner TV look with a frame only on the focused item, and TMDB pages that open with the title's poster.

## App

### Remote control

- **Jump to the last watched channel.** A new action, "Last watched channel (back and forth)", switches between your last two live channels. Put it on any programmable button; the remote's Last/Recall button does it by default. You land in the list you came from, so Up/Down continues there.
- **Recently watched channels panel.** Another programmable action opens your recently watched channels in a side panel on the right. It is built from History, and a live channel only counts after 3 seconds of watching, so channels you just zapped through stay out. A channel picked there opens in its favorites folder, or else in its own group.
- **Separate button layouts for Live TV, Movies & series, and Elsewhere.** A button can do one thing while you watch live TV, another while you watch a movie or an episode, and keep its own function on every other screen. New for movies and series: seek ±10 seconds or ±1 minute, previous and next episode. Where an action does not apply, the button simply does its usual job, without a message. Arrows, OK and Back always work in open player menus and lists, and no mapping applies while you type in a text field. Your existing layout moved to Live TV; its parts that also make sense for movies were copied there once.

### Channel lists and TV guide

- **Fixed navigation, now the default.** Settings → Playback & interface → TV browsing → Channel navigation: Fixed or Scroll. In Fixed mode the list does not glide; the focus moves, and the list steps a whole row when the focus reaches the second-to-last row going down or the second row going up. Rows sit on a fixed grid sized so that whole rows fill the list, with no cut-off row. Scroll mode uses the same grid and glides instead. It applies to channel, group and folder lists (list and grid view), History, the TV guide, the quick channel list and the recently watched panel.
- **The focus keeps up.** Holding Up or Down no longer lets the focus run off the list, and in Scroll mode the 5-row jump with Left/Right glides in one go.
- **Quick channel list in a side panel.** On TV the quick list opens as a full-height panel on the left, right on the current channel, without first showing the top of the list. The focused row is cyan, ▶ marks the channel you are watching, and logos are 16:9. The folder bar and the season and episode lists use the same style, and the player controls step aside while the panel is open. Phones keep the old layout.
- **The focused row stands out more.** Its highlight reaches into the gaps above and below, so the row looks bigger instead of squeezed.
- **TV guide:** Left/Right no longer gets stuck on overlapping programmes, and Up/Down no longer stops at a channel that has no guide data or is still loading.
- Favorite TV: the active folder in the top bar is filled cyan instead of having a thin outline.

### Cards

- **Fixed instead of Fade.** Card navigation's Fade mode is now Fixed: the row changes at once, without the fade effect and the work behind it. After the update both card and channel navigation start in Fixed mode; a choice you make afterwards is kept.
- **Left/Right stays in the row.** At the end of a row in My media and RSS releases, the focus no longer jumps to another row or to the header, in both modes, as in Favorites.
- **Focused cards** show a brighter fill and the zoom, without a frame.
- Discover: a card alone in its row is no longer cut off at the sides when focused, and paging down quickly no longer crashes.

### TV look

- **A frame only on the focused item.** On TV the faint outlines around cards, rows, boxes, drop-down menus and the TMDB header are gone; a frame now marks the focus and nothing else. Phones keep their outlines.
- **Switched-on chips are cyan**, with a very faint, darker frame that differs from the focus frame; switched-off chips are white. This also fixes the Discover header, where some chips looked switched on when they were not.
- **Player chips:** the subtitle and audio chips are the same height as the others (on phones too), the focus frame of the bottom chips stays steady, the top chips have a frame only when focused, and the zap info cards show just their dark background.

### TMDB pages

- **Open with the title's poster.** On TV the card's poster appears at once, large, while the page builds up behind it; then it softens into the page's background and moves with the page as you scroll. The page no longer draws itself block by block. When the page is opened from a place that does not know the poster (RSS, History, Stremio cards), the palette's colours cover it instead.
- The Stream sources button has a subtle dark background, so it stays readable over the picture.

### Addons and IMDb

- **Addon sources follow the channel navigation** setting (Fixed or Scroll), with the same zoomed focus as the channel lists.
- **More shows in addons.** When TMDB has no IMDb ID for a series, the app looks it up on TVmaze by title and accepts only an unambiguous match, so addon sources can be searched for those shows too.
- **An IMDb score for every title, right away.** The app keeps a local index of the full daily IMDb dataset (about 1.7 million titles), so cards show their IMDb score at once, and Discover prepares the scores of every row ahead. Building the index takes about half a minute in the background, once a day.

## Web interface

- **TV browsing** settings under System → Interface: card navigation, channel navigation, live preview, folder list size and side menu. A change applies on the TV at once.
- **Remote control:** Live TV, Movies & series and Elsewhere have their own button layouts, with the new actions.

## 2.2.0 (2900)

This release brings faster, steadier TV navigation with a choice of fade or scroll between card rows, your own 1–10 ratings synced with Simkl and rateable on IMDb by QR code, and a Library you can trim and reorder. It also contains 2.1.19, which was not released on its own.

## App

### TV navigation

- **Fade or scroll between card rows.** On TV, moving to another row of cards now fades over to it by default instead of scrolling the list. Settings → Playback & interface → TV browsing → Card navigation switches between Fade and Scroll. It applies to Discover, Favorites, RSS releases and My media, and to the cast and recommendation rows of a detail page.
- **Instant response to the remote.** Every key press is answered at once; a transition or a loading card never holds up the next step.
- **The column stays.** Moving up or down keeps the focus in the same column on screen, also into a shorter last row and into the horizontal rows of a detail page.
- **Thinner focus border** throughout the app. A focused card is enlarged from the very first frame and keeps its size during the transition. Cast cards are all the same height, and stepping sideways on a detail page no longer shifts the page.
- **Changed filters stand out.** A filter or sort at its default value looks neutral; a changed one keeps a muted outline that differs from the focus.
- **Faster cards.** A card on screen and the same card being prepared ahead share one download, and a missing score is fetched without waiting.
- Settings: focused items no longer zoom and are no longer cut off at the edges.
- Cast cards: a long role can use the free line under a short name, without changing the row height.

### Phones

- **Cards as fast as on TV.** Scrolling prepares the rows below, swiping a row prepares the next cards, and a card appears as soon as its poster is loaded.
- **The same cast cards and chips as on TV.** Cast cards are all the same height, with the name and role sharing their lines; an active chip is outlined instead of filled.

### Ratings

- **Your own ratings.** Rate movies, series and single episodes from 1 to 10: Rate on the detail page, and in an episode's info window. Ratings are kept per profile.
- **Rate on IMDb.** On TV a QR code opens the title in the IMDb app on your phone, where you rate it with your own IMDb account; OK on the code shows it full screen. On a phone, a button opens the IMDb app (or the browser).
- **Rate button in the player** for movies and episodes with TMDB data, never for live TV or other videos. Switch it on under Quick settings → Controls shown on picture; it sits at the right end of the seek bar, with the IMDb QR code too.
- **Simkl sync.** Movie and series ratings sync both ways with Simkl; episode ratings stay in the app.
- **Ratings in backup and cloud sync**, as a separate item per profile.

### Discover, Favorites and Library

- **Choose and order the Library blocks.** Settings → Playback & interface → Interface → Library blocks: switch blocks off, move them with the arrows, or return to the default order. Blocks the profile cannot use can be hidden too.
- **Series by date: latest episode first.** For series, Date sorts by the last aired episode, and "Date digital" is gone from their sort menu.
- **Favorites: the header stays** while the list scrolls, and the focused row moves to the top, as in Discover, My media and RSS releases.
- **Back goes to the Movies/Series switch first** in Favorites, My media and RSS releases, as in Discover; a second Back leaves.
- **Fresher IMDb scores.** The app looks for the new daily IMDb data every hour and uses it at once; when MDBList has a more up-to-date score (more votes), that one is shown.
- Favorites: the "Check availability" button and its background scan are gone.

### Trailers

- **Favorite button** in the trailer reel: ★ shows whether the title is a favorite and adds or removes it at once.
- **Trailers on phones:** the buttons fit in portrait, a seek bar lets you drag through the trailer, and Back closes it instead of leaving a white screen, also after a visit to the title's details.

## Web interface

- **Ratings** in Title Finder: your rating of a title and of each episode, and a link to rate it on IMDb.
- **Interface page** (System → Interface): choose and order the Library blocks.
- Backup and cloud sync list "My ratings (titles and episodes)" as their own item.

## 2.1.19 (2893)

Not released on its own: its changes are part of 2.2.0.

## 2.1.18 (2871)

This release brings Simkl sync, trailers for every addon catalog, free channel numbering in Favorites and hideable channel groups.

## App

### IPTV

- **Set a channel's number directly.** Long-press OK on a channel in a Favorite TV folder and choose "Channel number". With continuous numbering, a number that belongs to another folder moves the channel into that folder, exactly to that number. Another provider's folder only accepts it if it is an MPF folder.
- **Move up / Move down works in A–Z order too.** The first manual move switches the channel order to Custom, starting from the order you see.
- **Hidden groups stay hidden.** Groups hidden on the web interface are left out of the channel browser, of search results across groups and of the catch-up groups in the TV guide. Nothing is deleted, and channels already in your favorites stay there.
- The channel numbering mode (per folder, continuous or off) follows a change made on the web interface immediately.

### Addons

- **Sources: one row per release.** When an addon lists the same release in several resolutions, they share one row with a button for each (for example 1080p · 2.10 GiB, 720p · 1.38 GiB); ◀ ▶ switches between them.
- **Trailers for addon catalogs.** Every addon catalog in Discover gets a Trailers menu. It plays the trailers of the list's titles in the order shown and follows the filter, order, time and genre settings.

### Discover and trailers

- **Not seen switch.** Hides watched movies, and ended or canceled series you have watched. Continuing series stay, because a new season is coming. The trailer reel skips them too.
- **Endless trailer reel.** When a list ends, the next list starts; after the last one, the first one again.
- **Order by digital release date** in Discover and in the movie and series favorites.
- **Longer time filters:** last 60, 90 and 120 days. The trailers' "Now in cinemas" and "New on digital" lists follow the time filter; without one, "Now in cinemas" covers the last 120 days instead of 60.
- **Cinema rows without foreign re-releases.** An old film re-released somewhere else (say, in Argentina) no longer shows up under "Now playing in cinemas" or "Coming soon".
- **Choose the trailer regions.** The trailer lists (cinemas, digital releases, series) are collected from the countries you pick on the web interface, as many as you like; by default they follow the TMDB language (English → United States). A checkbox lets Discover's cinema rows use the same countries, so a row and its trailers match.
- **Rows glide.** Moving between Discover rows scrolls at a steady, even pace instead of snapping. The rows ahead and behind are prepared in advance, and background loading (posters, scores, paging) pauses while the list moves, so the motion stays smooth.
- TMDB trailer lists follow the Discover order, time and genre settings instead of a random order.
- The Trailers menu moved to the end of the second row: Filter – Order – Time – Genre – Trailers.
- TMDB lists are always available; the separate checkbox is gone.
- The trailers' subtitle button shows whether subtitles exist and whether they are on.

### Other

- **Loading instead of jumping lists.** While a list's final order is being assembled (digital-date or IMDb sorting, the Not seen filter, a catalog's first page), placeholder cards of the exact final size stand in; you can already move across them, and the focus lands on the matching real card. The placeholders wave gently in the app's colors, and a card appears only once its poster and dates are final; the score badge fades in instead of popping up.
- **Simkl sync.** Watched movies and episodes (with the real watch time) and favorites sync both ways with Simkl, for TMDB titles. Connect under Integrations on the web interface.
- The seek bar shows the remaining time, with a minus sign, under the elapsed time.
- Dates follow the format of the selected language.
- The Discord community is linked under Support.

## Web interface

### IPTV

- **Favorites:** a channel numbering selector and an "Add folder" field at the top of the list.
- **Channel numbers can be typed in every order** (A–Z switches to Custom on the first change) and beyond the current page. With continuous numbering, a number of another folder moves the channel into that folder.
- **A ★ before each channel name** shows which folders contain the channel, and copies or moves it into other folders — MPF folders included, so one list can collect channels from several providers.
- **Hide channel groups.** Hide or Show per group, or for the selected groups. Hidden groups are greyed out and can be restored. The group list can show the original order or the visible groups first, and "Select on this page" picks the visible, the hidden or all groups.
- Groups have an "Open" button, like favorite folders, instead of the small Browse link.

### Other

- System → Trailers has two tabs: Subtitles, and Regions with a searchable country list.
- System → Picture is split into tabs: Resolution and refresh rate, Decoding.
- A Simkl page under Integrations: connect, sync now and disconnect.
- A Community section with the Discord link in Help.

## 2.1.17 (2838)

This release fixes large Xtream series catalogs and makes trailers stop with a clear message when YouTube blocks playback.

## Fixed

- **Large Xtream series catalogs now import.** With providers listing tens of thousands of series, a TV box could import zero series while channels and movies were fine: the series list was loaded in one piece and ran out of memory. It now loads row by row, like the movie list.
- If the series list still fails to load, the import summary says so instead of silently showing zero series.

## Changed

- **Trailers stop when YouTube blocks them.** When YouTube asks your network to "confirm you're not a bot", the trailer reel no longer skips through the whole list. After three failed trailers in a row it stops and shows YouTube's message. ▲ tries the next trailer; Back closes the reel.

## 2.1.16 (2836)

- Trailer interface improved

## 2.1.15 (2827)

The headline for this release: a trailer channel in Discover — pick a list and its trailers play back to back, the next one already loading.

## New Feature

- **Trailers ▾ in Discover.** Movies: Coming soon to cinemas, Now in cinemas, Coming soon to digital, New on digital, Digital in the last year. Series: New series coming soon, New seasons coming soon, Most popular series, Ended in the last year. Trailers play one after another; the next one preloads while the current one plays.
- **Title page from the reel.** Pause and press ▼ to open the title's page (add it to favourites, check sources); press Back and the reel continues where it stopped.

## Added

- Reel caption: IMDb score, cinema and digital release dates for movies, last and next episode with air date for series.
- Web interface: System → Trailers, with the trailer subtitles switch.

## Changed

- Lists follow the film data language's region: cinema dates of that country, digital releases of that country (topped up from the US when few), series from the networks and streamers available there. Lists start shuffled and keep growing in the background.
- Trailer language: the preferred audio language first, then the film data language, then English — in the reel and on the title page. Trailer subtitles follow the preferred subtitle languages.
- Reel controls: ▲ next, ▼ subtitles on/off.
- Discover top row: Movies/Series, Trailers, source, size, refresh, search; the source button shows only its name.
- The first trailer starts faster.

## Fixed

- A slow-loading first trailer was skipped.
- A trailer addon's video that cannot be embedded no longer drops the title; the TMDB trailer plays instead.
- Switching a trailer addon off no longer keeps its old videos.

## 2.1.14 (2785)

The headline for this release: addons now follow the profile — each profile sees only its own addons, and switching one off no longer touches the other profiles.

## New Feature

- **Addon on/off per profile.** Disable in one profile keeps the addon running in every other profile; Enable brings it back for that profile only. Works in the app's addon manager and in the web interface.

## Changed

- Addon lists (the app's addon manager under Add, and the web interface) show only the addons allowed for the current profile. A profile without addon management sees no Remove/Disable buttons and no Browse, New addon or Import tabs.
- Seek bar: the seek offset (for example +2:42) sits under the time in smaller digits, and the bar no longer shifts when seeking starts.
- Web interface: Radio stations moved from Addons to Providers, and the tab only appears when a radio addon is installed and allowed for the profile.

## 2.1.13 (2778)

The headline for this release: play any channel in VLC — or another player on your computer or phone — straight from the web interface.

## New Feature

- **Web interface: external player.** Every channel and favourite row has two new buttons next to ▶ (play in app):
  - **VLC direct** hands the provider's stream link to the player on your computer or phone.
  - **VLC proxy** streams through the box instead: provider credentials stay on the device, and HLS streams are relayed as well.

  On a computer the button downloads a small .m3u that opens in VLC or any player that reads playlists; on a phone or tablet it opens VLC directly.

## Added

- Web interface: an icon for every main-menu item.

## Changed

- Web interface: the ▶ and VLC buttons of the channel list sit in one row at the same height.

## 2.1.12 (2773)

- Stalker: portal refusal reasons shown
- Stalker: moved and subfolder portals
- Stalker: more reliable channel loading
- AI subtitles: retired stream links renew
- WebUI: Stalker device identity kept
- WebUI: Integrations in the main menu
- Episode list: wider, with scores
- Episode details in a wider window
- Episode trailers from trailer addons too
- Addon sources in a wider window
- Unfinished playback returns to the source list

## 2.1.11 (2769)

- Hold to seek: smoothly accelerating
- Seek bar shows when it ends
- WebUI: own TMDB and OMDb keys
- Discover: one filter bar for all lists
- IMDb scores from IMDb's own data
- Addon movies: multi-connection download

## 2.1.10 (2756)

- WebUI in the app, even without Wi-Fi
- WebUI on TV: remote-driven pointer
- Actor page: bio, sortable filmography
- Addons from the VOD details page too

## 2.1.9 (2749)

- Trailer button: trailer addon videos
- WebUI: browse and install addons
- Subtitles sent with addon streams
- Recommendation addons on detail pages
- Decoding: hardware only, tunneling
- WebUI: device gauge in the sidebar
- After-credits scene info on movies
- Radio addons as a channel list
- WebUI: search and add radio stations

## 2.1.8 (2733)

- MDBList ratings on detail pages
- MDBList fills in missing IMDb scores
- Ratings as icons, also for episodes
- Poster play badge: titles in My media
- WebUI: Integrations menu for API keys

## 2.1.7 (2726)

- Addons: add via WebUI with a QR code
- Web interface completely redesigned

## 2.1.6 (2706)

- Profiles: Media tiles switchable per profile
- Profiles: allowed addons per profile
- Profiles: a new addon joins your own list
- Kids profile: closed, no addon management
- Movie and series favorites per profile
- Watched marks and resume per profile
- Cloud sync: data types per profile
- Cloud sync: addon and network-file progress
- Pairing code without a repeated sync
- Refresh: a truncated list no longer replaces the catalog
- WebUI: profile access and addon list
- WebUI: sync choices save at once

## 2.1.5 (2700)

- AI subtitles on addons: instant start
- AI subtitles: WebDAV and 5.1 audio
- AI subtitle look kept, CC-sized
- Voice-over: tighter timing, right order
- Addons first in source picker
- Presets: AI switch on top, closes on pick
- Torrent start: clear errors, more reliable
- WebUI: RSS feed parameters visible
- Subtitle font and weight, live preview
- WebUI: subtitle style with preview
- Simpler resolution and refresh setting
- WebUI: resolution and refresh rate

## 2.1.4 (2680)

- Audio, subtitles: remembered choice, two languages
- Subtitle timing, new customize panel
- Addons: manage in app, import/export
- Series: redesigned cards, up-to-date episode lists
- Playback fixes
- UI fixes

## 2.1.3 (2645)

- Gemini CC translation: fewer missed lines
- Subtitle search: source filter, file match
- Subtitle translation keeps its output
- Episode list in the player, addons too
- UI fixes
- Other minor fixes

## 2.1.2 (2623)

- HLS or TS choice per provider
- UI refinements

## 2.1.1 (2609)

- AI translation: better for Korean, Japanese, Chinese
- Gemini 3.5 Flash-Lite speech recognition works
- Presets: Gemini 3.1 Flash-Lite translation
- Existing subtitles: own translator and model

## 2.1.0 (2598)

*Stremio-compatible addon support*

- Addon sources for movies and episodes
- Discover: Addons view with catalogs
- Addon titles in Continue watching and Favorites
- Live TV: TS or HLS per channel

## 2.0.12 (2500)

- Video playback: faster start on Continue
- Favorites VOD: focus behaviour fixed
- Bug fix for Android 13 phones
- Phone: TMDB portrait view fix

## 2.0.11 (2487)

- External player: SMB and WebDAV files

## 2.0.10 (2483)

- Rename channels in favorites
- Phone: Back from the player returns where you were
- Phone: confirm before removing a favorite
- Phone: Library fits on one screen
- External player from the player menu

## 2.0.9 (2469)

*New episode alerts*

- New episode badge on release day
- RSS feed editing in WebUI
- Smoother navigation and focus on TV
- Manual TMDB match correction
- RSS and Torrent refinements
- Recordings list: choose what to show

## 2.0.8 (2447)

*Torrent and TV archive*

- Torrent: technical sheet per download (tracks, resume, play, TMDB)
- WebDAV without WebUI
- New Torrent tile: manage clients, downloads and limits directly in the app.
- Recordings and catch-up share one TV archive, with easier download folder selection.
- The web interface adds torrent management and quicker programme search and recording.
- More reliable network recordings and easier access to your own media.

## 2.0.7 (2411)

*Tidier web interface*

- Simpler menus and clearer programme guide and file browsing.
- Backups now include SMB shares and RSS feeds.
- Fresh IMDb ratings and easier recording and download folder selection.

## 2.0.6 (2389)

*Torrent clients and WebDAV*

- Manage Transmission and qBittorrent profiles from the web interface.
- Browse and play WebDAV media, with connection details included in encrypted backups.
- More reliable scheduled recordings and media scanning across multiple sources.

## 2.0.5 (2381)

*Torrent downloads and watch history*

- Start Transmission downloads from RSS and watch them while downloading.
- Completed downloads appear automatically in your media library.
- Separate TV and movie history, with easier playback resume.

## 2.0.4 (2332)

*Smoother playback and trailers*

- Match display refresh rate to the film.
- Choose trailer language, subtitles and alternate videos.
- Improved title search and film information language settings.

## 2.0.3 (2300)

*Customizable player controls*

- Choose which player buttons are visible.
- Improved live search filters and lower sync memory use.

## 2.0.2 (2290)

*Personal appearances*

- Save named appearances and choose new app-wide fonts.
- Choose your backup filename.

## 2.0.1 (2283)

*More reliable playback and imports*

- Faster SMB browsing and more stable movie playback.
- Resume downloaded and shared movies from their title page using the preferred source.
- Improved Stalker import, sign-in and catch-up.

## 2.0.0 (2265)

*A refreshed Library*

- New appearance styles, artwork and an optional icon-only sidebar.
- Reorganized Library with easier IPTV and favorites setup.
- More reliable TV navigation, recordings and live voice-over.

## 1.8.18 (2231)

*Background downloads*

- Downloads continue in the background and can resume after an interruption.
- Download speed is visible on the web interface.

## 1.8.17 (2222)

*Sync and AI improvements*

- More reliable favorites and watch-progress sync.
- Fewer incorrect AI captions and more accurate voice-over costs.
- Updated AI models and prices, with smoother playback and nightly refreshes.

## 1.8.16 (2184)

*Device pairing and sync*

- Pair devices with a code and manage cloud sync from the app.
- Changes and deletions sync more reliably with less data transfer.
- Find new favorite releases more easily; nightly guide refreshes are more reliable.

## 1.8.15 (2137)

*Simpler cloud sync*

- A setup code transfers the NAS connection to another device.
- Sync uses less data and skips unchanged content.

## 1.8.14 (2129)

*Six-screen Multiview*

- Build and save a Multiview layout directly from the player.
- Watch up to six channels, with clearer provider connection limits.

## 1.8.13 (2112)

*Faster TV browsing and cloud sync*

- Quicker channel switching and programme information throughout the channel list.
- Redesigned catch-up with favorites and easier downloads.
- Encrypted cloud sync for favorites and watch progress, plus selectable TV or touch mode.

## 1.8.12 (2075)

*Better provider compatibility*

- Direct TS playback helps providers with unreliable live stream playlists.
- Clearer provider errors and lighter programme guide traffic.

## 1.8.11 (2065)

*Provider connection improvements*

- Set a custom User-Agent and check the account's connection limit.
- More compatible M3U imports and more stable stream playback.

## 1.8.10 (2047)

*Release dates and automatic refresh*

- Episode dates follow your time zone, with easier date filtering.
- Scheduled nightly provider and guide refreshes, plus an updated TV-readable guide.

## 1.8.9 (2010)

*Trailers inside the app*

- Watch trailers without leaving the app, with remote controls and subtitles.
- More titles have trailers, with language fallback when needed.
- Optional nightly refresh keeps provider lists and the guide up to date.

## 1.8.8 (1984)

*A clearer Library*

- Reorganized Library tiles with a dedicated RSS entry and one local media section.
- Improved sorting, series grouping and remote focus.

## 1.8.7 (1930)

*Your own media library*

- Scan your movie and series folders into a library with posters and direct playback.
- Search multiple subtitle sources and download season packs.
- Set preferred audio and subtitle languages; copy, move or delete multiple files together.

## 1.8.6 (1900)

*Voice-over and resumable downloads*

- Read subtitle tracks aloud, with or without translation.
- Resume interrupted downloads and watch files while they download, including on network shares.
- A web file browser adds transfers, pinned folders and playback on TV or computer.

## 1.8.5 (1873)

*Network media and file browsing*

- Play and record directly on SMB network shares.
- Browse local and network files with copy, move, rename and delete.
- Pin folders for quick access and check available storage space.

## 1.8.4 (1846)

*Smarter title and subtitle search*

- Compare provider releases by language and quality.
- Clearer Discover lists and streaming availability by region.
- Subtitle search starts with the correct title and episode.

## 1.8.3 (1812)

*Find where to watch*

- See streaming services and your IPTV sources together on title pages.
- Play individual episodes and keep your preferred source.
- New Discover and availability filters, with clearer media details.

## 1.8.2 (1774)

*Playback and network improvements*

- Better Dolby audio compatibility and subtitle support in MPV.
- More complete provider matches and quicker update checks.
- Save named proxy and VPN profiles in encrypted backups.

## 1.8.1 (1759)

*Unified movie and series favorites*

- One favorites page with folders, availability checks and release alerts.
- Keep watched episodes and resume playback from the title page.
- The web interface and backups include the same favorites and watch progress.

## 1.8.0 (1676)

*Automatic subtitle sync*

- Align subtitles to the soundtrack automatically, including across languages.
- Find and download OpenSubtitles tracks directly from the player.
- Browse new cinema and streaming releases with ratings and favorites.

## 1.7.1 (1625)

*Free access and richer title pages*

- All app features became free; AI providers still charge separately for API usage.
- TMDB title and episode details add trailers, cast and filmographies.
- Improved programme guide navigation and voice selection.

## 1.6.4 (1599)

*Stalker portals and network options*

- Add Stalker/MAG portals for live TV, movies, series and recordings.
- Clearer programme guide and channel filtering.
- Proxy settings and a built-in WireGuard VPN in the Fire edition.

## 1.6.3 (1558)

*Subtitle translation on recordings*

- Rolling captions can be translated on saved recordings, including after seeking.

## 1.6.3 (1556)

*Backup servers and radio*

- Add multiple backup servers and play audio-only radio stations.
- More reliable live subtitle translation.

## 1.6.3 (1553)

*TV grids and channel numbering*

- Choose poster grid density and favorite channel numbering.

## 1.6.3 (1549)

*Faster Multiview setup*

- Multiview layouts open and save faster on the web interface.

## 1.6.2 (1545)

*Faster library navigation*

- Channel lists and movie folders open faster, even with large providers.

## 1.6.1 (1537)

*Guide and live captions*

- Guide updates keep existing programmes available while refreshing.
- Optional live captions wait for complete sentences before translation.

## 1.6.0 (1527)

*Open beta*

- Paid app features became temporarily available without a subscription during open testing.

## 1.6.0 (1522)

*Plans and playback improvements*

- Manage app plans and restore purchases; AI provider usage is billed separately.
- Improved translations across 26 languages and more reliable VOD favorites.
- Switch player engines without losing playback position.

## 1.5.5 (1512)

*Translation on recordings and catch-up*

- AI subtitle translation works on recordings and catch-up playback.
- Playback speed is remembered across episodes.

## 1.5.4 (1510)

*Clearer AI controls*

- Start subtitle translation or audio-based AI from the corresponding track menu.
- Adjust subtitle appearance and see daily AI costs in the player.
- Switch series episodes without leaving playback.

## 1.5.3 (1484)

*Continue movies and series*

- Resume movies and series with reliable episode order and watched status.
- Dedicated media favorites and Continue Watching, with better TV focus restoration.

## 1.5.2 (1477)

*Compact TV browsing*

- Browse folders and channels beside live preview, with quick access to history and providers.
- Improved TV navigation and stronger connection and web interface protection.

## 1.5.1 (1465)

*Custom remote controls*

- Assign short- and long-press actions and choose how live preview starts.
- Live preview on wide mobile screens and more reliable large catalog imports.

## 1.5.1 (1461)

*Seamless live preview*

- Switch between preview and fullscreen without interrupting playback or AI processing.
- A short release summary appears after updates.

## 1.5.0 (1450)

*TV browsing improvements*

- Faster channel search and more flexible favorites views.
- More accurate AI cost tracking and more stable live preview.

## 1.4.9 (1430)

*Multiview*

- Watch up to four channels with audio switching and fullscreen expansion.
- New browsing filters and more reliable large libraries.

## 1.4.8 (1414)

*Renewed movie and series browsing*

- Detailed title pages, easier episode selection and new sorting and filtering options.
- More reliable TV navigation, seeking and AI playback.

## 1.4.7 (1392)

*Your own subtitle library*

- Upload SRT subtitles through the web interface and use them across your videos.
- Customize subtitle appearance and timing, with optional AI translation.

## 1.4.6 (1383)

*More consistent voice-over*

- Improved speaker voice matching, timing and programme volume recovery.
- The full Google TTS voice catalog is available again.
