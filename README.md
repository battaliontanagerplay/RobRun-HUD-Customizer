# RobRun‑HUD‑Customizer

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0891b2?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-2563eb?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0f766e?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-7c3aed?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

RobRun‑HUD‑Customizer is a lightweight, cross‑platform tool that lets users modify and extend the Heads‑Up Display (HUD) of **RobRun**, a popular racing simulator. The project is written in C# with .NET 6, leverages the open‑source **RobRun SDK**, and provides a graphical interface that is both intuitive for newcomers and flexible for experienced modders. With this repository you can:

* Replace the default HUD with a custom design
* Add new data panels (e.g., lap time, engine temperature, telemetry)
* Re‑arrange or hide existing widgets
* Persist configuration across sessions
* Export and import HUD layouts for sharing

The goal of the project is to empower the community to create a personalized racing experience while keeping the core game stable and free from any unauthorized modifications.

---

## Overview

RobRun‑HUD‑Customizer is built around a simple architecture:

1. **Core Engine** – A .NET 6 console host that injects a managed DLL into the running game process. It reads the game's memory structures via the RobRun SDK, updates the HUD elements, and handles configuration persistence.
2. **User Interface** – A WPF application that offers drag‑and‑drop placement, color picking, font selection, and real‑time preview. The UI communicates with the core engine through a lightweight JSON‑based IPC protocol.
3. **Plugin System** – A flexible plugin API that allows third‑party developers to add custom widgets, data sources, or even new rendering pipelines. Plugins are discovered at runtime from a designated `Plugins` folder.
4. **Documentation & Sample Themes** – A set of example HUD layouts and a developer guide that walk through creating new widgets, publishing themes, and contributing to the project.

Because the tool works entirely through the provided SDK, it respects the game’s integrity and avoids any form of reverse engineering or tampering with protected code. All changes are made through the public interfaces of the SDK, ensuring compatibility with future game releases.

---

## Key Features

- **Full HUD Replacement** – Swap the default overlay for a completely new design without modifying any game binaries.
- **Custom Widget Creation** – Build your own widgets using XAML or code‑behind, bind them to any data exposed by the SDK, and drop them onto the canvas.
- **Dynamic Layouts** – Drag, drop, resize, and lock widgets. Save the layout as a JSON file and load it back at any time.
- **Real‑Time Preview** – See how your HUD will look in the game while you edit it. Live updates happen on every frame.
- **Theme Support** – Create themes that change colors, fonts, and icons globally. Export/import themes for sharing.
- **Configuration Management** – Settings are stored in a `config.json` file located in the user’s AppData folder. The tool automatically backs up the previous configuration.
- **Cross‑Platform** – Works on Windows 10/11 and Linux distributions that support .NET 6. The UI is rendered with SkiaSharp for consistent performance.
- **Plugin API** – Extend the tool with your own data sources, rendering engines, or even a new UI theme engine.
- **Logging & Diagnostics** – A built‑in logger writes detailed diagnostic information to a rotating log file. Helpful for troubleshooting.
- **Performance Optimized** – The rendering loop is capped at 60 fps and uses double buffering to avoid tearing.

---

## Configuration

Configuration is handled through two primary files:

| File | Purpose | Location |
|------|---------|----------|
| `config.json` | Stores user preferences: window size, theme path, widget order, and plugin settings. | `%APPDATA%\RobRunHUDCustomizer\config.json` (Windows) or `~/.config/RobRunHUDCustomizer/config.json` (Linux) |
| `theme.json` | Defines colors, fonts, and icon sets for a theme. | Inside a theme package folder or the default themes directory. |

### Sample `config.json`

```json
{
 "window": {
    "width": 1024,
    "height": 768,
    "isMaximized": false
 },
 "theme": "Classic",
 "widgets": [
    {
      "id": "lapTime",
      "type": "TextWidget",
      "position": { "x": 10, "y": 10 },
      "size": { "width": 200, "height": 50 },
      "properties": { "fontSize": 24, "color": "#FFFFFF" }
    },
    {
      "id": "engineTemp",
      "type": "GaugeWidget",
      "position": { "x": 220, "y": 10 },
      "size": { "width": 150, "height": 150 },
      "properties": { "min": 0, "max": 120, "unit": "°C" }
    }
 ],
 "plugins": [
    { "name": "WeatherWidget", "enabled": true }
 ]
}
```

### Theme Directory Structure

```
Themes/
├── Classic/
│ ├── theme.json
│ └── icons/
│ ├── lap.png
│ └── temp.png
└── Neon/
    ├── theme.json
    └── icons/
        ├── lap.png
        └── temp.png
```

`theme.json` contains a flat key/value mapping of style tokens used across widgets.

---

## Usage Steps

1. **Prerequisites**
 * RobRun 2.0 or newer installed.
 * .NET 6 SDK or runtime installed for the host.
 * RobRun SDK package (available via NuGet or the official website).

2. **Install the Customizer**
 * Clone the repository:
     ```bash
     git clone https://github.com/YourOrg/RobRun-HUD-Customizer.git
     ```
 * Build the solution:
     ```bash
     dotnet build --configuration Release
     ```
 * The output binaries will appear in `./src/RobRunHUDCustomizer/bin/Release/net6.0`.

3. **Launch the Application**
 * Run `RobRunHUDCustomizer.exe` (Windows) or `RobRunHUDCustomizer` (Linux).
 * On first launch the tool will create the configuration directory and copy default themes.

4. **Connect to the Game**
 * Start RobRun.
 * In the Customizer, click **Attach**. The tool will enumerate running processes and inject the HUD DLL.

5. **Design Your HUD**
 * Drag widgets from the **Palette** onto the **Canvas**.
 * Use the **Properties** panel to adjust font, color, size, and data bindings.
 * Right‑click a widget for additional actions (duplicate, delete, lock).

6. **Preview**
 * Press **Preview** to launch a sandboxed instance of RobRun with the current layout.
 * Changes are pushed live; you can tweak while the game runs.

7. **Export / Import**
 * **Export**: Click **Export** → choose a destination. The tool will write a ZIP containing the layout JSON and any custom assets.
 * **Import**: Click **Import** → select a previously exported ZIP. The layout will replace the current one.

8. **Save**
 * All changes are automatically saved to `config.json`.
 * For safety, the tool keeps a backup (`config.bak.json`) whenever a new configuration is written.

9. **Exit**
 * Click **Detach** before closing the game to avoid leaving stray DLLs.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| HUD does not appear after attaching | DLL injection failed | Ensure the game is running with the same user privileges. Try running the Customizer as Administrator. |
| Widgets flicker or lag | Rendering loop overloaded | Reduce the number of widgets or disable heavy effects. Increase the frame limit in `config.json`. |
| Configuration file corrupt | Manual edit error | Restore from `config.bak.json`. Use a JSON validator. |
| Plugin fails to load | Missing dependencies | Verify the plugin targets .NET 6 and includes all required DLLs in its folder. |
| Color picker shows wrong palette | Theme missing tokens | Ensure the theme’s `theme.json` contains all referenced tokens. |
| Game crashes after detaching | DLL not unloaded | Use the **Detach** button; avoid closing the game abruptly. |
| Text widgets display garbled characters | Font not available | Install the required font or use a fallback in the theme. |

If the problem persists, consult the log file located at `%APPDATA%\RobRunHUDCustomizer\logs\app.log`. The log contains timestamps, error codes, and stack traces that help identify the root cause.

---
