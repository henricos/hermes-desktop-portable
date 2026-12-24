# Using the package

## Where your data lives

Everything the app keeps (settings, gateway tokens, logs) lives in a `data` folder next to `HermesPortable.exe`. To uninstall, quit the app and delete the unpacked folder. If agents used your computer, wait about half a minute after quitting: their last shell may still hold the folder.

While it runs, the app needs a few things outside that folder, and removes them when it quits:

- To show notifications, Windows requires a Start Menu shortcut (**Hermes Portable**) and a registry entry under `HKCU\Software\Classes\CLSID`.
- When an agent uses apps on your computer, the driver writes small files to `%LOCALAPPDATA%\cua-driver`, `%LOCALAPPDATA%\cua-driver-pipe-locks` and `%USERPROFILE%\.cua-driver`.

If the app ends any other way (Windows shuts down or you sign out with it open, a crash, Task Manager), they stay. Starting and quitting it once more removes the shortcut and the registry entry; delete the driver's files by hand. Do this before you delete the package.

Three things you ask for yourself stay: a gateway you connect to over SSH is added to `%USERPROFILE%\.ssh\known_hosts`, **Add to dictionary** adds the word to the Windows dictionary, and files you save or agents create stay where they were put.

Windows itself remembers every program you run (for example in the `MuiCache` and Compatibility Assistant registry keys, or per-app audio settings). Those entries hold the executable's path, not your settings or tokens, and are not the app's to remove.

As in upstream Hermes Desktop, gateway tokens and sign-ins are stored in `data` without encryption, so a copy of the folder carries them too. Keep that in mind before copying or sharing it.

## Upgrading

Unpack each new version to a new folder and connect to your gateways again. Carrying a `data` folder over from an earlier version is not supported: upstream changes how it stores data between releases (v0.23.0, for example, moved saved gateways to a new store), and this project does not test those migrations. Moving `data` into the new folder may work, but if anything misbehaves, start again from a fresh folder.

Do not keep two unpacked copies open at once: they share the shortcut Windows needs for notifications, and the first one to quit takes it away from the other.

## Gateways

Your Hermes must expose its gateway to this machine, for example over your LAN, a VPN or Tailscale; see the upstream [documentation](https://hermes-agent.nousresearch.com/docs/) for gateway setup. You can add or change gateways later under **Settings → Gateways**.

Run the same Hermes version on the server as the package was built from: `v1.0.4-r1` needs Hermes `v1.0.4` (the **Built from** badge in the README shows the current one). Upgrade the server whenever you upgrade the package. The desktop and the gateway speak a protocol that changes between releases, and a mismatch fails on ordinary use, for example every prompt failing with `invalid params for prompt.submit: ... Extra inputs are not permitted` and a hint to run `hermes update`.

As in upstream Hermes Desktop, the app tells the gateway you connect to how long you have been idle and which sessions you are viewing, so the gateway can hold back notifications while you are at the screen. This goes only to your own gateway.

## No local install

The package cannot install Hermes on your machine, and it never runs a Hermes that is already installed there, such as one from the official installer. Upstream's options for a local Hermes are left out: the setup screen only offers **Connect to existing Hermes**, and there is no local gateway to switch to. If you remove your last gateway, the app goes back to the setup screen.

The list of your **Hermes Cloud** machines needs a local Hermes, so it does not load here. Add a Cloud machine by its URL, as a remote gateway.

## Remote execution on your computer

As in upstream Hermes Desktop, from v1.0 the agents you connect to can run commands, edit files and use apps on the computer the app runs on, with your Windows user's permissions. It is **on by default for every agent**. The app itself does not ask before each command: your gateway's command approvals (`approvals.mode`) decide. To turn it off, open the agent's settings and switch off **Remote execution**.

What it needs on your computer:

- **Commands and file edits** need [Git for Windows](https://git-scm.com/download/win), which is not in the package. Without it the agent is told it cannot run commands there, and the agent's settings show a notice asking you to install it. Restart the app afterwards.
- **Using apps** (screenshots, clicks, typing) needs Git for Windows too. The driver it uses, [cua-driver](https://github.com/trycua/cua), comes in the package, with its telemetry and update check turned off. Windows may show a SmartScreen prompt the first time it runs.

What an agent does on your computer is outside the `data` folder, so deleting the package does not undo it.

## What works differently from an installed Hermes Desktop

- **`hermes://` links** ("Add to Hermes" buttons on web sites, for example) do not open this app, because it does not register itself for them in Windows. Add the server, skill or plugin from inside the app instead. Sign-ins do not depend on these links.
- **Installing a plugin from a Git repository**, and Git views of folders on this computer, need Git for Windows.
- **Updating your server from the app**: the app can offer to update the Hermes it is connected to. Wait until this project has a package for the new version, because the app cannot follow on its own and the two must match.
