# MAC-Based IPTV Player: Build Plan

Updated: 2026-11-27

## Goal and decisions

Every TV shows a MAC-style ID. You or the customer enter it on a website and add playlists there, or the customer adds them on the TV; both sides stay in sync. Same idea as IBO Player.

**Decisions made**

- Website: a WordPress plugin.
- Users: customers (MAC + device key) and you (admin panel).
- Activation: per MAC, trial first, then paid.
- Targets: Android TV, Fire TV, TV boxes (APK). LG webOS is a later phase.
- Base app: IPTVnator (MIT), rebranded with your own name and icon.

**Who does what**

- Controller (Claude chat): plan, Claude Code prompts, review after every phase.
- Builder (Claude Code): writes the code in two repos, the app fork and the WordPress plugin.

## Architecture

```text
TV app ------------> API for the app (register + sync, token needed) ----+
Customer (browser) -> Customer page (MAC + device key login) ------------+--> Database
You (admin) --------> Admin screens (activate, extend, block) -----------+    (devices, playlists, events)

API, customer page and admin screens all live inside one WordPress plugin.
Streams come straight from the IPTV provider, not through your server.
```

The app, customers and you all talk to one plugin. The plugin owns the database, so the app only obeys the status it receives.

## Device ID

Android 6 and newer hides the real MAC, so the app builds its own MAC-style ID. Customers never see the difference.

- **MAC-style ID:** made once from the device's Android ID, shown as `AA:BB:CC:DD:EE:FF`. It survives reinstalls and changes only after a factory reset. A random ID is the fallback.
- **Device key:** a 6-digit code the server creates on first registration and the TV shows next to the MAC. The website login needs both.
- **App token:** a long private token the server gives the app at registration. The app sends it with every API call.
- **Activation screen on the TV:** MAC, device key, website address, and trial or expiry status. During the trial it opens at every launch, with Continue. Settings → Device and activation always shows the MAC, device key, status and days left.

**Does the ID change on reinstall? It should not.**

- **Android and Fire TV:** no. The Android ID stays the same when the app is reinstalled with the same signing key. It changes after a factory reset, or if you later sign the app with a different key, so the first customer APK must already use your final release key. Verify on a real Fire TV in Phase 3.
- **LG webOS:** no. The ID comes from LG's own device ID (LGUDID), tied to the TV and kept after a factory reset. It needs webOS 3.0 or newer and does not work in the emulator.
- **If an ID ever changes:** an admin action, Move to new MAC, carries the playlists and activation to the new ID.

Sources: [LG Device Unique ID API](https://webostv.developer.lge.com/develop/references/device-unique-id), [LG forum on LGUDID after factory reset](https://forum.webostv.developer.lge.com/t/does-lgudid-is-unique-for-per-tv/3907).

## WordPress plugin

One plugin does everything on the server: data, API for the app, customer page, and admin screens. It should run on its own WordPress site, not inside your store, because every TV calls it on each launch.

**Data**

| Table | Holds |
| --- | --- |
| devices | MAC, device key (hashed), app token (hashed), status, trial end, expiry, app version, last seen |
| playlists | device, name, type (M3U or Xtream), URL or server/user/password (encrypted), optional EPG URL, order, added from (TV or website), last change time, deleted marker (tombstone), client_id from the TV |
| events | registrations, activations, logins, blocks (for support) |

**API** (`/wp-json/tvplayer/v1/`)

| Endpoint | Caller | Does |
| --- | --- | --- |
| `POST /register` | App | Creates the device, starts the trial, returns MAC, device key, token |
| `GET /config` | App | Returns status, expiry, server time and the device's playlists, deleted ones as tombstones |
| `POST`, `PUT`, `DELETE /playlists` | App | The TV adds, edits and deletes its playlists; latest change wins |
| `POST /portal/login` | Website | MAC + device key gives a short session |
| `/portal/playlists` | Website | List, add, edit, delete, reorder playlists |

**Customer page:** a shortcode `[tv_portal]`. Enter MAC and key, then manage playlists and see trial or expiry.

**Admin screens:** search any MAC, view its playlists, activate, extend, block, reset the device key, move to a new MAC, see events.

## App changes

Work happens in your fork of the IPTVnator repo, mainly in `tv-shell/` (the Android and Fire TV shell) plus the web app it carries.

1. **Rebrand:** your app name, icon, TV banner, package ID and your own signing key. Keep the MIT notice and a "based on IPTVnator" line in About.
2. **Register on first launch:** build the MAC-style ID, call `/register`, store the token.
3. **Activation screen:** shows MAC, device key, website address, status and days left. It is the first screen when the device is new, expired or blocked, and at every launch during the trial. After a reinstall of a registered TV it asks for the device key.
4. **Two-way sync:** every add, edit or delete on the TV is sent to the website; the TV pulls the full list, deletions included, at launch, every 4 hours, on resume and on Refresh. Latest change wins. Changes made offline are queued and sent later.
5. **Playlists on the TV:** customers add, edit and delete M3U URL and Xtream playlists. Types without a web address (local file, pasted text), Stalker, backup restore and Delete all are not offered.
6. **Offline grace:** the app keeps its last playlists and works for 7 days without reaching the server. Expired and blocked devices keep their playlists, hidden; nothing is wiped.
7. **Clean-up:** remove IPTVnator links, update checks and anything pointing to the original project.

Decided after Phase 0: Java owns the MAC-style ID, the app token and the device key (Android Keystore), the calls to the plugin, the native Activation screen and the offline grace. Java hands the playlists to the page through the existing TvShell bridge, never through a new local web address, because other apps on the TV can reach that address. The hosted-library, pairing and QR features are hidden, and synced playlists carry a managed marker.

Decided during Phase 3 (replaces the earlier "managed, read-only" design): playlists sync both ways. The page saves its own copy and sends each change to Java over the bridge; Java keeps an encrypted list with a queue of unsent changes and talks to the plugin. A new playlist carries a UUID `client_id`, so a retried request never creates a duplicate; edits and deletes carry `client_changed_at`, the TV time corrected by the server clock. The token never reaches JavaScript, and the device key is shown only on native screens. Only the first EPG URL of a playlist syncs, because the website keeps one.

## LG webOS app (later phase)

The LG build is a separate app in the same repo (`apps/tv`), packaged as an `.ipk`. It gets the same changes: ID, registration, Activation screen, two-way sync and rebrand. What differs:

- **Backend needed:** the IPTVnator TV app only works with a matching IPTVnator web backend (Docker), even when sources are typed on the TV. You would host it. Phase 0 confirms which parts it still does once the plugin owns the playlists.
- **App ID:** the backend only accepts listed app origins, and the origin contains the app ID. After the rebrand, the new ID must be added to its allowed list.
- **Installing:** for testing, Developer Mode on the TV plus LG's command-line tools on a PC. That does not scale to customers; the alternative is an LG Content Store submission with review. Your decision, see the list at the end.
- **Tested so far:** webOS 5.x on one 2020 LG TV. Newer versions are untested.

Source: [IPTVnator TV app README](https://github.com/4gray/iptvnator/tree/master/apps/tv).

## Activation and licensing

The server decides what a device may do. The app only obeys the status it receives.

| Status | Meaning | What the app does |
| --- | --- | --- |
| trial | Starts at first registration, default 7 days | Plays normally; Activation screen with Continue at every launch |
| active | Paid until a date, or lifetime | Plays normally |
| expired | Trial or paid period ended | Shows the Activation screen only; playlists stay on the TV, hidden |
| blocked | You blocked the device | Shows the Activation screen only; playlists stay on the TV, hidden |

**How a device gets activated**

- First: you set the status and expiry by hand in the admin screen.
- Later (Phase 5): a WooCommerce product with a MAC field at checkout. When the order is completed, the plugin activates or extends that MAC.

The website works for trial, active and expired devices, so an expired customer can still reach their playlists and renew.

## Phases and Claude Code tasks

Loop for every phase: paste the prompt into Claude Code, let it finish, then have it commit and push its report or changes to a branch. The controller checks it against the acceptance list before the next phase starts.

**Phase 0: Recon and setup (app repo)**

```text
Fork of 4gray/iptvnator is cloned. Do not change code yet. Read tv-shell/README.md, tv-shell/AGENTS.md and the Android project. Report: (1) where playlist sources are stored and loaded in the app, (2) the best place to add device registration and server sync (Java layer or Angular layer) with reasons, (3) every IPTVnator link, update check or donate prompt to remove, (4) the exact commands to build the APK locally and with the GitHub Actions workflow, (5) a short note on what a later LG webOS build in apps/tv would need. Write the report to docs/recon.md.
```

Acceptance: report answers all four points with file paths. Nothing else changed.

**Phase 1: Plugin core (new repo)**

```text
Create a WordPress plugin tv-player-manager. Add tables devices, playlists, events, and an accounts table with a nullable account_id on devices (unused for now). Add REST routes under /wp-json/tvplayer/v1: POST /register, GET /config. Register takes the app's MAC-style ID (validate the format), creates a 6-digit device key and an app token (store hashes only), and starts a 7-day trial. Config needs the app token and returns status, expiry and playlists. Add a WP admin screen to search devices, activate, extend, block, reset device key, move a device to a new MAC and add playlists by hand. Encrypt playlist passwords at rest. Add rate limiting on both routes. Write PHPUnit tests and curl examples in README.
```

Acceptance: curl register then config works; a wrong token gets 401; hashed values only in the database; admin can activate and block.

**Phase 2: Customer portal**

```text
Add shortcode [tv_portal]. Login with MAC + device key (rate limited, short session). After login the customer sees status and expiry and can add, edit, delete and reorder playlists (M3U URL or Xtream server, user, password, optional EPG URL). Limit 5 playlists per device (setting in admin). Mobile friendly, plain design, nonce on every write. Customer never sees other devices.
```

Acceptance: full playlist cycle from a phone browser; wrong key is refused after 5 tries; changes appear in GET /config.

**Phase 2b: Two-way sync (plugin repo)**

```text
Add POST, PUT and DELETE /playlists for the TV app with the app token. Latest change wins: the TV sends client_changed_at, the server clamps it to its own time and answers 409 with its own version when it is newer. Deletes leave tombstones that GET /config returns, with server_time. POST takes an optional client_id (UUID) so a retried create returns the existing playlist instead of a duplicate. Expired and blocked devices cannot write.
```

Acceptance: a TV edit older than a website edit gets 409; a website delete reaches the TV as a tombstone; the same POST sent twice creates one playlist.

**Phase 3: App integration (app repo)**

```text
Implement the app changes from the plan: MAC-style ID from Android ID, register on first launch, store token securely, Activation screen (MAC, device key, website URL, status), 7-day offline grace. Follow the split in section 2 of docs/recon.md: Java owns the ID, token, plugin calls, Activation screen and offline grace; the page and Java talk through the existing TvShell bridge, with no new local HTTP route. Hide the hosted-library, pairing and QR features. Make the server URL one build-time setting. Add tests for status handling: trial, active, expired, blocked, offline.

Revision (two-way sync, plugin branch phase-2b): customers add, edit and delete M3U URL and Xtream playlists on the TV; remove types without a web address. Java sends every change (UUID client_id on create, client_changed_at corrected by the server time) and pulls the full list, deletions included, at launch, every 4 hours, on resume and on Refresh; offline changes are queued. Remove the read-only locks; blocked or expired devices keep their playlists, hidden. In trial, show the Activation screen at every launch with Continue; Settings always shows MAC, device key, status and days left; keep the device-key box after a reinstall.
```

Acceptance: new emulator shows MAC and key; adding a playlist on the website shows it in the app after Refresh; a playlist added, edited or deleted on the TV shows on the website, also after being offline; blocked device falls back to the Activation screen and gets its playlists back when unblocked.

**Phase 8 (later): LG webOS integration (app repo)**

```text
Do the same app changes in apps/tv for LG webOS: ID from the LGUDID (luna deviceid/getIDs, with the permission it needs in appinfo.json), same registration, Activation screen, two-way sync and offline grace. Use the plugin API unchanged. Make the plugin URL and the web backend URL build-time settings. Rebrand the app ID and title and add the new origin to the backend's CLIENT_URL. Build the .ipk with pnpm nx run tv:package.
```

Acceptance: the .ipk installs on one LG TV in Developer Mode; the ID is the same after a reinstall; a playlist added on the website shows after Refresh.

**Phase 4: Rebrand and release build**

```text
Rebrand with the name and icon I provide: app name, package ID, launcher icon, TV banner, splash, About screen (keep MIT notice, add based-on-IPTVnator line). Remove IPTVnator links and update checks. Set up signing with my own keystore through GitHub secrets. Run the Build TV shell APK workflow and produce a signed release APK.
```

Acceptance: no IPTVnator name or icon visible in the app; APK installs over the previous build; signed with the new key.

**Phase 5: Activation by purchase**

```text
Add WooCommerce support to the plugin: products Activation 1 year and Lifetime with a required MAC field at checkout (validated against the devices table). On order completed, activate or extend that MAC and log an event. Refund or cancel reverses it.
```

Acceptance: test order activates the right MAC; refund blocks or shortens it; wrong MAC is refused at checkout.

**Phase 6: Hardening and device test**

```text
Security review of the plugin and the app: SQL, XSS, CSRF, brute force, token leaks in logs, playlist passwords in responses and backups. Fix findings. Add an admin export of devices. Write a customer install guide.
```

Acceptance: review list closed; tested on one real Fire TV stick and one Android TV box.

**Phase 7 (later): Customer accounts**

```text
Add optional customer accounts to the plugin: email + password login on the website that lists every device linked to the account. A customer links a device with its MAC + device key, and can unlink it or copy playlists from one device to another. Use the accounts table and account_id column from Phase 1. Device key login keeps working unchanged. Admin can see which devices belong to an account.
```

Acceptance: one account manages 3 devices; MAC + device key login still works; unlinking leaves the TV working.

## Security and risks

- **Customers' provider passwords** are stored on your server. Encrypt them (key kept outside the database), never write them to logs, and return them only to the device's own app token.
- **Guessing:** the website needs MAC + device key, rate limited. The app API needs the token, so knowing a MAC gives nothing.
- **HTTPS only** for the site and the API.
- **Stolen token:** someone who extracts it from a rooted TV sees only that one device's playlists.
- **Trial abuse:** a factory reset gives a new ID and a new trial. Accepted for now; the admin screen shows it.
- **Content and store rules:** the app is a player only and ships with no channels or playlists. Keep that in your terms and any store listing. This plan distributes by APK, not through app stores.
- **Experimental base:** the IPTVnator TV shell is marked experimental, so Phase 6 tests on real devices.

## Needed before building

- [ ] App name and icon (needed by Phase 4; a temporary name works until then)
- [ ] Domain or subdomain for the WordPress site that runs the plugin
- [ ] Trial length (plan assumes 7 days)
- [ ] Playlists allowed per device (plan assumes 5)
- [ ] Offline grace period (plan assumes 7 days)
- [ ] Plans and prices for Phase 5 (for example 1 year and lifetime)
- [x] Decided: customers add, edit and delete playlists on the TV and on the website; both sync (latest change wins)
- [ ] GitHub account where the app fork and the plugin repo will live
- [ ] Later (LG phase): Developer Mode for testing only, or an LG Content Store submission for customers
- [ ] Later (LG phase): a VPS to host the IPTVnator web backend (Docker) that the LG app needs
- [x] Decided: MAC + device key per TV, customer accounts added later (Phase 7)
