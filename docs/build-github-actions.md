# Building on GitHub Actions

The workflow `.github/workflows/build-windows.yml` builds the ZIP on a clean `windows-latest` runner by running `scripts/build.sh`. It is written to run in a fork as well, so you can build a package without installing anything on your machine.

## In your fork

1. Fork the repository. In the fork's **Actions** tab, click **I understand my workflows, go ahead and enable them**.
2. Run the workflow, from the Actions tab (**build-windows** → **Run workflow**) or with `gh`, naming your fork explicitly (a clone of a fork defaults to the original repository):

   ```bash
   gh workflow run build-windows.yml -R <you>/hermes-desktop-portable
   gh run list -w build-windows.yml -R <you>/hermes-desktop-portable -L 1   # get the run ID
   gh run watch <run-id> -R <you>/hermes-desktop-portable
   gh run download <run-id> -R <you>/hermes-desktop-portable -D dist
   ```

3. The artifact is named `HermesPortable-<version>-win-x64` and holds the package, `HermesPortable-<upstream tag>-dev.zip`, and a `SHA256SUMS.txt`. Downloaded from the web page it arrives as a ZIP containing that ZIP; unpack the outer one first. A release instead attaches `HermesPortable-<version>.zip` itself, for example `HermesPortable-v1.0.4-r1.zip`.

Pushes to `main` and pull requests also build it. Artifacts are kept for 30 days and versioned `<upstream tag>-dev.<commit>`, for example `v1.0.4-dev.1a2b3c4`, where the commit is this repository's (for a pull request, GitHub's merge commit). That version only names the artifact; it is not a tag. Pull requests from forks run with a read-only token, and a first-time contributor's run waits for approval.

If you publish releases from your fork, also change:

- the README's badges and links, which point to `henricos/hermes-desktop-portable`;
- the URL in patch `0003`, which the app shows in its update notice. Change it through [Updating upstream](updating-upstream.md#change-or-add-a-patch), never by editing the `.patch` file.

## Releases

Maintainer only. An AI agent proposes the tag and waits for approval (see `AGENTS.md`).

Versions are `v<upstream tag>-r<revision>`: `v1.0.4` is `UPSTREAM_TAG` in `upstream.lock`, and `-r1`, `-r2`, ... count this project's own revisions on that upstream, restarting at `-r1` after every bump.

1. Tag a commit that is already on `main` and whose build is green, and push the tag:

   ```bash
   git tag v1.0.4-r1 && git push origin v1.0.4-r1
   ```

   The workflow builds the ZIP and creates a **draft** release with the ZIP, a `SHA256SUMS.txt` and notes naming the upstream tag and commit. If the tag does not match `upstream.lock`, the build fails and no release is created; delete the tag (`git push origin :refs/tags/<tag>` and `git tag -d <tag>`) and tag again.
2. Download the ZIP from the draft and test it (below).
3. Publish: `gh release edit v1.0.4-r1 --draft=false`.

## Testing a package

On a Windows machine with no Hermes Agent installed and no `HERMES_HOME` variable:

1. Before the first launch, note what is in `%APPDATA%`, `%LOCALAPPDATA%`, `%USERPROFILE%`, `%APPDATA%\Microsoft\Windows\Start Menu\Programs` and `HKCU\Software\Classes\CLSID`.
2. Unpack the ZIP, run `HermesPortable.exe`, connect to a gateway, use the app, and quit it: close its window and wait until `Get-Process HermesPortable` shows nothing.
3. Check, per [intent](intents.md):
   - `remote-only`: the setup screen offers only **Connect to existing Hermes**, and after connecting the gateway list shows no "This device · unreachable" entry.
   - `remote-only`: leave the setup screen open for four minutes: no connection error covers it, and connecting still works.
   - `remote-only`: with the gateway stopped, the connection-error screen offers no **Use local gateway** or **Repair**; **Settings → Gateways** shows no local mode or "This device". Removing the only gateway brings back the setup screen, where waiting four minutes again shows no error and connecting works. With two gateways saved, removing the one in use switches to the other, and **Settings → Gateways** then has **Remote gateway** selected.
   - `remote-only`: `data\hermes-home\logs\desktop.log` has no `[bootstrap]` line other than `REFUSING installer on the light (remote-only) variant`.
   - `remote-only`: no local runtime: no `hermes-agent` checkout, venv, Python, uv or Git.
   - `remote-only`: on a machine that also has the official Hermes installed, `desktop.log` has no `published launcher` line, and the official install's files under `%LOCALAPPDATA%\hermes` are unchanged after running the app.
   - `computer-use`: without Git for Windows, the agent's settings show the notice asking for it, and not **Computer use available**; installing a plugin from a Git URL asks for Git too. With it, they show **Computer use available**; asked to run `hostname` on your computer, the agent returns this computer's name, and asked to take a screenshot of it, it does. Switched off, it refuses.
   - `portable-data`: in the embedded terminal, `echo $env:HERMES_HOME` is empty (or the value you had before).
   - Notifications: with the window minimized, a finished answer shows a Windows notification named Hermes Portable, and clicking it opens the app. Check it again on the second start.
   - `identity`, `update-source`: the About screen shows the unofficial-build notice, and its update card points to this project's releases.
   - `portable-data`: everything the app wrote is under `data\` in the unpacked folder.
   - `portable-data`: after quitting, also once after the agent took a screenshot, nothing new in the places from step 1: no `Hermes*` or `cua-driver*` folder, no **Hermes Portable** shortcut, no new `CLSID` key. No `cua-driver.exe` is running, and within a minute the folder can be deleted.
   - `portable-data`: no `HKCU\Software\Classes\hermes` registry key. **Settings** shows no Uninstall section.
   - `portable-data`: in a folder you cannot write to (under `Program Files`, not as administrator), the app says so and closes.
   - `portable-data`: after deleting the folder and unpacking a new one, the app opens on the setup screen with no saved gateway. (The system browser may still remember an OIDC sign-in; that is the browser's, not the app's.)
