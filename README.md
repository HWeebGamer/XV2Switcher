# XV2 Switcher

A portable Windows desktop app for switching a Steam installation of Dragon Ball Xenoverse 2 between two game folders at the same Steam path. It requires Windows 10 or 11 with .NET Framework 4.8 and write access to the game folder and its parent. The app runs locally. It contains no game files or mods.

## Downloads and updates

**Upgrading from v1.x?** Use the [standalone updater](https://github.com/HWeebGamer/XV2Switcher/releases/latest/download/XV2Updater.exe) once. Older versions expect a separate signature file and may report a missing signed updater. Starting with v2.0.0 the app reads the updater signature from SHA256SUMS.txt.

- [Portable ZIP](https://github.com/HWeebGamer/XV2Switcher/releases/latest/download/XV2Switcher.zip) for a new installation. Extract it into a writable folder outside the game and run XV2Switcher.exe.
- [Standalone updater](https://github.com/HWeebGamer/XV2Switcher/releases/latest/download/XV2Updater.exe) for older copies. Close the switcher, put the updater beside your existing XV2Switcher.exe and run it. Alternatively, choose Browse and select the existing EXE. Check the displayed location before continuing. The updater works offline and includes the version it was released with. If no existing app is selected, it offers a new installation in %LOCALAPPDATA%\XV2Switcher\App.
- [Release history](https://github.com/HWeebGamer/XV2Switcher/releases) for version notes and SHA-256 checksums. Only download software from this repository. The project uses its own update signatures. Windows may show an unknown publisher because these are not Windows Authenticode signatures.

Version 2.0.0 and later check GitHub for stable releases on startup. The Updates button shows when a newer release is available. Choose Install and restart to download and verify the updater against the public key embedded in the app. The updater replaces only XV2Switcher.exe, keeps the previous version beside it as a .bak file, and reopens the switcher. To revert manually, close the app, preserve the current EXE elsewhere and rename the backup to XV2Switcher.exe.

To check manually or turn off startup checks, click Updates. The startup request contacts GitHub for the latest release. No game path, files or saves are sent. Offline use is supported. Update preferences and downloaded updaters live under %LOCALAPPDATA%\XV2Switcher.

The verification cache is stored in profiles.json inside the sibling .XV2Switcher folder. Keep that folder in place. Closing, reopening or updating the app preserves the cache. Changes to the game, drive, or cache format can require another full check.

## Use it

1. Place XV2Switcher.exe outside the game and profile folders. Run it from any location. It searches Steam libraries automatically. To select a different installation, choose Change and open its START.exe. You can also pass the game folder as the first argument.
2. For Steam build 25345532, choose Scan installation. Review the report, then choose Import and restore for an existing modded game or Create profiles for a clean game. Scanning makes no changes. Other builds require a known clean installation for initial setup.
3. Close the game and mod tools. Wait for Steam downloads and verification to finish. If Eternity Tools shows Parked, it is already installed. Otherwise, follow the setup steps below.
4. Choose Switch to Modded. Use Open XV2INS to manage mods or Install .x2m to send one or more packages to XV2 Mods Installer. Complete the prompts in XV2INS and check its mod list. Closing the installer returns control to the switcher. Use Open game folder for loose files. Play offline.
5. Close the game and mod tools. Choose Switch to Unmodded. The switcher checks the clean inventory, restores it and checks again. Added files, data\InstallData, generated menus, logs, loaders and changed executables stay in Modded. Switch back to resume using them.

Choose **Launch via Steam** in Unmodded to open Steam app 454650. The selected game folder must match its Steam library manifest. In Modded, **Launch Modded** starts bin\DBXV2.exe directly with bin as its working directory. Play Modded offline. Launching does not change profiles. Wait for Steam to finish starting the game and close the game before switching.

Save data and Steam Cloud are shared. Back up your saves before modding. The switcher does not change anti-cheat settings or certify online compatibility.

## Discord and the system tray

Open **Discord** in the top bar. Both settings start off and are saved locally for your Windows account.

- **Show XV2 Switcher activity on Discord** shares the active profile, general activity, elapsed time, switcher artwork and a GitHub download link through the Discord desktop app. Friends may see when you browse mods, use the installer or play Xenoverse 2. The switcher leaves mod names, paths, Steam IDs and saves out of the activity. Reopen Discord settings in the switcher to see the connection status. Discord’s own activity privacy settings control visibility.
- **Minimize to the system tray while playing** hides the switcher when it detects the game and restores it when the game exits. Double-click its tray icon to show it sooner or right-click to exit. Tray mode works independently of sharing.

Leave the switcher running for activity updates. It reconnects if Discord restarts. Turn sharing off and save settings or close the switcher to clear its activity. Discord can still detect games independently.

## Browse mods in Modded

Use **Appearance** to adjust thumbnail size, rounded corners and animations. Changes apply immediately and are saved for your Windows account. **Reset** restores medium thumbnails, rounded corners and fades. Windows animation settings take priority. The list shows initials or package types when artwork is unavailable. Select older Citadel entries to load their previews.

Select **Switch to Modded → Browse mods**. The button is hidden in Unmodded and during setup, repairs and interrupted switches. Opening the browser contacts GameBanana for its [PC Xenoverse 2 listings](https://gamebanana.com/games/6119), selected mod details and previews. Search and category filtering run locally. The star saves a favorite. **My library** also works offline.

1. Check the author’s page for dependencies, conflicts and compatible game versions. **Download to library** copies an eligible GameBanana file into the sibling profile folder. The app checks its size and the checksum supplied by GameBanana. This cannot guarantee safety or compatibility. Downloads are limited to 256 MB.
2. **The Citadel** combines the public VideoGameMods sitemap with recent Xenoverse 2 uploads. The switcher caches the link index locally for 24 hours. **Refresh** checks for changes. Search matches words in mod page addresses and available titles. The index may miss new or unlisted mods and titles that differ from their addresses. Select a result to load its title, author, upload date and preview when available. Choose **Recent only** for recent uploads and category filters. **Citadel ↗** opens the site with your current query. **Download on The Citadel** opens the selected author’s page in your default browser. **Nexus Mods** also opens in your browser. After downloading, use **Import file** for a trusted local X2M, ZIP, 7z or RAR. RAR and 7z inspection needs a current 7-Zip installation. You can also extract the X2M yourself and import it.
3. In **My library**, select one X2M and choose **Review install**. Finish Eternity Tools setup if needed. Close the game and save editors and wait for Steam Cloud to finish. After confirmation the browser stages the selected X2M, backs up detected Xenoverse save accounts and opens XV2INS. If no account with saves is detected, review the warning before proceeding. A failed required backup stops the handoff.
4. Follow the prompts in XV2INS and check the result there. The library lists downloaded packages, including ones you have never installed. Use XV2INS to manage installed X2M mods. Downloads never run or apply automatically. Launch trusted programs separately through **Installers**.

Downloads and favorites stay in ModLibrary inside the sibling .XV2Switcher folder. Switching profiles leaves them there. Both Review install and the separate Install .x2m button check installed versions and back up detected saves before opening XV2INS. Make a manual backup before opening XV2INS directly or installing loose files.

### Multi-install X2Ms

In Modded, use **Install .x2m** to select files from disk or **My library → Select X2Ms** to pick packages across the library and its archives. Use the checkboxes, Ctrl, Shift or **Select all**. Open nested archives through the bundle picker first.

Choose **Review** to check duplicate files, alternate versions, installed mods, character codes and mapped file overlaps. Remove duplicate copies or versions of the same mod ID and review again. Check dependencies and use separate batches when installation order matters.

**Install selected** rechecks the selection and creates one verified save backup per detected account for the whole batch. XV2INS opens once. Follow its prompts and close it to see which IDs and versions were recorded. An unchanged version cannot confirm a reinstall. Check XV2INS before retrying any unconfirmed package. Partial installations are possible.

### Bundled mods

In **My library**, select an archive and choose **Choose bundled mods…**. Select up to 50 components. X2M packages and nested archives are copied to My library for separate review. Open each nested archive to inspect the next level. ZIPs can also contain loose variants in separate folders. Selected loose groups start disabled in **Loose mods**. For loose 7z or RAR components, extract a folder first.

Check the author's instructions before combining variants. Unsupported files, scripts and installers are excluded from loose groups. A group can be incomplete if it depends on these files. If an import stops, earlier successful additions remain. The original archive stays in the library.

### External installers

Open **Modded → Browse mods → Installers**. Use only software you trust. If a package contains an installer, extract the full archive outside the game and switcher storage and keep its companion files together. **Choose EXE** displays the full path, SHA-256 and embedded signer if available. The displayed signer does not establish trust. **Scan with Defender** requests a Microsoft Defender scan of the selected program. It does not scan every companion file or guarantee safety.

1. Close the game and other mod tools. Pause Steam updates. By default the switcher holds existing CPK archives in the game's cpk folder open read-only until review finishes. Keep the switcher open and avoid Steam updates. Enable **Back up CPK archives too** only if the installer needs to edit those files. That option can require space for a second game copy. **Back up and run** requires confirmation. The switcher backs up detected saves and verifies backups of other files before launching the selected installer. Identical files share backup data. After review, newly created copies of unchanged files are discarded unless needed by installer history.
2. Choose the displayed Modded game folder in the installer. Wait for all installer windows and background tasks to finish. **Compare files** lists added, modified and removed files. This includes any other edits made during installation. **Keep changes** records the results. If a shared archive or enabled loose pack was changed, restore the changes before continuing.
3. **Restore files** returns the listed game files to their previous contents and removes tracked additions. Later edits block restoration. Undo overlapping installers newest first. Save progress is restored separately through **Save backups**. If interrupted, reopen **Installers** to complete the comparison or resume restoration before switching.

Installers run as ordinary Windows programs and can change other folders, the registry and the backups themselves. Keep an independent backup. Tracking covers regular game files only. It cannot undo external changes, directory layout, permissions or Windows settings. Keep the entire sibling .XV2Switcher folder, including ExternalInstallers. Complete pending work before using older versions because they cannot see installer history.

### Loose mods

**Returning to v2.0.0?** Disable and remove packs that use the new v2.1.0 file types before reverting. Older versions cannot read those entries in the loose mod index.

Open **Modded → Browse mods → Loose mods**. Choose a ZIP from My library, a ZIP up to 2 GB through **Choose ZIP**, or a separate extracted folder. Pick a single variant at a time. A character pack can contain paths such as `data\chara\GBR\GBR_000_Hair.emd` or `GBR\GBR_000_Hair.emd`. The character code must be three characters and match the filename prefix. Extract RAR or 7z files first. Shared databases, executables, patches and ambiguous variants are unsupported.

For maps, music, voices, UI, effects, skills, text and video, keep the original game paths. Examples include `data\stage\TEST\TEST.map`, `data\sound\BGM\CAR_BGM.awb`, `data\ui\iggy\battle.iggy` and `data\vfx\chara\HUM\HUM.eepk`. A category folder such as `stage` or `sound` also works. Loose CAR_BGM.acb and CAR_BGM.awb at ZIP root or inside BGM map to data\sound\BGM. Keep matching audio banks together. These are whole-file replacements. New stages or skills requiring registration, audio conversion and database merging still require the author's tools. Only supported paths and extensions are accepted. A pack can contain up to 1,500 assets, 2 GB per file and 4 GB total. Allow disk space for stored copies, backups and temporary files.

For movesets, select a character folder such as **data\chara\HUM** or a ZIP or folder containing files such as HUM.ean, HUM.cam.ean, HUM.fce.ean, HUM_PLAYER.bac, HUM_PLAYER.bcm, HUM_PLAYER.bdm and HUM.bai. The switcher uses the code in each filename and never converts movesets between characters. A three-character parent folder must match that code. Follow the author’s instructions for packages requiring installer steps.

1. Add a pack to store a disabled copy in the sibling .XV2Switcher\LooseMods folder. Only use trusted packages. Keep the whole folder with your profile backups.
2. Close the game and XV2INS. Choose **Review enable** and check every destination and any overlapping packs. **Apply changes** disables each conflicting pack in full, restores its non-overlapping files and enables the selected pack. Different filenames can still conflict in game.
3. **Review disable → Apply changes** restores the original loose files and removes assets added by the pack. Before replacing files, the switcher verifies the backups in **LooseMods** and records paths, hashes and modification times in **LooseMods\Backups**. Each hash identifies a corresponding .asset file in LooseMods. Switching to Unmodded parks the active packs with Modded. Disable affected packs before using XV2INS or editing those files elsewhere.
4. If a change is interrupted, reopen **Loose mods → Restore files** before launching or switching. If an external change is reported, preserve the changed file separately and restore the expected version before retrying. Removing a disabled pack forgets its listing. Stored assets and backups remain on disk.

### Library sources and removal

**My library** saves the listing for direct GameBanana downloads. After opening a Citadel mod through the switcher, importing its package can link it by original filename and size. Select **Match sources** to check unlinked packages against the catalogs. Matching compares local files with public listing details. The switcher does not upload your packages. A source match is for display and does not establish safety or compatibility.

Use **Source…** to link a GameBanana or Citadel mod URL manually, correct a match, refresh the listing or unlink it. The arrow beside the favorite star opens the linked page. The library saves source details locally and caches thumbnails after loading them.

**Remove…** offers two choices. **Keep file** hides the package from the library and compatibility checks. Choose **Folder** to locate the stored copy and **Import file** to restore it. **Delete file** permanently deletes the library copy shown in the prompt. Both choices leave installed mods and separate downloads alone.

### Detect browser downloads

In **The Citadel**, enable **Watch downloads** before downloading. The switcher starts with your Windows Downloads folder. If your browser saves elsewhere, use **Change folder**. The folder and checkbox setting are saved locally. Monitoring is off by default. Closing the mod browser pauses it. Reopening automatically resumes it if you left it enabled. The first check skips existing files. After that, reopening also checks for downloads that arrived while the browser was closed. A local history of file fingerprints helps avoid repeat prompts. Uncheck the box to keep it off.

Wait for **Watching downloads**. The switcher checks every two seconds across all mod browser tabs and retries if the folder becomes unavailable. Existing files are skipped unless they change. The switcher checks directly inside the chosen folder for ZIPs up to 2 GB and X2M, 7z, RAR and EXE files up to 256 MB. EXE prompts only open a review. It waits for a stable, readable file. Other downloads or files copied into that folder may also appear. Check the filename and source before choosing **Yes, import**. This copies the file into My library and leaves the original in place. **No, skip** leaves it alone. Installation is a separate step. If a prompt is missing, use **Missed a file?** to pick the completed file. Check the folder shown and whether your browser uses a subfolder.

### Check library compatibility

Open **Modded → Browse mods → My library → Check compatibility**. The scan reads the entire library, even when a search or category filter is active. Choose **Flagged only** to focus on findings. Select a row to see the archive names, individual X2Ms and the shared ID, character code or file path. The short code in brackets matches the beginning of the library filename. You can select and copy the report text.

- **Possible conflict** flags different packages with a shared mod ID or character code, or overlapping game paths. Different versions or optional variants of one mod can trigger a warning. Compare their instructions and choose the version you want before installing.
- **Duplicate** identifies identical X2M packages. Keep one copy for installation. Matching file contents alone do not count as a conflict.
- **Incomplete** indicates missing metadata, an unsupported layout or a read error. RAR and 7z require 7-Zip. Their loose files can be compared by path only. The report marks these matches as unverified.
- **No overlap found** applies to checked IDs and paths only. This scan compares library packages, including alternatives in a single archive. It does not determine load order or check runtime behavior, game versions or dependencies.

### Update installed X2M mods

With Modded active, import or download the package you want to compare. In My library, run Check compatibility. The category menu now includes **Updates only** for packages newer than the XV2INS record and **Older packages** for possible downgrades. Select an item for the individual X2M names and versions. A single archive can contain several variants.

The switcher reads the active game's data\InstallData\*.x2d records. It compares matching internal mod IDs and numeric MOD_VERSION fields, independent of filenames and upload dates. A different ID sharing an installed character code is flagged for review. An unreadable record, a missing record or untracked loose files can make this check incomplete. It cannot establish that every installed file is intact.

Select the desired X2M and choose Review install. Read the version comparison and confirm the update in XV2INS. The switcher checks the package and version result again before launch. Check the installed list afterward. **Never move or delete .x2d records to uninstall a mod.** Use XV2INS to update or uninstall it. Keep the original package and a separate backup of your modded files in case you need to revert. Save backups protect progress but do not restore mod files.

The scanner compares fixed replacement paths under JUNGLE, character and stage directories, and loose files at the archive root under data, bin and XV2PATCHER. It cannot infer every dynamically assigned destination. It never installs, removes or disables a mod. Run the scan again after changing the library.

GameBanana listing dates and individual file upload dates are shown in UTC. New downloads retain these dates in a small .dates file beside the archive. The library shows the local date added separately. Previous downloads and manually imported packages may have an unknown upload date.

## Protect your saves

Close Xenoverse 2 and any save editors. Wait for Steam Cloud to finish syncing. Open **Saves**, check your Steam account ID and select **Back up now**. Multiple accounts have separate histories. **Back up changed saves before switching profiles** is optional for each account. It skips unchanged saves and stops the switch if a required backup fails. Make a manual backup before installing mods or changing game builds, even if automatic backups are enabled.

The switcher copies DBXV2.sav and collabo.DAT where present in the Windows SaveGames account folder and supported Steam userdata locations under 323470 and 454650. It keeps each copy separately with its original bytes, account folder ID and last-write time. The profile label indicates which profile was active when the backup was made. Profiles still share one set of saves. The app does not edit embedded IDs or change Steam settings, login files or Cloud metadata.

Choose **Open backup folder** to copy your history to a separate drive. Backups stay in %LOCALAPPDATA%\XV2Switcher\SaveBackups under your numeric account ID until you remove them. Keep their filenames and account folders unchanged. These files contain personal game data. Keep them private and use only your own trusted backups.

### Restore

1. Close the game and save editors. Wait for sync to finish, disable Steam Cloud for Xenoverse 2 in Steam's game properties and exit Steam completely. Keep Steam closed throughout the restore.
2. In **Saves**, choose the original account, pick a backup and select **Review restore**. Check the date, profile and files. If the saved copies differ, each returns to its own location. Confirm only if this is the progress you want.
3. The app verifies the snapshot, saves a separate **Safety** copy of the current files, then replaces and verifies each file. It refuses a different account, a failed checksum, or a backup that omits an existing save file. Backups of missing or empty files may be useful for recovery but cannot be loaded as a playable save.
4. If interrupted, keep the game and Steam closed and choose **Recover previous save** in Saves. Keep all backup files in place until recovery completes. To undo a completed restore, review the Safety backup from immediately before it.
5. Check your progress with the matching game version and mods while Cloud is still off. [Steam Cloud](https://partner.steamgames.com/doc/features/cloud) may sync at launch or exit. If you see a conflict, check which copy you want to keep before syncing. A checksum verifies the copied bytes. It cannot detect every corrupt save or verify compatibility with a particular mod setup.

## Starting with an already modded game

Close Xenoverse 2 and mod tools and wait for Steam downloads to finish before scanning. The app includes a reference inventory for Steam build 25345532. It contains six relative directories and the relative paths, sizes and SHA-256 hashes of 65 original files. It contains no game binaries, saves, account identifiers or personal paths. An installation outside Steam needs an exact executable match to enable the reference scan.

- **Extra files only.** Import and restore keeps your current game tree as Modded. The switcher builds Unmodded from verified originals and activates it. Entire extra folders such as data and XV2PATCHER are kept together, so the report counts each of those folders as one item. This preserves the installer records under data\InstallData.
- **Changed or missing originals.** The scan checks nearby backup files by size and hash. Use Find originals in a backup to select a second copy or a partial backup with the same relative folder layout. Only matching files are used. A modified CPK needs its own clean replacement even in compact mode.
- **No matching backup.** For a matching Steam installation, Prepare repair parks the existing setup and activates a temporary folder containing the verified originals. Do not play yet. In Steam, open the game's Properties, select Installed Files and choose Verify integrity of game files. Wait for Steam to finish, then choose Check repaired files in the switcher. The switcher checks every original and rejects extra files before showing Unmodded. [Steam verification guide](https://help.steampowered.com/en/faqs/view/0C48-FCBD-DA71-93EB/)
- **Stopping a repair.** Before starting Steam verification, Return to Modded brings your previous files back. Resume repair returns to the incomplete folder. Never run Steam verification on the active Modded folder. If Steam changes the build, stop and preserve both folders. A different build requires a new clean reference. Shared archives can be affected by Steam updates.

Keep a separate backup of valuable mods and saves. Import preserves game-folder files, including unknown extras. It does not migrate external mod managers or their settings. Set up the switcher's isolated XV2INS separately if needed. The reference is a snapshot of one installation, not a universal Steam file database.

## Eternity Tools

The patcher and installer are independent community releases. The portable ZIP contains neither. Use [Eternity’s download page](https://www.videogamemods.com/the-citadel/dragon-ball-xenoverse-2/mods/eternity). Read the release changelog for the matching patcher. The following pairings are supported by this switcher.

| In-game version | Patcher | XV2 Mods Installer |
| --- | --- | --- |
| 1.27.00 | xv2patcher_4.8.rar | XV2INS.rar 4.81 |
| 1.26.00 or 1.26.01 | xv2patcher_4.7.rar | XV2INS.rar 4.81 |

Windows file properties can show a stale version. The app reads the game’s displayed version string in the Modded copy of DBXV2.exe. An unknown version disables tool setup. A newer release with different file hashes needs an updated package list.

Choose Set up tools and select the patcher archive, then the installer archive. Automatic RAR import requires 7-Zip in Program Files. Alternatively, extract each separately and choose XV2PATCHER\xv2patcher.ini followed by xv2ins.exe. Keep each extracted folder intact. The switcher checks SHA-256 against the downloaded releases, imports the default bin\xinput1_3.dll and XV2PATCHER tree into Modded, and sets offline_mode to true in new configurations. It skips the alternate loader, scripts and optional editors. Existing files with conflicting content stop import, and existing patcher settings are preserved.

The app keeps xv2ins.exe in the sibling profile folder under Eternity\Installer. Open it through the switcher. Only the child process gets a private APPDATA folder at Eternity\Settings. This keeps its game directory separate from other XV2INS installations. Running the installer directly or through a Windows .x2m file association may use a different profile. If prompted, select bin\DBXV2.exe in the active Steam game folder. Initial setup can take a minute to generate files.

### Repair XV2INS

1. Close the game and XV2INS. Switch to Modded. In Eternity Tools choose **Details**, **Set up tools** or **Repair tools**, then **Check XV2INS**.
2. Check the managed installer and the saved game path. The app also reports separate copies named xv2ins.exe in the game root, bin, the switcher folder and their standard XV2INS subfolders. Other locations can be checked with **Select installer**. A different checksum means the version is unverified. It does not prove a copy is older.
3. If the installer asks where the game is, use **Copy EXE path** and paste the path to bin\DBXV2.exe. Choose **Repair game path** if the private settings point to another installation. A malformed settings file may need a fresh configuration.
4. To replace the managed copy, choose **Select installer** and select XV2INS.rar or the extracted xv2ins.exe. Renamed copies are accepted if the verified 4.81 checksum matches. Review the destination before confirming. A patcher archive and DBXV2.exe cannot serve as installer downloads.
5. Replaced files are backed up under Eternity\Backups in the sibling profile folder with a .bak suffix. A failed replacement attempts to restore the previous files. Other copies and Windows file associations are left alone. Launch with **Open XV2INS** to use the verified copy. If needed, finish patcher setup separately.

XV2INS handles the package, installation prompts and uninstall list. The switcher checks the original files and prevents switching while the installer runs. See [the installer source](https://github.com/eterniti/xv2ins/blob/master/mainwindow.cpp) for its file argument handling. A successful installer exit alone does not confirm a mod was installed.

## Storage and verification

The inactive files and profiles.json live beside the game in a folder ending in .XV2Switcher. Keep this folder with the installation. Never install mods into it directly. A manually selected path is remembered in %LOCALAPPDATA%\XV2Switcher\game.txt.

- Compact mode shares verified, unchanged original .cpk files directly inside cpk. New archives belong to the profile that adds them. An already modified archive stays private during import. To patch a shared original after setup, use full mode instead.
- Full mode needs free space for another installation. It keeps an independent copy of every file and can take several minutes to verify.
- **Quick checks** are the default for both profiles on fixed NTFS drives. The app compares all expected file and directory names and sizes. For files of at least 1 MiB it reuses a successful SHA-256 check only when the volume, file ID, length, creation time, write time and NTFS change time still match. New, changed and smaller files are hashed. Missing files, unexpected entries or hash mismatches stop the switch. The first check of an older profile can take several minutes while it builds the cache.
- **Full check on return** reads and hashes every original before switching back to Unmodded. The checkbox is remembered for your Windows user. The app uses full checks when the drive cannot provide reliable cache information. **Verify clean files** always hashes every original, including shared archives, even while Modded is active.
- Quick checks depend on file metadata and cannot detect silent corruption that leaves that metadata unchanged. Use a full check whenever you need independent byte-level verification. Initial reference scans and Steam repair checks always read the original data.
- If a shared archive changed, the switcher stops. Save the modified archive separately and restore the original of the same build. Compact storage has no second copy of that archive.
- A switch records the planned moves before it starts. If it fails, the app attempts to undo them. After an interruption, close the game and tools, stop Steam activity and choose Recover profile. Keep both folders and the manifest intact until recovery finishes.

## Updates and troubleshooting

Update the game with Unmodded active. After a Steam build change, preserve the existing .XV2Switcher folder by renaming it with a dated suffix while the app is closed. Check the game for leftover files, verify it with Steam, then create new profiles. Reinstall compatible mods in the new Modded profile. Keep the old folder until you have everything you need.

If Steam updated Modded, back up both directories before making changes. Start again with a known clean install. Steam verification may leave extra mod files behind. Do not mix executables from one build with archives from another.

An empty bin\TEMPORARY directory can appear after a game session. Version 1.4.1 allows this exact empty directory to appear or disappear. Files and subfolders inside it still go through the usual checks, and links remain blocked. You do not need to remove the empty folder or recreate profiles.

If an unexpected file appears in Unmodded, preserve it outside the game directory before rechecking. Restore any missing or changed originals. The switcher refuses to overwrite conflicting files. A failed initial setup may leave a separate .setup- folder containing partial copies. Check it before removing it.

To stop using the switcher, switch to Unmodded and verify it. Close the app and archive the sibling profile folder to retain your mods. No background service is installed.
