# Intents

What this package changes in upstream's behavior, and why. Patches are only the current way to get there: they are grouped by file (see [`patches/README.md`](../patches/README.md)), so one patch can serve several intents and one intent can span several patches. On every bump, start here, not from the patches: an intent may need a different mechanism on the new upstream, may no longer be needed, or may have new gaps that the old patches do not cover.

Each change in the upstream tree carries a marker comment with its intent's id, `hermes-desktop-portable(<id>):`, so `git -C upstream grep -n 'hermes-desktop-portable(<id>)'` lists where an intent is implemented. Each patch's commit message ends with an `Intents:` line.

Every intent below lists:

- **Promise**: what users can rely on. It is checked in [Testing a package](build-github-actions.md#testing-a-package) and told to users in [`usage.md`](usage.md).
- **How**: the mechanisms in use today. Prefer an upstream switch (an environment variable set in `electron/entry.ts`) over a code change.
- **Revisit on bump**: what to look for in the new upstream before applying the patches.
- **Obsolete when**: the upstream change that would make the intent's code unnecessary.

## `portable-data`: nothing outside the unpacked folder

**Promise.** Settings, gateway tokens and logs live in `data\` next to `HermesPortable.exe`. Once the app has quit, nothing it created is left in `%APPDATA%`, `%LOCALAPPDATA%` or the registry, so deleting the folder uninstalls it. While it runs, showing notifications needs two entries outside the folder (below); they are removed on quit. Entries that Windows itself writes for any executable (`MuiCache`, Compatibility Assistant, per-app audio and notification settings) are out of scope.

**How.**

- `entry.ts` sets `HERMES_DESKTOP_USER_DATA_DIR` to `data\`, which upstream also uses for the Hermes home (`data\hermes-home`).
- `entry.ts` pins `HERMES_HOME` to `data\hermes-home`: an inherited `HERMES_HOME` takes precedence over `HERMES_DESKTOP_USER_DATA_DIR` in `resolveDesktopHermesHome` (`electron/data-paths.mjs`).
- `entry.ts` sets `HERMES_DESKTOP_SKIP_PROTOCOL_REGISTRATION=1`: no `HKCU\Software\Classes\hermes`.
- `terminal-ipc.ts` keeps these switches, and the pinned `HERMES_HOME`, out of the embedded terminal, so a Hermes the user runs there keeps its own home.
- `entry.ts` also applies `userData` itself before main is imported, because modules main imports read it as they load (for example the link-preview favicon cache in `link-metadata.ts`). It never asks Electron for the default folder: `app.getPath('userData')` creates `%APPDATA%\Hermes` when it is called.
- `portable-cleanup.ts`, on quit, removes what no switch redirects. Electron registers every unpackaged app that uses notifications (`windows_toast_activator.cc`): a Start Menu shortcut, `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Hermes Portable.lnk`, and the COM class it names, under `HKCU\Software\Classes\CLSID`. The app triggers it at startup, not at the first notification. `cua-driver` leaves files in `%LOCALAPPDATA%\cua-driver-pipe-locks`, `%LOCALAPPDATA%\cua-driver` and `%USERPROFILE%\.cua-driver`; only those that appeared during the run are removed. It also stops the driver, which otherwise keeps the folder in use for about ten minutes.
- `user-device/ipc.ts` gives agents `data\tmp` as this computer's temp folder, because their shells leave session files there. Files older than a week are removed at the next use.
- `main.ts` skips upstream's sandbox ACL repair, which would let every packaged app on the machine read `data\`.
- `desktop-uninstall.ts` hides the Uninstall section: it points to Installed apps in Windows Settings, where an unpacked folder is not listed.

**Known gaps.** A crash, a kill, a Windows shutdown or sign-out, and an in-app relaunch (upstream's GPU and sandbox fallbacks) skip the cleanup, because Electron emits no `will-quit` for them: the shortcut and the COM class stay until the next normal quit, and driver files from that run stay for good. Driver files also stay when another `cua-driver` (an installed Hermes has its own) is running at quit. Two copies of the package open at once share the shortcut, so the first to quit removes it for both. Connecting over SSH adds the host to `%USERPROFILE%\.ssh\known_hosts`, as `ssh` does. "Add to dictionary" adds the word to the Windows user dictionary. An interrupted plugin install can leave a folder in `%TEMP%`.

**Revisit on bump.** Anything new that writes to a fixed location before or regardless of `userData`: module-level `app.getPath(` calls in files main imports, `app.getPath(` calls for `appData`, `temp` or `home`, `mkdirSync` near startup, registry writes (`setAsDefaultProtocolClient`, `reg add`, `setLoginItemSettings`, jump lists). What Electron's `windows_toast_activator.cc` registers, at the pinned Electron version. What the pinned `cua-driver` writes: `git grep` its source for `LOCALAPPDATA`, `USERPROFILE` and `HOME`. Check how the Hermes home is resolved in `data-paths.mjs`.

**Obsolete when.** Upstream ships a portable mode that does all of the above.

## `remote-only`: never install, run or offer a local Hermes

**Promise.** The app only connects to Hermes gateways running elsewhere. It never downloads upstream's installer, never sets up Python, uv or Git, and never uses a Hermes already installed on the machine. The interface does not offer a local one: not on the setup screen, not on the connection-error screen, not in Settings → Gateways.

**How.**

- `entry.ts` sets `HERMES_DESKTOP_IGNORE_EXISTING=1`: backend resolution skips installed runtimes. It also drops `HERMES_DESKTOP_HERMES_ROOT` and `HERMES_DESKTOP_HERMES`, which are resolved before that switch is consulted.
- `main.ts`, `resolveHermesBackend()`: the light variant skips the published-launcher rung. Its discovery (`resolvePublishedLauncherInstall`, `discoverUserLauncherInstall` in `updater-process.ts`) runs `hermes --version` from `%LOCALAPPDATA%\hermes\bin` before the switch above is consulted, which would execute an official install's launcher (and its update check).
- `main.ts`, `ensureRuntime()`: the light variant refuses the first-launch bootstrap. This is the single entry point to `runBootstrap`. The refusal does not set `bootstrapFailure`: that latch is global, and setting it would make the remote primary fail too until the app restarts.
- `main.ts`, the gateway roster: "This device" is left out, so nothing dials a local backend in the background and the profile rail shows neither an unreachable local entry nor a switch to it.
- `main.ts` sends `light` with the setup-choice event and snapshot. `desktop-install-overlay.tsx` hides the local option, and `global.d.ts` types the flag.
- `src/lib/remote-only.ts` exports `REMOTE_ONLY`, which `scripts/build.sh` turns on through `VITE_HERMES_REMOTE_ONLY`. With it, the local gateway is left out of the connection-error screen (with **Repair**), the connection modes, the saved connections, the connection switcher and the sidebar's machines. The registry itself keeps its mandatory local entry; only the screens filter it.
- `disconnect-connection.ts`: removing the active gateway switches to another saved one, or restarts the window on the setup screen; upstream switches to the local one.
- `gateway-settings.tsx`: the connection form opens on **Remote gateway** where upstream would select the local mode, which is hidden here and would drop the gateway in use if saved.
- `use-gateway-boot.ts`: the three-minute startup timeout is paused while the setup screen waits for the user. Every first start goes through that screen here, and the timeout put a connection error over the form.

**Known gaps.** The Hermes Cloud machine list is served by a local Hermes, so it does not load here and says so; a Cloud machine can be added by its URL as a remote gateway. The **Local** kind still shows, disabled, in the Add connection form of upstream's classic layout.

Upstream's **Remote execution** (`electron/user-device/`) is kept as upstream ships it, on by default: a remote agent acting on this computer is not a local Hermes. It uses Git Bash where it finds it, including the `tools` folder of an official install; see `computer-use` for the driver.

**Revisit on bump.** Every caller of `runBootstrap` and `ensureRuntime`, and any new path that spawns a local backend or downloads `install.ps1` / `install.sh`. Any code that executes an installed `hermes` launcher (a `--version` probe, for example) before `HERMES_DESKTOP_IGNORE_EXISTING` is checked: the switch only stops a found runtime from being used. Whether the `light` variant still means "no runtime" (`isLightVariant()`, the install stamp's `payload`). Whether the failure latch (`latchedBootFailure()`) still exists. New local options in the renderer (setup, connection errors, Settings → Gateways).

**Obsolete when.** Upstream's light variant blocks local runtimes itself ([#135920](https://github.com/NousResearch/hermes-agent/issues/135920)).

## `computer-use`: what the desktop needs, the package brings or asks for

**Promise.** Leaving out the local Hermes does not silently break a desktop feature. A remote agent can use apps on this computer with the driver that comes in the package; what is not in the package (Git for Windows) is asked for by the app itself, and until it is there nothing that needs it is shown as available.

**How.**

- `scripts/build.sh` puts the `cua-driver` that upstream pins in `pm/lock.json` (checked against its SHA-256) in `resources\tools`, and fails the build when a native helper upstream treats as optional (window context, quick-entry key) is missing.
- `user-device/ipc.ts` looks for the driver there first, keeps its state and browser profiles in `data\cua-driver`, and turns off its telemetry and update check.
- `user-device/descriptor.ts` offers computer use only when Git Bash is there too: every driver call goes through it.
- `desktop-plugin-install.ts` asks for Git for Windows instead of showing `spawn git ENOENT`.

**Known gaps.** Git for Windows is not bundled: it would add about 60 MB compressed. The driver stores its screenshot size in `%USERPROFILE%\.cua-driver\config.json` whatever its settings say; see `portable-data`.

**Revisit on bump.** What upstream's bundled variant carries that the light one does not: `git grep -n 'bundledPayload(\|toolsDir\|hermesToolsDirs' -- apps/desktop/electron` and `default = True` packages in `pm/packages.py`. For each tool the desktop itself uses, check that it is in the package or that the app says it is missing. Check the layout of the driver's archive and the names of its `CUA_DRIVER_*` settings.

**Obsolete when.** Upstream ships the driver with the light variant.

## `identity`: clearly an unofficial build

**Promise.** The app is named "Hermes Portable", the executable is `HermesPortable.exe` (no spaces), Windows does not group its windows or notifications with an installed Hermes, and the About screen is headed "Hermes Portable", says it is an unofficial build not affiliated with Nous Research, and links to the upstream commit it was built from. Other upstream strings that say "Hermes Desktop" are kept: the package is a repack of Hermes Desktop.

**How.** `product-identity.cjs` names the light variant and its executable; `product-identity.test.ts` follows the name; `src/i18n/en.ts` heads About with the name (English only; other languages keep "Hermes"); `update-status.tsx` shows the notice; `about-settings.tsx` adds the heading and the notice to the redesigned About & Updates page, which does not use the version hero; `main.ts` sets the light variant's own AppUserModelID. About links its commit to the pinned upstream commit, because `scripts/build.sh` records that commit in the build stamp instead of the patched one.

**Known gaps.** The executable's file metadata (company, description) still names Nous Research, as Windows shows in the file's properties; it comes from upstream's executable-identity step. Other languages than English keep "Hermes" as the About heading.

**Revisit on bump.** How the product identity is derived (`product-identity.cjs`), and where About renders the version block.

**Obsolete when.** Never; this is the project's own identity.

## `update-source`: updates come from this project

**Promise.** The About screen's update card tells users to download new versions from this project's Releases.

**How.** `updater/external.ts` replaces the "managed by the package owner" message.

**Revisit on bump.** Whether the light variant on Windows still lacks a self-updater, and where the external-update message lives.

**Obsolete when.** Never, while this project publishes the package.

## Dropped intents

- `encrypted-tokens` (until v0.22.7): Windows defaulted to DPAPI-encrypted gateway tokens. From v0.23.0, upstream keeps saved gateways and sign-ins in a store shared with its Webapp (`electron/gateway-connections-store.ts`) that holds them unencrypted on purpose, so encrypting `connection.json` alone no longer protected anything. The package now matches upstream, and [`usage.md`](usage.md) says so.
