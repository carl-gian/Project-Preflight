# Changelog

What changed in each version of Preflight. The newest is at the top.

## [5.7.3] - 2026-12-31

### Added

- **JW Library Meeting**, a new choice on the start screen for congregations that don't use the EMEET and OBS setup.
  It starts Zoom, runs the Bluetooth and cable checks, then opens JW Library. No OBS or computer audio sharing.
- **Always use JW Library mode** (Settings → General) goes straight to it after Welcome.
- **JW Library shortcut** (Settings → General): Open shortcut folder, shows whether the shortcut is there, and how to
  make it.

### Changed

- **Everyone now sees the start screen** after Welcome: Regular Meeting or JW Library Meeting. Non-Zoom Meeting still
  needs AdminMode.

### Fixed

- When JW Library can't be opened, Preflight says so and offers Try again, instead of saying "All done".

## [5.7.2] - 2026-12-20

### Changed

- **Start Zoom Meeting waits for Zoom.** The button stays greyed out ("Zoom is getting ready...") until Zoom's home
  window has been open for 3 seconds, at most 60 seconds. Opening the link while Zoom was still starting is why the
  first try often failed.
- **The link is opened again, up to 3 times,** when no meeting window opens. Not while Zoom is already connecting.
- **Try again.** If it still fails, the Zoom screen shows Try again once. After that, you start the meeting yourself.

## [5.7.1] - 2026-12-16

### Added

- **Start the Zoom meeting from its link.** Turn on Settings → General → Start the Zoom meeting for me and paste the
  meeting's link. Zoom then opens together with Preflight. Start Zoom Meeting opens the link, presses "Join from Zoom
  Workplace app" in the browser if Zoom hasn't joined after 4 seconds, and goes on as soon as the meeting is open. If
  it isn't open 15 seconds later, you start it yourself as before.
- **Share computer audio button.** Preflight does Alt+S, Others, Computer audio and Share in Zoom, then shows Zoom Setup
  finished and moves on. It presses Share only when it sees that Computer audio is selected. Otherwise you share it
  yourself.
- **Always on top.** Preflight stays in front until setup is done. Zoom and the browser work behind it, and the mouse
  doesn't move. It steps back only when you have to do something in Zoom yourself, or in the EMEET camera step.

- **Settings → General → Text and logo search.** Preflight can read the text on Zoom's buttons when Windows can't name
  them. **Test Zoom search** and **Test click** show what it finds, without starting a meeting.

### Changed

- Stereo (high-fidelity) is no longer picked during sharing. Zoom uses the choice already set in its own window.

### Fixed

- Sharing stopped at Computer audio because Preflight pressed the small arrow on it instead of Computer audio itself.
- The lines between the steps on the left are drawn again.

## [5.6.4] - 2026-12-01

### Changed

- **EMEET virtual camera step.** Preflight clicks the V Cam button, waits 4.5 seconds for EMEET STUDIO to show it,
  then clicks Enable Virtual Camera. Two seconds later it moves on to the next step. The scroll after the clicks
  is gone.
- EMEET STUDIO is placed bottom-right, resting on the taskbar, while the virtual camera is turned on, so the
  clicks land on the right buttons.

## [5.6.3] - 2026-12-01

### Added

- **"Are you sure?" checks.** Answering Yes to a Zoom Setup or Equipment Check question now asks you to confirm
  first, with what to look for. "Have you started the meeting?" and "Have you shared computer audio?" can no longer
  be skipped past with a quick Yes. Go back keeps you on the same question.
- **Settings → Layout: Open this window.** Each app (OBS, Zoom, Meeting Media Manager) has a switch. Turn one off
  and Preflight won't open or arrange it, for example to open only OBS and Zoom. Its place on the layout is kept
  for when you turn it back on. Saved in `Layout.conf` as `Open=0` or `Open=1`.

### Fixed

- **Meeting Media Manager's yeartext display is no longer moved onto the main screen.** M3 (TLC Edition) starts
  hidden in the tray, so Preflight sometimes picked the media display instead of M3's own window. Preflight now
  brings M3's main window out of the tray and finds it by its title. If it can't find it, it leaves every M3 window
  where it is. The same applies to Try it now and Copy positions in Settings → Layout.

## [5.6.2] - 2026-11-03

### Added

- **Settings → General → Camera: Turn on the EMEET virtual camera.** Off unless you turn it on. When it's on, a step
  after the Equipment Check opens EMEET STUDIO and turns on its V Cam. You can also set where EMEET STUDIO is installed.

### Changed

- EMEET STUDIO is now controlled the way EMEET-OBS Bridge does it: the clicks are sent to the EMEET window in the
  background. The mouse pointer no longer moves by itself, and EMEET STUDIO isn't brought to the front.
- Plainer wording on the EMEET step.
- **New look for buttons.** Buttons, the Midweek / Weekend choice and labels have squared-off corners instead of
  round pill ends.
- **Icons.** Buttons and the Settings menu have clear line icons, drawn for Preflight, in place of text symbols
  like ✓ and ▶. The window layout presets show the shape they make. The Settings menu marks the open section with a
  coral bar.
- The app icon, the update screen and the installer artwork use a rounded square instead of a circle.

## [5.6.1] - 2026-11-02

### Added

- **Installer.** `PreflightSetup.exe` installs Preflight for the signed-in Windows user, with no administrator
  rights. It adds Preflight to the Start menu, can add a Desktop shortcut and start Preflight with Windows, and
  opens it when it finishes. Settings from an earlier copy are kept.
- **Uninstall** from Windows Settings → Apps. It asks before removing your settings, and keeps them unless you
  choose otherwise.
- Releases now include the installer, and `Publish-Release.ps1 -Publish` creates the GitHub release itself.

### Changed

- After an automatic update, Windows' list of installed apps shows the new version number.

## [5.6.0] - 2026-11-02

### Added

- **Automatic updates.** Preflight checks GitHub for a newer version each time it starts, before the welcome page.
  A new version downloads, is checked against its checksum and installs, then Preflight restarts on it.
  No internet, or a slow connection, never holds up the meeting.
- **Safe updates.** The new script is checked for errors before it's installed, the replaced files are backed up,
  and a version that can't open its window is rolled back by itself and not installed again.
- **Update screen** with progress, and **Skip for now**.
- **Settings → Updates**: version, last result, **Check now**, automatic updates on or off, and the GitHub
  repository updates come from.
- **New Settings window** with a side menu: General, Window layout, Updates and Advanced.
- **Window layout editor.** Drag windows on a copy of the screen to move them, and drag edges or corners to resize
  them. Windows snap to the screen edges, the middle and each other (hold Shift to place freely). Includes exact
  numbers, quick places, opening order, **Copy from open windows** and **Try it now**.
- **Preflight.exe**, a small launcher with its own icon. It replaces `Run-Preflight.vbs`.
- **Start Preflight when Windows starts**, a switch in Settings → General.
- `Publish-Release.ps1`, which builds a release package and its checksum.
- The version number in the top bar.

### Changed

- New look, following the Steward design: calmer dark colours, rounded buttons and switches, clearer contrast,
  and a visible focus ring for keyboard users.
- Wording is plainer and in sentence case, with no all-caps labels.
- **Cancel** in Settings now really discards window layout changes, and **Reset to defaults** waits for **Save**.

### Fixed

- **Save** in Settings failed every time before writing anything, because it called a function that didn't exist.

### Removed

- Unfinished layout buttons ("Auto-Align" and "Copy App Settings", both marked "coming soon") and the separate
  layout preview window. The new editor replaces them.

## [5.5] and earlier

Before this changelog. 5.5 added the EMEET integration.

[5.6.1]: https://github.com/carl-gian/Project-Preflight/releases/tag/v5.6.1
[5.6.0]: https://github.com/carl-gian/Project-Preflight/releases/tag/v5.6.0
