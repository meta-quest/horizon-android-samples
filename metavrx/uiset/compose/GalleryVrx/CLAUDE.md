# GalleryVrx

A Jetpack Compose catalog for the **Meta VR UI Set**. Browse and search the component families,
switch between light and dark themes, and use Theme Lab to inspect density, color, and local
component customization.

## Build path
Standard Android — a normal Jetpack Compose app running as a 2D panel on Meta Horizon OS.
No Unity, Unreal, or Spatial SDK needed.

## SDK
**Meta VR UI Set** — Jetpack Compose. Declared in `gradle/libs.versions.toml`:
- `com.meta.metavrx:metavrx-bom`
- `com.meta.metavrx.uiset:uiset-compose-compat`

The BOM selects the validated UI Set version.

## What it highlights
- Buttons, cards, navigation, selection controls, sliders, dialogs, dropdowns, and text input
- `UiSetTheme` with standard and compact density plus light and dark color schemes
- Local component overrides, the semantic type scale, and the `Icons.Regular` collection
- A working gallery shell built from UI Set components, including `SideNavItem` and `SearchBar`

## Build & run
```bash
./gradlew assembleDebug    # build
./gradlew installDebug     # build and install to a connected device
```
Or open the project in Android Studio, let it sync, and press Run.

## Where things live
- `app/src/main/java/com/example/metavrx/uiset/gallery/` — navigation, screens, and theme controls
- `README.md` — component and theme coverage

## Meta VR AI tooling

The authoritative SDK documentation and agent skills come from the **Meta VR CLI**.
Use `npx -y metavr@latest init` to configure SDK documentation, skills, and the MCP server for your agent.

Command reference:

```sh
npx -y metavr@latest --markdown-help
```

Public docs: https://developers.meta.com/vr/documentation/

Native CLI installation (macOS / Linux):

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Native CLI installation (Windows PowerShell):

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js; invoking it through `npx` requires Node.js. `metavr init` sets up global agent configuration; it does not rewrite checked-in project MCP files.
