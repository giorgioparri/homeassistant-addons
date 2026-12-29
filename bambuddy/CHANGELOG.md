# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.2.1] - 2026-12-29

### Changed
- Updated BamBuddy to 1.4.1 (from 1.4.0): 14 new features, 58 fixes and four security updates. Most fixes are in the queue and the AMS: a job no longer starts before its filament is really there, a spool taken out or swapped no longer stays in its slot, and spool assignments are no longer deleted when the printer stops reporting an AMS for a while. New: copies of a plate and per-object placement in the Slice dialog, one file per plate for Slice all plates, stock by colour on the Inventory page, DYMO and 4 x 6 inch labels, and the interface in Czech. New columns are added automatically; there are no breaking API changes.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.4.1

- **Timelapses now stay on the printer after archiving.** BamBuddy used to delete the printer's copy once the archive had it. To keep doing that, turn on Settings → General → Archive Settings → Delete timelapses from the printer after archiving. Do it on P1-series printers especially: their cards fill up quickly.
- **A pause is no longer a "Printer Error" notification.** A pause set in the sliced file or made with the Pause button now sends the new Print Paused event, which is off by default: turn it on for each notification channel where you want it. Home Assistant automations that reacted to the old notification need updating.
- **Jobs added through the API follow your print settings.** Options a script or the OrcaSlicer plugin leaves out, such as timelapse and bed levelling, now come from Settings → Print Queue instead of fixed defaults. Send an option to override it.
- **A printer without its SD card gets no queue jobs.** A job for that printer waits with "No SD card", and an "Any model" job goes to another printer. The A1 and A1 mini, which have no card slot, are not affected.
- **Built-in maintenance tasks can no longer be renamed through the API,** because renaming one lost its history. Custom tasks still can.
- **Update the Bambu Studio API App to 0.1.18** if you slice from BamBuddy. It is needed to slice TPU 2.85 mm for the H3C, and it fixes filament preset settings that were ignored, which shows mostly on printers with more than one nozzle. BamBuddy 1.4.1 works with 0.1.17 as well, but without these.
- **SpoolBuddy users should update the SpoolBuddy daemon** to get the faster tag search.

## [1.2.0] - 2026-12-12

### Changed
- Updated BamBuddy to 1.4.0 (from 1.3.2), a large release: 62 new features, 12 changes, 103 fixes and three security updates. New: support for the Bambu Lab P3C and its seven-slot AMS 3P, much more for the H3C, a To do list of everything the queue waits on, job labels for order numbers, an MCP endpoint for AI assistants, network Brother QL label printing, AMS drying with each filament's own Bambu Studio settings, and slicing and printing of mixed-colour files from Bambu Studio. New tables and columns are added automatically; there are no breaking API changes.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.4.0

- **Update the Bambu Studio API App to 0.1.17** if you slice from BamBuddy. It keeps tree supports and the prime tower, slices for a High Flow nozzle, reports a multi-colour print's whole filament and handles mixed-colour files. BamBuddy 1.4.0 works with 0.1.16 as well, but without these.
- **Printers can appear in Home Assistant without YAML.** Turn on Home Assistant discovery in BamBuddy's MQTT relay settings and each printer, with its AMS units, shows up as an MQTT device. It is off by default and read-only.
- **Virtual printers in Archive mode now use File Manager mode.** Files sent from the slicer go to a shared Virtual Printer folder in the File Manager, and reach the archive only when they print. The switch happens on the first start; existing archives stay. In Review mode, pending uploads wait at the top of the File Manager page, and approving them needs the library upload permission as well as queue create.
- **Each user can have a personal access code for virtual printers.** Entered in the slicer instead of the virtual printer's code, it tells BamBuddy who sent the file. The shared code keeps working. Settings → Virtual Printer also offers a script that adds the certificate to the slicer for you, see the documentation.
- **A virtual H2C of the 2026 kind (serial starting 31B8B) gets a new serial.** Add it in the slicer again once.
- **A job for one specific printer is refused when its file was sliced for another model.** This was only checked for "Any model" jobs. Such a job already in the queue waits with the reason until you move it.
- **Billing.** With billing on, a reprint is charged at the spools it prints with, not at the archive's first price. The new charging policy for energy and printer wear leaves charges as they were until you change it.
- **The interface language is now chosen per browser,** in the account menu. The picker under Settings → General now sets the SpoolBuddy display language.
- **Smaller changes.** New default colours are added to the colour catalogue; existing ones are never changed, and a default you delete does not come back. SpoolBuddy users should update the SpoolBuddy daemon, and rewrite OpenTag3D tags written as "PETG-", "PLA-C" or "TPU 9", which now read as the base material.

### Fixed
- **BamBuddy's memory grew by tens of MiB a day.** The upstream image now limits the memory pools it keeps per thread, so a long-running App stays flat. Nothing to do on your side.

## [1.1.2] - 2026-11-20

### Changed
- Updated BamBuddy to 1.3.2 (from 1.3.1): 4 new features, 3 changes, 29 fixes. The headline fix is for anyone signed in to Bambu Cloud: the Slice dialog showed "Failed to load presets" and offered no presets at all, local ones included, and the Profiles page's cloud list failed to load. Also new: a maintenance log with a comment on every reset, and a choice of which printer an "Any model" job takes. A slice sent again from the slicer now adds a print to its archive instead of a new one. New tables and columns are added automatically; there are no breaking API changes.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v.1.3.2

- **More printer status for Home Assistant over MQTT.** If you use BamBuddy's MQTT relay, `bambuddy/printers/{serial}/status` now carries `door_open`, `active_extruder`, `tray_now`, `ams`, `vt_tray` and `hms_errors`, so automations no longer need to poll the REST API for them. If BamBuddy stops unexpectedly, the broker now publishes `{"status": "offline"}` on `bambuddy/status`.
- **Admins are decided by the Administrators group.** On the first start after the update, a user who still has the old admin role but is not in Administrators is no longer an admin. If such users are the only admins, they are added to Administrators instead.
- **MQTT smart plugs with a daily energy counter** (Tasmota's `ENERGY.Today`) lost a print's energy across midnight. Set the new Energy JSON Path (lifetime) on the plug (`ENERGY.Total` on Tasmota) to fix it; without it nothing changes. Plugs set to monitor only are no longer switched by automation.
- **AMS slots set to a support filament** before this update keep PLA (or PA) as their type until you configure them again.
- **Update the Bambu Studio API App to 0.1.14** for the security fix in its wrapper. BamBuddy 1.3.2 works with 0.1.13 as well.

## [1.1.1] - 2026-11-11

### Changed
- Updated BamBuddy to 1.3.1 (from 1.3.0): 5 new features, 4 changes, 22 fixes. The headline for this App is a fix for SQLite, the database it uses by default: closing a camera view could leave a CPU core at 100% and make pages such as Projects and Spool Inventory very slow until a restart. Also new: support for the Bambu Lab H3C, WLED lights that show each printer's status, several File Manager files queued as separate jobs, and temperatures and controls on Cam Wall tiles. New tables and columns are added automatically; there are no API changes.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.3.1

- **Update the Bambu Studio API App too, to 0.1.13 or later,** if you want to slice for the H3C. Older versions keep working for every other printer.
- **Printer error notifications have new titles.** USB, network and file errors now read "System Error" instead of "Nozzle/Extruder Error", camera faults "Camera Error", and an A1 mini's AMS Lite runouts "AMS Lite Error". Home Assistant automations or notification filters that match on the old titles need updating. Errors the printer keeps in its list are no longer sent again after every restart of the App.
- **"Any model" jobs go to the printer with the fewest print hours** on its Maintenance counter, instead of the first free printer of that model. With more than one printer of a model, jobs will land on different printers than before.

## [1.1.0] - 2026-11-06

### Changed
- Updated BamBuddy to 1.3.0 (from 1.2.5.7), the largest upstream release so far: 40 new features, 11 changes, 320 fixes. An archive now holds every print of a file, with each print's own photos, timelapse, note and outcome. Groups can be limited to some printers, and jobs can wait for staff review. Failure detection gains OctoEverywhere, notifications gain Notify! and Gotify, and the electricity price can come from a Home Assistant sensor, costed hour by hour. The interface is available in Polish.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.3.0

- **Back up before updating.** On SQLite, the first start converts the database once so ids are never reused and old leftovers are repaired; this is automatic, and new tables and columns are added as usual. Keep the backup the Supervisor offers: it is the way back to 1.0.25, because going back without it has only been tried as far as the database starting up.
- **Update the Bambu Studio API App too, to 0.1.12 or later,** if you slice from BamBuddy. It brings the new filament lists and preset fixes. Some plates get a different automatic filament pick, so check the Slice dialog.
- **The plate now moves after a print for the finish photo.** Restore plate for finish photo is on by default and now really moves the bed. Turn it off under Settings → General to keep the old behaviour.
- **Queued jobs wait instead of printing on the wrong filament.** A job whose filament cannot be matched to a loaded tray is held for a manual start; Start offers Print Anyway. With Force color match, a job waits for a spool of the exact colour and variant. A printer that refuses the upload (SD card, USB, access code) no longer fails the job: it stays queued and sends Job Waiting instead of Job Failed, so automations listening for Job Failed will see fewer of them.
- **Costs and counts change, including for past prints.** Archives count prints rather than files: printing a File Manager or project file again adds a run to its archive instead of a new one, and aborted prints count as failed. Total consumption and Recalculate Costs can give different figures. The CSV and Excel export has one row per print with new columns, so spreadsheets built on the old layout need checking.
- **Users and groups.** New permissions are granted once on upgrade, so nothing changes until you remove them, and permissions you take away no longer come back on restart. Users who see only their own files now see only their own folders: a folder whose files all belong to one user becomes theirs, and every other existing folder is shared with everyone.
- **Home Assistant, API and MQTT.** Dates in archive and statistics filters are now days in the App's timezone, which it detects from Home Assistant, instead of UTC. The MQTT relay adds `offline`, `online` and `filament/low` topics, publishes `smart_plugs/energy` once a minute, and `maintenance/alert` now carries real values and a unit field. Check templates that read them. `POST /printers/test` and three other debug or legacy routes are gone, along with the global virtual printer settings; use `PUT /virtual-printers/{id}`.
- **Smaller moves.** The sidebar's MakerWorld entry is now Model Sources, and camera tokens and the Streaming Overlay builder moved to a new Camera settings tab; old links still work. An edited Password Reset email template needs rewording, since `{password}` and `{login_url}` are gone. An external database must be PostgreSQL 13 or newer.

### Fixed
- **Stopping the App could wait for a forced kill while a camera was open.** BamBuddy waited for ever on requests in progress, and a camera stream never finishes, so the stop could end in a kill instead of a clean shutdown. The App now gives open requests 5 seconds, as upstream's own image does. Nothing to do on your side.

## [1.0.25] - 2026-10-05

### Fixed
- **The App was restarted every few minutes when the Web UI port was not 8000.** BamBuddy itself ran fine on the port you chose, but the container health check kept probing port 8000, so the Supervisor logged a start timeout after 120 seconds and, with the watchdog on, restarted the App about every 2.5 minutes for ever. The App's health check now follows the port set under Configuration → Network. This has affected a custom port since 1.0.18, when the image started inheriting upstream's health check. Fixes [#52](https://github.com/giorgioparri/homeassistant-addons/issues/52).

  Nothing to do on your side — update and the App turns healthy. If you switched the watchdog off to stop the restarts, you can switch it back on.

## [1.0.24] - 2026-10-02

### Changed
- Updated BamBuddy to 1.2.5.7 (from 1.2.5.6). A feature release: 25 new features, 40 fixes, 29 community pull requests. The headline is post-print outcome confirmation — a finished print can now ask whether the part actually came out good, answered from the web UI, the printer card, a notification, or a 👍 / 👎 on Telegram. The File Manager gains a Column view, larger previews with zoom and fullscreen, image previews, server-side PDF thumbnails, notes and photos on library files, and Combine to 3MF. New tables and columns are added automatically. Several notifications that had a toggle but never fired now send.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.7

- **Telegram reactions conflict with Home Assistant's Telegram integration.** If you pick Reaction (👍 / 👎) as a Telegram provider's verdict mode, BamBuddy polls that bot for reactions — and any other application polling the same bot stops receiving its messages. If the bot token you give BamBuddy is the one your Home Assistant Telegram integration already uses, your Home Assistant notifications will go quiet. Use a second bot for BamBuddy. In a group chat the bot must be an admin to see reactions at all.
- **HMS fault severity values change.** Faults now carry the printer's own level, and the new values appear in the status response, the WebSocket, the Camera Wall and the MQTT relay. If you built Home Assistant templates or automations on those numbers, they will read differently for the same fault. Printer-error notifications also now go out for `hms[]` faults that carry a description, which almost never happened before, so expect more of them rather than fewer.
- **Notifications that never fired now do.** Low Filament, Reorder Alert and Stock Break Alert had toggles on every provider but nothing ever sent them. If you left Low Filament on, expect one alert per assigned spool that is already low immediately after the update — and again on every restart while it stays low, which for an App means after every Home Assistant update and every backup restore. Stock alerts fire once per SKU when it reaches its reorder point.
- **BamBuddy now fetches announcements from GitHub.** One signed file from the public `maziggy/bambuddy-notifications` repository, at startup and every six hours. Nothing about your install is sent, startup is not delayed if the fetch fails, and Settings → General → Updates turns it off entirely, in which case nothing is fetched at all.
- Smaller behaviour changes worth knowing about: the queue now starts jobs in the order the queue page shows, which may differ from before if you mix pinned and "Any <model>" jobs; in Spoolman mode each spool's own size is used, and spools an earlier version reset with "Reset usage to 0" need re-weighing once; a P1S, P1P or X1E added by discovery before this release was saved as the wrong model and keeps it — correct it under Model in the printer card's Edit menu.
- **Downgrading below 1.0.22 is still not possible.** This release adds tables and columns rather than removing any, so going back to 1.0.23 works. 1.0.21 and earlier remain out of reach for the reason given in the 1.0.22 entry below.

## [1.0.23] - 2026-09-28

### Changed
- The repository moved to the GitHub username `giorgioparri` (previously `naked-head`) and the container images are now published as `ghcr.io/giorgioparri/ha-app-bambuddy-{arch}`. Nothing to do — this update pulls from the new location on its own, and GitHub redirects the old repository URL. If you are adding the repository for the first time, use `https://github.com/giorgioparri/homeassistant-addons`.

## [1.0.22] - 2026-09-24

### Changed
- Updated BamBuddy to 1.2.5.6 (from 1.2.5.5). The first release since 1.2.5 whose headline is not a feature: around 40 fixes, three behaviour changes, Swedish as the fifteenth interface language. What makes it worth updating promptly are three faults that took the whole server down rather than one page — slicing a plate of many copies of one part could get BamBuddy killed for running out of memory, a printer offline for hours could wedge the connection watchdog, and restoring a backup made by a different version could drop the live database and then fail on the way back up. The last one is now refused before anything is touched instead of halfway through.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.6

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.
- **A camera token no longer opens thumbnails.** Thirteen routes that have nothing to do with a camera — library and archive thumbnails, plate previews, timelapses, print photos, QR codes, project covers, external-link icons — used to take the camera stream token as their credential. They now take a media token carrying the identity of whoever asked, so each applies the permission its own resource is governed by. If you embed any of those images in a Lovelace card using a pasted `camera_stream`, `camwall` or `overlay` token, it will stop loading: switch to an API key, which those routes accept as `X-API-Key` or `Authorization: Bearer`. The cam wall, the streaming overlay and the kiosk views use the three real camera routes and are unaffected.
- **ntfy per-event priorities start being honoured.** They have been set, stored and silently discarded since the feature shipped. The values already in your database take effect on restart, so an event you mapped to Min or Low will arrive quieter than it did before. That is the setting working, not notifications going missing.
- **Downgrading to 1.0.21 or earlier is no longer supported.** On first start this release drops an unused column from `user_wallets`, and that is not reversible. An older version does still start on the migrated database, but any page reading that column can fail, and a backup written by this release is now refused on restore by an older one. If you want a way back, take a backup before updating and keep it — a backup made by 1.0.21 restores onto 1.0.21 as it always did.

## [1.0.21] - 2026-09-06

### Fixed
- **Changing the Web UI port had no effect.** The port set in Configuration → Network was recorded but never read, so the App always started on 8000: the new port answered nothing, the old one kept working, and the "Open Web UI" button — which does follow the setting — pointed at a dead port. It now starts on the port you configure; clearing the field falls back to 8000. Fixes [#43](https://github.com/giorgioparri/homeassistant-addons/issues/43).

### Changed
- Configuration → Network now lists only the Web UI port. The other ten entries were never configurable: BamBuddy fixes some internally and the Bambu Lab protocols fix the rest, and because this App uses host networking Home Assistant cannot remap them either — editing those fields did nothing. They are documented in `DOCS.md` instead, along with the FTP passive data range, which is too wide to appear in the panel at all. Nothing breaks if you had changed any of them: those values had no effect before either.

## [1.0.20] - 2026-08-30

### Changed
- Updated BamBuddy to 1.2.5.5 (from 1.2.5.4). Upstream hotfix for a regression that could stop every RTSP camera at once on installs whose launcher does not pin Python's asyncio event loop. **This App was never affected:** it has pinned `--loop asyncio` since its first release, and the same pinning also rules out the silent Virtual Printer FTP truncation described in the upstream notes. Nothing else in 1.2.5.4 is changed by this release.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.5

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.

## [1.0.19] - 2026-08-29

### Added
- The App documentation now states the upstream license: BamBuddy is published under the AGPL-3.0, which entitles you to its source — the link is in `DOCS.md`. The packaging in this repository stays MIT.

### Fixed
- The image's OCI license label declared `MIT`, which described only the packaging. It now says `MIT AND AGPL-3.0-only`, matching what the image actually contains.

### Changed
- Updated BamBuddy to 1.2.5.4 (from 1.2.5.3). A fix-heavy release upstream, with around 90 fixes — the heaviest runs on AMS and K profiles, on archives from prints BamBuddy did not dispatch, and on Spoolman cost attribution. The one substantial feature running through it: a spool now carries a different filament preset per printer model and a K profile per hotend, and every path that configures an AMS slot honours both. Around it sit scheduled AMS drying, Filament Track Switch support, Dutch as the fourteenth interface language, and Home Assistant sensors bound to storage locations. No breaking changes.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.4

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.
- Documentation uses "App" throughout, following Home Assistant's 2026.2
  rename of add-ons.

## [1.0.18] - 2026-08-23

### Fixed
- **Plate detection could not be enabled.** The toggle stayed off no matter what, on every version of this App since 1.0.0. The cause was in the image build, not in BamBuddy: the App installed OpenCV from Alpine's `py3-opencv` package, which targets the Alpine branch's own Python (3.12), while the application ran on the base image's Python 3.13. The module was there, just under an interpreter nothing used, and BamBuddy disables plate detection silently when `import cv2` fails. Fixes [#9](https://github.com/giorgioparri/homeassistant-addons/issues/9).

  Nothing to do on your side — update and the toggle works. If you had turned on `Require plate clear` as a workaround, you can leave it on: it is a separate safety net and still worth having.

### Changed
- The image is now built on top of the official upstream BamBuddy image instead of a Home Assistant Alpine base, with the add-on supervision layer added on top. Practically: the Python environment is now byte-for-byte the one upstream builds and tests, instead of one reconstructed on a different C library. No configuration changes and no migration — your data, printers and settings are untouched.
- Because the base image changed, the first update after this release re-downloads BamBuddy in full — roughly 500 MB over the wire, against a few megabytes for a normal version bump. On disk the App grows from about 1.6 GB to about 1.9 GB. Later updates go back to pulling only what changed.

## [1.0.17] - 2026-08-15

### Changed
- Updated BamBuddy to 1.2.5.3 (from 1.2.5.2). A feature-and-fix release upstream, with 39 fixes and several new features. No breaking changes. It adds tables and columns, applied automatically on both SQLite and PostgreSQL at first start.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.3

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.

### Fixed
- Dropped the `gcode_viewer` copy step from the image build: upstream replaced the vendored PrettyGCode viewer with libvgcode in 1.2.5.3, so the directory no longer exists and the build failed on it.

## [1.0.16] - 2026-08-04

### Changed
- Updated BamBuddy to 1.2.5.2 (from 1.2.5.1). A maintenance release upstream, focused on the camera, timelapse and finish-photo pipeline and on the K-profile / Flow Dynamics screens, plus seven smaller features. No breaking changes. It adds two database columns (a per-virtual-printer AMS-mapping flag and a timelapse baseline on print archives), applied automatically on both SQLite and PostgreSQL at first start.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.2

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.
- **⚠️ Breaking change — `share_subfolder` / `media_subfolder` are now lists, renamed `share_subfolders` / `media_subfolders`.** They were introduced one release ago as single text fields; making them lists means you can expose more than one folder per root, and matches how `trusted_frame_origins` already works. Sorry for changing this option twice in short order.
  - **Migration:** if you set a value in 1.0.15, re-enter it as a list entry after updating. Coming from 1.0.14 or earlier, see the 1.0.15 entry below — the guidance there still applies, just add list entries instead of filling a single field.
  - Entries are sanitised before use: a `..` segment is rejected, a redundant `/share/` or `/media/` prefix is now **stripped** rather than used verbatim (1.0.15 warned but still produced `/share/share/...`), and a bare `/share` or `/media` is refused, since exposing a whole root is exactly what these options exist to prevent.
- Both options now appear in the App's main configuration instead of under "unused optional configuration options", so the feature is discoverable without hunting for it.
- `certfile` moved the other way, into the optional section — it only does anything when `use_system_trust_store` is on, and having it in the main list implied it was needed on every install.

## [1.0.15] - 2026-07-28

### Changed
- Updated BamBuddy to 1.2.5.1 (from 1.2.5). A bugfix-only upstream release — no new features, no breaking changes. It adds one database column (file modification times), applied automatically on both SQLite and PostgreSQL at first start.

  Full upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/v1.2.5.1

  If you are coming from 1.0.12 or earlier (BamBuddy 0.2.4.9), read the 1.0.13 entry below first — all of its upgrade callouts still apply to you.

- **⚠️ Breaking change — replaced `enable_share` / `enable_media` (booleans) with `share_subfolder` / `media_subfolder` (strings).** The previous toggles exposed the *entire* `/share` or `/media` folder to BamBuddy's File Manager — since these folders are shared by every App and integration on the HA instance, this meant BamBuddy could see (and, if writable, modify) files belonging to unrelated Apps. The new options scope access to a single named subfolder instead (e.g. `share_subfolder: bambuddy` exposes only `/share/bambuddy`), and there is intentionally no option to expose the whole folder anymore.
  - **Migration — this one needs a manual step.** Your old `enable_share`/`enable_media` setting is *not* carried over: those keys no longer exist, and "the whole folder" has no equivalent in the new options by design. After updating, open the App configuration and fill in the new field.
    - If your files were already in a subfolder of `/share` or `/media` (e.g. `/share/3dprints`), just enter that subfolder's name (`3dprints`) and everything works exactly as before — same path in BamBuddy's File Manager, nothing to move.
    - Only if you kept files directly in the root of `/share` or `/media` do you need to move them into a subfolder first, then register the new path in **File Manager → Add external folder**.
  - The subfolder is created automatically on first start if it doesn't exist.
  - Input is sanitized against `..` path segments; a leading `/share/` or `/media/` typed into the value is logged as a warning rather than silently accepted.

### Fixed
- **BamBuddy's own backups no longer inflate Home Assistant's App backups.** Previously, BamBuddy's internal backup folder lived inside this App's persistent data volume, which Home Assistant's own backup feature snapshots in full — every HA backup taken after that point would also contain every BamBuddy backup made since, growing without bound. BamBuddy's backup folder is now redirected to `/share/bambuddy_backups`, which HA does not include in its own backups by default.

  **What happens to your existing backups.** On the first start after updating, any backups found in the old location are **moved** to `/share/bambuddy_backups` — copied first, then verified file by file, and only then removed from the data volume. This is deliberate: leaving a second copy inside the data volume would keep inflating your HA backups, which is the whole point of the change. You'll see `Migrating existing BamBuddy backups to /share/bambuddy_backups` in the App log when this runs. Nothing to do on your side.

  **If the migration can't be verified** (a copy fails, the disk is full, `/share` is read-only), nothing is deleted: the originals are left in place, renamed to `backups.not-migrated`, and the log shows an error instead. In that case, once you've confirmed `/share/bambuddy_backups` holds everything you care about, delete the leftover folder manually — it is *not* removed automatically, and it will keep bloating your HA backups until you do:

  1. Install the **File Editor** or **Samba** App if you don't already have it.
  2. Browse to the App data folder: `apps/data/<prefix>_bambuddy/bambuddy_data/backups.not-migrated`. The `<prefix>` is a hash that differs on every installation — look for the folder ending in `_bambuddy`.
  3. Compare its contents against `/share/bambuddy_backups`, then delete the `backups.not-migrated` folder.

  If you'd rather keep those old backups, move them somewhere under `/share` or `/media` instead of deleting them — anywhere outside the App's data volume is fine.

## [1.0.14] - 2026-07-25

- Switched to pre-built images published on GHCR (amd64 + aarch64)
- Install and update no longer compile the image locally, fixing out-of-memory hangs on low-RAM ARM boards (e.g. Raspberry Pi 4)
- Local Dockerfile build retained as automatic fallback

## [1.0.13] - 2026-07-24

### Changed
- Updated BamBuddy to 1.2.5 (from 0.2.4.9). Upstream changed its versioning scheme — the leading digit went from 0 to 1, but this is a normal successor release on the same code base, not a rewrite.

### Notes
Upstream release notes: https://github.com/maziggy/bambuddy/releases/tag/1.2.5

Behaviour changes worth knowing about before updating:
- Bed levelling, flow calibration and nozzle-offset calibration are now three-way Off / Auto / On, with new prints defaulting to Auto. Existing queued prints are migrated automatically.
- Bambu Cloud sign-in state is now detected correctly. If you linked your Bambu account before enabling authentication, you may need to re-link once from the Profiles page.
- P1S / P1P AMS drying is screen-only — upstream removed Start/Stop because P1 firmware discards the command.
- REST smart plugs (Shelly): if your Energy JSON Path points at a lifetime counter, move it to the new "Energy JSON Path (lifetime)" field.
- Take a fresh backup after updating — backups made on older builds carry a degraded schema.

## [1.0.12] - 2026-07-15

- **Fixed a config upgrade issue**: `enable_share`, `enable_media`, and `certfile` (added in 1.0.11) were required fields in the schema, which broke saving the configuration for anyone who updated from 1.0.10 or earlier without those keys already present. They are now optional (`bool?`/`str?`); the App already handled their absence gracefully at runtime (features simply stay disabled), it was only the schema stopping the save. Applied the same fix preemptively to `enable_ipv6`, introduced below, for the same reason.
- **Removed the Supervisor `watchdog`** added in 1.0.11. On at least one system it caused repeated false-positive restarts every ~2 minutes, unrelated to BamBuddy's actual health — traced to the health-check connection silently timing out rather than failing fast. Not worth the risk for the benefit it provided; may reconsider in the future with a more targeted implementation.
- **Added `enable_ipv6` option (opt-in, off by default).** 1.0.11 changed the default bind address from `0.0.0.0` to `::`, intended to add IPv6 support while keeping IPv4 working (a `::` bind is normally a superset of `0.0.0.0` on Linux). In practice, this stopped accepting IPv4 connections entirely on at least one system — even with IPv6 disabled at the kernel level (`net.ipv6.bindv6only=0`), pointing to a uvicorn/asyncio-level socket behavior rather than an OS setting we can check for. Given the severity of the failure mode (complete loss of access, including via reverse proxies/tunnels), IPv6 is now **off by default** (`0.0.0.0`, matching every version before 1.0.11) and only enabled if `enable_ipv6` is explicitly turned on. If enabling it makes BamBuddy unreachable, disable it again from the Configuration tab in YAML mode and restart — this always restores access.

### Note on 1.0.11

Shortly after the 1.0.11 release, a bug was found in the automatic timezone detection: the code piped `curl`'s output into `bashio::jq`, but `bashio::jq` doesn't read from stdin — it crashed the App on every start (`jq: parse error: Invalid numeric literal at line 2, column 0`), triggering a restart loop. This was fixed directly on `main` without a version bump; if you installed or updated during that window and are still seeing this error, use **Repository → Check for updates** followed by **Rebuild** to pick up the fix, or update to 1.0.12.

## [1.0.11] - 2026-07-14

### ⚠️ BREAKING CHANGES — action required after updating

- **`trusted_frame_origins` changed from a single string to a list.** If you already had this option configured (any non-empty value), **the App will fail to start after this update** until you fix it manually:
  1. Go to the App's **Configuration** tab.
  2. Switch to **YAML mode** (the `{}` icon, top right of the config editor).
  3. Change `trusted_frame_origins` from a string to a list — one origin per line, e.g.:
     ```yaml
     trusted_frame_origins:
       - "http://192.168.1.100:8123"
       - "https://ha.yourdomain.com"
     ```
  4. Save and restart the App.
  - If you never configured this option, no action is needed.

- **`bambuddy_external_roots` has been removed**, replaced by two simple toggles: `enable_share` and `enable_media`. If you had this option configured with any path (e.g. `/share/3dprints`), **that configuration is silently dropped by this update** — it will not carry over automatically, and File Manager's external folders will stop working until you re-enable them:
  1. Go to the App's **Configuration** tab.
  2. Enable `enable_share` and/or `enable_media` depending on which folder(s) you used.
  3. Save and restart the App.
  4. In BamBuddy, go to **File Manager → Add external folder** and re-add `/share` or `/media`.

### Other changes

- Bind on `::` instead of `0.0.0.0` so BamBuddy is reachable over IPv6 in addition to IPv4 by @grischard in https://github.com/giorgioparri/homeassistant-addons/pull/10
- Detect timezone automatically from Home Assistant at startup instead of a manual `timezone` option (falls back to UTC if it can't be retrieved) by @grischard in https://github.com/giorgioparri/homeassistant-addons/pull/11
- `use_system_trust_store` now actually installs the certificate into the container's trust store (new `certfile` option), instead of only setting an environment variable with no effect.
- Added a Supervisor `watchdog` so the App restarts automatically if BamBuddy stops responding.
- Added `ca-certificates` package to the image (required for the certificate installation above).

### New Contributors

- @grischard made their first contribution in https://github.com/giorgioparri/homeassistant-addons/pull/10

**Full Changelog**: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.10...bambuddy-v1.0.11

## [1.0.10] - 2026-07-12

- Fixed a crash in `bambuddy_external_roots` handling: the `run` script called `bashio::addon_config`, which doesn't exist, instead of reading `/data/options.json` directly.

## [1.0.9] - 2026-07-12

- Fixed `trusted_frame_origins` disappearing from the UI editor after an add-on restart (removed empty-string default from `options`, kept it as a truly optional `schema` field). Applied the same fix to `bind_address`, which had the same latent issue.
- Added `ha_url` / `ha_token` options for Home Assistant integration. Enabled `homeassistant_api: true` so both default automatically to the Supervisor's own Core API and token when left unset.
- Added `database_url` option to use an external PostgreSQL database instead of the built-in SQLite database.
- Added `bambuddy_external_roots` option to allow registering external File Manager folders under `/share` or `/media`. Mapped `share:rw` and `media:rw` in `config.yaml` to support this.
- Added `use_system_trust_store` option to trust self-signed certificates.
- Pinned the upstream BamBuddy builder image to an explicit version tag (`BAMBUDDY_VERSION` build arg) instead of `:latest`, to guarantee the intended BamBuddy version is actually built regardless of Docker layer caching.

## [1.0.8] - 2026-07-07

- Updated BamBuddy to v0.2.4.9
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.9

## [1.0.7] - 2026-06-28

- Updated BamBuddy to v0.2.4.8
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.8

## [1.0.6] - 2026-06-14

- Updated BamBuddy to v0.2.4.7
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.7

## [1.0.5] - 2026-06-09

- Updated BamBuddy to v0.2.4.6
- Narrowed FTP passive port range from 50000-50100 to 50000-50029
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.6

## [1.0.4] - 2026-06-08

- Added `trusted_frame_origins` configuration option for sidebar embedding without Cloudflare

## [1.0.3] - 2026-06-03

- Updated BamBuddy to v0.2.4.5
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.5

## [1.0.2] - 2026-05-31

- Updated BamBuddy to v0.2.4.4
- Full release notes: https://github.com/maziggy/bambuddy/releases/tag/v0.2.4.4

## [1.0.1] - 2026-05-26

- Added Virtual Printer certificate instructions to README

## [1.0.0] - 2026-05-26

- Initial release of the Home Assistant add-on
- Based on BamBuddy v0.2.4.3
- Supports amd64 and aarch64 architectures
- Persistent storage via HA Supervisor data volume
- Configurable bind address for multi-IP setups (e.g. IP alias to avoid port conflicts)
- Configurable timezone and log level

[Unreleased]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.2.1...HEAD
[1.2.1]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.2.0...bambuddy-v1.2.1
[1.2.0]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.1.2...bambuddy-v1.2.0
[1.1.2]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.1.1...bambuddy-v1.1.2
[1.1.1]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.1.0...bambuddy-v1.1.1
[1.1.0]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.25...bambuddy-v1.1.0
[1.0.25]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.24...bambuddy-v1.0.25
[1.0.24]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.23...bambuddy-v1.0.24
[1.0.23]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.22...bambuddy-v1.0.23
[1.0.22]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.21...bambuddy-v1.0.22
[1.0.21]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.20...bambuddy-v1.0.21
[1.0.20]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.19...bambuddy-v1.0.20
[1.0.19]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.18...bambuddy-v1.0.19
[1.0.18]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.17...bambuddy-v1.0.18
[1.0.17]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.16...bambuddy-v1.0.17
[1.0.16]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.15...bambuddy-v1.0.16
[1.0.15]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.14...bambuddy-v1.0.15
[1.0.14]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.13...bambuddy-v1.0.14
[1.0.13]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.12...bambuddy-v1.0.13
[1.0.12]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.11...bambuddy-v1.0.12
[1.0.11]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.10...bambuddy-v1.0.11
[1.0.10]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.9...bambuddy-v1.0.10
[1.0.9]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.8...bambuddy-v1.0.9
[1.0.8]: https://github.com/giorgioparri/homeassistant-addons/compare/bambuddy-v1.0.7...bambuddy-v1.0.8
[1.0.7]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy?before=bambuddy-v1.0.8
[1.0.6]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.5]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.4]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.3]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.2]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.1]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
[1.0.0]: https://github.com/giorgioparri/homeassistant-addons/commits/main/bambuddy
