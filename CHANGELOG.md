# Changelog

All notable changes to Viewport are documented here.

## [Unreleased]

### 0.1.3 candidate

- Keep forms open during unchanged background schema polls.

- Refresh saved devices immediately after create, edit and delete with the updated hub workflows.
- Include VNC and RDP review and viewer handoff in Android builds without enabling SSH.
- Use the verified shared Linux installer configuration and RPM preview version handling.
- Default to Linux, Windows and Android. macOS is opt-in during the hosted runner transition.

## [0.1.2]

- Review VNC and RDP destinations on Android and open an installed viewer.
  Tested with AVNC and Microsoft Windows App. The viewer manages credentials,
  certificate prompts and disconnect. Linux continues to use TigerVNC and Remmina.
- Restore offline Android icons and use the configured release hub.
- Direct viewer launch is available on Android and Linux only.

## [0.1.1]

- Linux desktop users can review and open VNC and RDP connections with
  TigerVNC and Remmina. Install the appropriate viewer first.
- Save, edit, reconnect and delete direct profiles. Sign in through the viewer.
- Existing noVNC gateway connections remain separate. Native direct launch
  is limited to Linux desktop builds and requires the updated hub definitions.

## [0.1.0]

### Added
- Viewport Forge thin shell (`com.tcs.viewport`): remote-desktop screens are
  JSON content served by the Forge hub.
- Typed host control helper `host/forge-vnc-control.sh` (Hyprland `hyprctl`,
  wayvnc `wayvncctl`; JSON output, no credential read or printed).
- Packaging assets: desktop entry, icons, Linux/macOS launcher, Android
  resources.
- Release pipeline: `.github/workflows/release.yml` calls forge-ci
  `app-release.yml@v1.19`; engine refs pinned in `ci/pinned-refs.env`.
