# Audio-Video Preflight

A step-by-step checklist for the Kingdom Hall AV laptop. Before each meeting it walks the operator through the
cables and Zoom, checks the hardware by itself, then opens OBS, Zoom and Meeting Media Manager and puts every window
in its place.

Built for one sound desk, so anyone can set up a meeting the same way every time.

## What it does

1. **Checks for updates.** If a newer version is on GitHub, it installs it and restarts. This takes a few seconds.
2. **Welcome.** A short overview of the steps.
3. **Zoom.** Start or join the meeting, and share the computer audio. "Show me how" plays a short video.
   If you turn them on in Settings, Preflight starts the meeting and shares the computer audio itself. See
   [Zoom automation](#zoom-automation).
4. **Equipment Check.** One question per cable, each with a photo of how it should look.
5. **Detection.** Charger, internet, HDMI display, camera and USB audio are checked automatically. Anything
   missing says what to do.
6. **Launch.** Choose Midweek or Weekend. OBS, Zoom and Meeting Media Manager open in order and move to their
   saved positions.

A Non-Zoom flow (for meetings that don't need Zoom) opens Meeting Media Manager or JW Library only.

`Ctrl+Shift+S` closes Preflight at any time without launching anything.

## Install on a laptop

1. Open the [latest release](https://github.com/carl-gian/Project-Preflight/releases/latest) and download
   **PreflightSetup.exe**.
2. Run it. Windows may say it "protected your PC", because the installer isn't signed. Choose **More info**, then
   **Run anyway**.
3. Pick the options you want:
   - **Desktop shortcut**
   - **Start Preflight when Windows starts**, so it opens as soon as someone signs in
4. Leave **Open Preflight now** ticked and choose **Finish**. The first start asks a few questions about this laptop;
   you can change them later in **Settings**.

The installer doesn't need administrator rights. It installs for the signed-in Windows user, in
`%LOCALAPPDATA%\Programs\Audio-Video Preflight`, and adds Preflight to the Start menu.

Requirements: Windows 10 or 11, with the built-in Windows PowerShell 5.1. Nothing else to install.

### Already have Preflight in a folder?

Run the installer anyway. Your settings and window layout are kept, because they live in Documents, not in the
program folder. Afterwards you can delete the old folder, and the old `Run-Preflight.vbs` shortcut if you had one.

### Uninstall

**Settings → Apps → Installed apps → Audio-Video Preflight → Uninstall**. It asks whether to keep your settings;
the answer is No unless you choose Yes.

### Without the installer

Download **Preflight.zip** from the same release, unzip it into a folder you can write to, and run
**Preflight.exe**. Keep `Preflight.exe`, `Preflight.ps1` and the `media` folder together.

## Updates

Preflight checks this repository's latest release each time it starts, before the welcome page.

- A newer version downloads, is checked against its checksum, and installs. Preflight then restarts on it.
- No internet, or GitHub is slow? It starts the current version after a few seconds. The meeting never waits.
- **Skip for now** on the update screen skips it for today.
- Only the files in the release are replaced. Your settings are never touched.
- The files that were replaced are kept in `%LOCALAPPDATA%\AV-Preflight\update\previous`. If a new version can't
  open its window, Preflight puts the previous one back by itself and won't install that version again.
- **Settings → Updates** shows the version, the last result and a **Check now** button. Automatic checks can be
  turned off there.

## Settings

Open **Settings** from the top bar.

| Section | What's in it |
|---|---|
| General | Congregation name, start with Windows, the EMEET virtual camera (off unless you turn it on), Zoom host, Zoom automation (see below; each switch off unless you turn it on), separate OBS scenes for Midweek and Weekend |
| Window layout | Where OBS, Zoom and Meeting Media Manager open, the order they open in, and the wait between them |
| Updates | Version, Check now, automatic updates, and which GitHub repository updates come from |
| Advanced | Device names and IDs. Rarely needed |

### Window layout

A small copy of the 1920 × 1080 screen, like the PowerToys FancyZones editor.

- Drag a window to move it. Drag an edge or a corner to resize it.
- Windows snap to the screen edges, the middle of the screen and each other. A coral line shows the snap.
  Hold **Shift** to place a window freely.
- The panel on the right has exact numbers, quick places (Left half, Right half, Centre, Full screen), the opening
  order and the wait after opening.
- **Copy from open windows** reads where the apps are on screen right now.
- **Try it now** moves the open apps to the layout for 6 seconds, without saving.

### Zoom automation

Three switches in **Settings → General**, each off unless you turn it on:

| Switch | What it does |
|---|---|
| Start the Zoom meeting for me | When this laptop hosts: opens Zoom, keeps its window in a fixed place, presses **New meeting** and waits for the meeting window |
| Share the computer audio for me | In the meeting: **Share → Advanced → Computer audio → small arrow → Stereo (high-fidelity) → Share**, then checks that Zoom really is sharing. Newer Zoom calls the Advanced tab **Other**; either is accepted |
| Text and logo search | Lets Preflight find a button by reading its text, or by matching its logo, when Windows can't name it. A little slower |

**Preflight never covers Zoom while it works.** It stops staying on top and moves into the free space beside
Zoom's windows (at 1080p, the strip to the right of Zoom), then goes back to full screen when it's done.

**Finding a button**, in this order. The log says which one worked.

1. Its name, through Windows UI Automation.
2. Its text, read by Windows' own OCR. Nothing to install. Skipped if Windows has no English OCR language.
3. Its logo, compared with the small pictures in `media/zoom-icons/` (see the README there). Small differences in
   size and colour are allowed; it has to reach a minimum score (`ZoomLogoMinScore`, 0.85).
4. A fixed position from `Preflight.conf` (`ZoomPoints`, measured from the top-left of the window at 100%
   scaling). The defaults were measured on the hall laptop at 1080p. A fixed position is only used for clicking,
   never as proof that a button is on screen.

To open the share window, Preflight brings Zoom's meeting window to the front and presses **Alt+S**. Only if that
doesn't open it does it look for the Share button. **New meeting** is clicked on its orange icon, not on its words.

Sharing follows the laptop's own recording: **Other**, **Computer audio**, the small arrow, **Stereo (high-fidelity)**,
**Share**. Zoom doesn't name most of these, so each click is checked by what it changes: the list on the left
switches to the Other tiles; the panel on the right turns into the speaker preview; the Mono / Stereo menu opens,
then closes; the share window goes away.

If a button could be in more than one place, it counts as not found. Preflight never guesses. Pictures of Zoom are
taken even while it's covered, and positions are corrected for 100%, 125% and 150% display scaling.

**Clicking**: first the button's own action, through UI Automation, which doesn't use the mouse. If that certainly
did nothing, a real click: the cursor moves to the button, clicks, and goes back where it was. It only clicks when
the spot really shows Zoom, never Preflight or another window. Preflight never tries a second way when the first
might have worked, so New meeting and the final Share are never pressed twice.

**If anything fails**, Preflight stops, says which step failed, and goes back to the usual questions with their
"Are you sure?" pop-ups. A question is skipped only when Preflight has seen that step done.

**Testing it** (Settings → General, under the switches):

- **Test Zoom search** clicks nothing. It lists each button found on Zoom's windows right now, how it was found,
  where, and the logo score. It saves the pictures it used to `Documents\Preflight Settings\Zoom search test\`.
  **They may show names or meeting details**: delete them when you're done.
- **Test click** asks first, then opens and closes the small menu beside **New meeting** on Zoom's home
  screen, and says which click method worked. It doesn't start a meeting or share anything.

### Where things are kept

| What | Where |
|---|---|
| Settings | `Documents\Preflight Settings\Preflight.conf` |
| Window layout | `Documents\Preflight Settings\Layout.conf` |
| Log | `%LOCALAPPDATA%\AV-Preflight\preflight.log` |
| Launcher log | `launcher.log`, next to `Preflight.exe` |

Both settings files are plain text and can be edited in Notepad.

## Releasing a new version

You need [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) (`pwsh`),
and NSIS for the installer (`brew install makensis` on a Mac).

1. Raise the version near the top of `Preflight.ps1`:
   ```powershell
   $Script:AppVersion = [version]"5.6.2"
   ```
2. Add a `## [5.6.2] - date` section to [CHANGELOG.md](CHANGELOG.md). It becomes the release notes.
3. Commit and push.
4. Build and publish:
   ```bash
   pwsh ./Publish-Release.ps1 -Publish
   ```
   This checks the script for errors, builds `Preflight.zip`, its checksum and `PreflightSetup.exe` in `dist/`, and
   creates the GitHub release tagged `v5.6.2` with all three attached. It signs in with the GitHub account git
   already uses (or `GH_TOKEN`). Without `-Publish` it only builds.

Every laptop installs it the next time Preflight starts.

## Building the launcher

`Preflight.exe` only starts `Preflight.ps1` from its own folder, without a console window. Updates never need a new
build of it. To rebuild it (needs [Go](https://go.dev)):

```bash
cd launcher
go run ./tools/makeicon -png icon.png      # redraws the icon
go-winres simply --icon icon.png --manifest gui --arch amd64 \
  --product-name "Audio-Video Preflight" --file-description "Audio-Video Preflight launcher" \
  --product-version 5.6.0.0 --file-version 5.6.0.0 --original-filename Preflight.exe
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-H=windowsgui -s -w" -o ../Preflight.exe .
```

## What's in this repository

| Path | What it is |
|---|---|
| `Preflight.ps1` | The app: screens, checks, launch sequence, settings and updater |
| `Preflight.exe` | The launcher |
| `media/` | Photos, videos and icons the checklist shows. `media/zoom-icons/` holds the logos Zoom automation looks for |
| `launcher/` | Source for `Preflight.exe` and its icon |
| `installer/` | The NSIS script and artwork for `PreflightSetup.exe` |
| `Publish-Release.ps1` | Builds the release files and publishes them |
| `Run-Preflight.vbs` | The old launcher. Still works; `Preflight.exe` replaces it |

## Design

The look follows **Steward**, the shared design for these tools:
[kingdom-project-design](https://github.com/SymboBingo12/kingdom-project-design). Its colours, buttons, switches and
wording rules are used throughout, except that buttons have squared-off corners rather than pill ends. The app
icon, the update screen, the installer artwork and the button icons are original. The icons are line drawings on a
24 × 24 grid, kept as `Ico…` geometries at the top of the window markup in `Preflight.ps1`; a button shows one when
its `Tag` is set, for example `Tag="{StaticResource IcoCheck}"`.

To redraw the installer artwork:

```bash
cd launcher
go run ./tools/makeicon -png icon.png -ico ../installer/preflight.ico -wizard ../installer/wizard.bmp -header ../installer/header.bmp
```

## Independent

This project is not affiliated with, endorsed by, or connected to Jehovah's Witnesses, JW.ORG, JW Library or the
Watch Tower Bible and Tract Society. No logos, icons, names or font files of theirs are used in the app's branding.
All artwork is original. JW Library is named only as a program Preflight can open.
