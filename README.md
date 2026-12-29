# Viewport

Save devices, review a destination and open a VNC or RDP viewer. On Android,
install a compatible viewer for direct connections. The viewer handles passwords,
certificate prompts and disconnection. Closing the Viewport confirmation cancels
the handoff.

For an in-app session on Android, choose **Add web connection** and select a
saved host with a noVNC gateway on port 6080. A plain VNC server alone cannot
serve the embedded viewer. Use **Disconnect** to close the web session.

Bundle ID `com.tcs.viewport`. The 0.1.3 candidate targets Linux, Windows and
Android by default. macOS is opt-in. A manual build without a tag produces
artifacts only.

Viewport is a Forge thin shell: the `viewport` crate only boots the bundle
(`forge::start("com.tcs.viewport")`), and every screen, model and chain is
JSON content served by the Forge hub (`Schemas`), read through `nosql_orm`.

## The host helper

`host/forge-vnc-control.sh` is the typed control channel between the app and
the machine that owns the compositor and the VNC server. The app sends one
verb and validated arguments; the helper talks to Hyprland (`hyprctl`) and
wayvnc (`wayvncctl`) and prints JSON. It reads and prints no credential. See
[`host/README.md`](host/README.md) for the verb table.

## Packaging

`packaging/` carries the per-platform assets: the desktop entry, icons
(`.png`, `.svg`, `.ico`, `.icns`), the Linux/macOS launcher and the Android
resources. Launcher icons live with the app, never inside the engine.
