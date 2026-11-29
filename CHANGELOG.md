# Changelog

Published Sileo builds (`com.0x17.persona.rootless` / `.roothide`). Newest first.

## [2.8.7] - 2026-11-29

### Fixed
- The app showed outdated version numbers (Home `v1.0`, Profile `1.0 · 1.0`, About `2.1.0`, lock screen `v2.0.0`). All of them now show the installed package version
- Roothide: the app's own settings are now stored inside the jailbreak root (`jbroot("/var/mobile/Persona")`). The previous path (`/rootfs/var/...`) only works for jailbreak command-line tools, not for the app itself
- Roothide: backup, restore, keychain and wipe now use the real path for the app's own file access and the `/rootfs` path only for jailbreak command-line tools
- Editing a backup comment now stops if the backup folder cannot be opened, instead of running its delete commands in another folder

### Changed
- 2.8.7 was re-released: rootless 2.8.7-5 and roothide 2.8.7-6 replace 2.8.7-1. Rootless settings stay in `/var/mobile/Persona`

## [2.8.6] - 2026-11-29

### Added
- Fake location now also hooks the iOS 17+ Swift location API (`CLLocationUpdate.liveUpdates`) and covers the legacy `didUpdateToLocation:fromLocation:` callback

### Fixed
- Roothide: Persona could not be installed from Sileo because its required Proxy and Helper packages were only published for rootless. Both are now published for roothide (arm64e) too
- With fake location on, apps that only use the older location permission callback were never told that access had been granted
- With fake location on, region enter/exit, region state and beacon events never reached the app
- Spoofed locations now keep the original timestamp instead of always looking brand new

### Changed
- Visit events (`didVisit`) are not delivered while fake location is on: their coordinates cannot be changed and would reveal the real place

## [2.8.5] - 2026-11-25

### Added
- TikTok Pro (`com.ss.iphone.ugc.tiktok.pro`) is now covered by the TikTok-specific identity hooks

### Changed
- The Sileo repo now keeps older versions — you can pick and downgrade to a previous build in Sileo

## [2.8.4] - 2026-11-15

### Fixed
- iOS version was not spoofed in apps that read it through `ProcessInfo` (e.g. AIDA64 showed the real iOS 18.7 / 26.0). On iOS 18 and later `ProcessInfo` is a Swift subclass (`_NSSwiftProcessInfo`) with its own implementation that the existing hook never reached; that class is now hooked directly
- Storage (total / free space) was not spoofed in apps that read it through URL resource values (`volumeTotalCapacity`, `volumeAvailableCapacityForImportantUsage`, e.g. AIDA64); those values are now spoofed too

## [2.8.3] - 2026-11-15

### Fixed
- Reset failed at "Clearing system cache" on iOS 18: `/var/mobile/Library/Caches/com.apple.geod` cannot be deleted itself (the folder is protected even for root) although its contents can. A cache folder that ends up empty now counts as cleared
- Firmware (iOS version) was not spoofed in apps that read `kern.osproductversion` through `sysctl()` with a numeric MIB (e.g. AIDA64) instead of `sysctlbyname()` — the real version was shown
- sysctl string values (version, build, kernel, machine, model, hostname): a size query now returns the length of the spoofed value, so a spoofed value longer than the real one is no longer cut off

## [2.8.2] - 2026-11-15

### Added
- `persona://clear-safari`: closes all apps and wipes Safari data (Safari container, SafariViewService, `~/Library/Safari`) without a confirmation prompt
- Change Device now restarts the system daemons that cache the old identity (`timed`, `nsurlsessiond`, `securityd`, `lsd`, `cfprefsd`, `identityservicesd`, `locationd`, `wifid`, `mDNSResponder`, … — 20 in total). Expect a few seconds of network drop right after
- Restoring a backup now applies the restored device identity like a device change: reloads it, applies its timezone and restarts the same daemons
- Clear System Cache also removes the LaunchServices vendor identifiers (`com.apple.lsdidentifiers.plist`, backs IDFV) and stored push notifications, then restarts `lsd`

### Fixed
- The app logged itself out (back to the login screen) when the network dropped, e.g. while switching proxy: a lost token-refresh response or a failed session check was treated as an invalid session. It now re-activates silently with the saved license key and keeps the session through network errors. Server calls are retried up to 5 times on a network drop or a 502/503/504, waiting longer each time (1s, 2s, 4s, 8s, 16s); a failed silent re-activation retries in the background (10s → 30s → 1m → 2m → every 5m) and opens the app by itself if the lock screen was showing; only an explicit server rejection (key invalid, subscription suspended/expired/cancelled, device mismatch) logs out
- `persona://rotate-proxy?host=…` never showed its result alert
- Keychain clear missed apps whose keychain group does not contain their bundle id (e.g. ProtonVPN stores under `prt.ProtonVPN`) and could hit sibling apps (`com.vendor.app` also matched `com.vendor.app2`). It now uses each app's and its extensions' real access groups from their entitlements
- Reset reported success when steps actually failed: app wipe failures, system cache leftovers and an unusable proxy are now shown as failed steps
- Clear System Cache left items the app is not allowed to delete (e.g. the QuickLook thumbnail cache); those are now removed too
- Rotate Proxy during reset now waits until the new proxy is applied before Change Device looks up the region, so the new identity matches the new exit IP
- A second `persona://reset-data` / `backup-reset` while a reset is running left a spinner on screen forever; it now reports "already in progress"
- Reset with no apps ticked asked to confirm a "Safari only" reset that then failed; it now says no apps are selected up front

## [2.8.1] - 2026-11-13

### Fixed
- Crash on opening App Targeting on iOS 18.4.1 (Dopamine): app icons were rendered through IconServices/CoreImage, which took its OpenGL ES path in Persona's process and called a NULL function. Icons are now read straight from each app's bundle; the private icon API is only used on iOS 26+

## [2.8.0] - 2026-11-13

### Added
- `persona://system-enable` / `persona://system-disable`: standalone on/off for Override System (fake serial / UDID / MAC), the same as `persona://identity?overrideSystem=true|false` without touching any other setting
- Sysctl spoofing now covers the numeric-MIB `sysctl()` path too, not just `sysctlbyname()`: fingerprint code that queries `sysctl({CTL_KERN, …})` / `{CTL_HW, HW_PRODUCT}` directly used to read the real kernel values. Added the full `CTL_KERN` set (`KERN_OSTYPE`/`OSRELEASE`/`OSVERSION`/`VERSION`/`HOSTNAME`/`MAXVNODES`/`BOOTTIME`) and `HW_PRODUCT`, plus the string keys `kern.osproductversion`, `kern.version`, `kern.bootsessionuuid`, `kern.maxvnodes`
- Generate Device Name switch (Identity → Device): off reports a generic "iPhone" for the device name, `uname` nodename and `kern.hostname` instead of the fake name. Also settable via `persona://identity?generateDeviceName=true|false`. `kern.osproductversion` now follows the Override OS Version switch

## [2.7.0] - 2026-11-07

### Added
- `persona://identity?overrideSystem=true|false` turns Override System (fake serial / UDID / MAC) on or off, as the Identity screen's switch does but without its confirmation; turning it on with no system identity saved makes one
- `persona://device-selection?hardware=…&firmware=…` (each repeatable) replaces the devices and iOS versions that reset picks from: hardware by model name (`iPhone 14 Pro`, every variant of it) or identifier (`iPhone15,2`), firmware by version (`17.4.1`), looked up in the server's device catalog (needs a login and a network). A key left out keeps its picks, a name the catalog does not know changes nothing, and an iOS version that no picked device runs is left out (as Quick Select does)

## [2.6.1] - 2026-11-05

### Fixed
- IDFA never changed on Reset / Backup & Reset / Switch Identity: the app sent the current IDFA to the device-generate API, which echoed it back unchanged. The old IDFA is no longer sent, so every device change now gets a fresh IDFA (idfv/uuid already rotated)

## [2.6.0] - 2026-11-05

### Added
- RRS backups can be renamed (tap a backup → Rename): updates the zip file name, the root folder inside the zip (via `zipnote`, no recompression), `metadata.json`, the database row and the Restore Queue — works on a temp copy and only swaps it in once verified

### Fixed
- IDFA spoofing had no effect in most apps: ad SDKs check App Tracking Transparency first and never read the IDFA when tracking is not authorized. With Fake IDFA on, `ATTrackingManager.trackingAuthorizationStatus` / `requestTrackingAuthorization` now report "authorized" (no system prompt) and `isAdvertisingTrackingEnabled` returns YES
- Crash when tapping Rotate Proxy in More (also on timed / `persona://rotate-proxy` rotation): the "proxy rotated" notification was posted from a background thread and rebuilt the UI off-main
- Global Config: the keyboard covered the tracking URL field — the list now scrolls the field above the keyboard; Done or a swipe dismisses it

## [2.5.0] - 2026-10-28

### Changed
- Backup names: no spaces, app name + compact timestamp (`Tinder_20260924_211532`, multi-app joined with `+`); manual names are sanitized too; same-name collisions get a `-2`/`-3` suffix
- Production writes nothing to `/var/tmp`: injection markers, the MobileGestalt self-verify (`dlopen` + `MGCopyAnswer` in the daemon ctor), the storekitd AMS class probe, the SpringBoard markers/kill log and the LaunchServices API dumps are gated on a sentinel — `touch /var/jb/etc/persona-diag` turns them back on for debugging, no rebuild needed

### Fixed
- Quick back-to-back backups colliding on the same timestamp name and failing to create a new file
- App Store downloads silently failing with Override-System UDID on: the purchase window (real UDID for `appstored`/`storekitd` during a purchase, real `guid=` on `buyProduct`) had been disabled, so the store backend answered HTTP 500 again
- Upgrading from a 2.3.0 install silently killed Override System: the old `system_device.json` (encrypted `info` blob, no udid/ecid/MACs) failed to decode, so toggles answered "No system data to update", the reset flow dropped its system step and the tweak served nothing. Fields are now optional and a legacy file is completed locally on first launch.
- Toggling a setting by tapping the ROW (not the switch) flipped the switch visually but never saved: 8 rows in Global Config and the App Store "Fake Device ID" row now persist on row taps too.

### Security
- Helper daemon socket is root-only (`0600` + `getpeereid()` gate): before, any app on the device could connect to `/var/run/persona-helper.sock` and drive the root daemon — wipe every app's keychain, clear SQL rows, sign the store account out
- Bundle ids sent to the Helper (and in its local SQL fallback) are validated against `[A-Za-z0-9._-]` before reaching the `DELETE FROM genp/inet/cert/keys` statements, closing an SQL injection that ran as root against the system keychain

## [2.3.0] - 2026-09-24

### Added
- "Uninstall Apps after Reset" toggle in Global Config (default off) — when on, reset ends with a final step that uninstalls the targeted apps
- App Targeting: "Not Installed" section listing selected apps that were removed from the device — tap to unselect them (they were invisible before and stayed ticked forever)
- Live step progress in loading alerts ("Step X/Y — label") for reset / backup-and-reset / backup; failure alerts now name the exact step that failed
- RRS backup/restore run as an explicit overall step plan with progress (backup: 7 steps incl. ZIP integrity verification; restore: 8 steps incl. service restart)

### Changed
- RRS list filters "Restored" / "Not restored" now mean restored today / not restored today; selection toolbar simplified (per-row restore & re-backup removed from toolbar)
- Device quick-select defaults are iPhone-only now (iPads excluded)

### Fixed
- Full-dump keychain restore was broken — a SQL dump (CREATE TABLE + INSERTs) can never be applied to the live DB. Restore now builds a fresh DB from the dump and swaps it in after restarting `securityd` (live DB kept as `.bak-persona`)
- Wipe of uninstalled targeted apps: orphaned App Group containers + app bundles are now found via container metadata / Info.plist scans and deleted (SpringBoard usually removes data containers itself, but groups and bundles could survive)
- Stacked alerts on back-to-back operations — result alerts no longer pile up 2–3 deep; the previous alert is dismissed before the next one presents
- RRS selection state going stale after filtering (filtered list is now computed live instead of a stored copy)

## [2.2.0] - 2026-09-23

### Added
- App Store account management via URL scheme: `persona://login-itunes` (Apple ID, 2FA-aware), `persona://itunes-status`, `persona://logout-itunes`; new `Itunes/` subproject (`PersonaItunes` binary) + AMS sign-in hooks + "Login App Store" row in Settings
- `logout-itunes` now also wipes the system account store: SIGKILLs `accountsd`/`amsaccountsd`, then clears `/var/mobile/Library/Accounts` after a successful store sign-out
- Helper daemon subproject (`com.0x17.persona.helper`): keychain backup/restore CLI + socket daemon; SQL-based selective or full keychain backup (works around iOS 26 root keychain-scope limitation)
- Timezone override without hooks: re-points the `/private/var/db/timezone/localtime` symlink, with `PersonaTZGuard` in the Helper daemon re-applying it every 30s so it survives chronod/cfprefsd restarts
- Safari browser spoofing: custom page UA + `navigator.platform`, WebRTC leak block/override (main frame)
- Quick actions on the More screen: switch identity, rotate/toggle proxy, backup, restore
- Device quick-select defaults (iPhone X+ / iOS 16+) + Restore Default button

### Changed
- Single app-scope semantics: ticked app = targeted app; drives injection and backup/reset/wipe/clear alike. The "all apps"/exclusion mode is removed
- Settings consolidated into Global Config (General/Config/ServiceStatus screens removed)
- No apps ticked → data ops stop with an explicit error instead of silently doing nothing

### Fixed
- App Store downloads failing silently under `override_udid` — purchase window where MobileGestalt serves the real UDID to `appstored`/`storekitd` only during the buy flow
- Sysctl hook ↔ `SFDeviceData` bootstrap recursion (Safari killed on every page load)
- Reset scope: explicit app targeting now wins over the "Wipe All Apps" toggle
