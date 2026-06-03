# FPS Monitor for Command Palette

A [PowerToys Command Palette](https://learn.microsoft.com/windows/powertoys/command-palette/) extension that displays the system frame rate in real time, with a live-updating line chart and a persistent dock bar.

## Features

- **Real-time FPS monitoring** — live frame rate via `DwmFlush()` (GPU pipeline completion), with current, average, min, max, 1% low, and frame time metrics
- **SVG line chart** — trend visualization rendered as an Adaptive Card with gradient fill, normalized to display refresh rate
- **Dock bar integration** — persistent toolbar widget showing current FPS at a glance

## Requirements

- Windows 10 20H1 (build 19041) or later
- [PowerToys](https://github.com/microsoft/PowerToys) with Command Palette enabled

## Install

### From Source

```powershell
# Clone
git clone https://github.com/Enthusjast/FPS-Monitor-for-CmdPal.git
cd FPS-Monitor-for-CmdPal

# Build & deploy (requires Visual Studio 2022 with .NET 9 and C# workloads)
dotnet build ExtensionFPSMonitor.sln -c Release -p:Platform=x64
```

Then use **Build > Deploy** in Visual Studio to register the MSIX package, and run `Reload` in Command Palette.

## Usage

| Entry | Description |
|-------|-------------|
| **FPS Monitor** | Open the full dashboard with chart and stats |
| **Dock band** | Shows live FPS in the Command Palette toolbar — click to open the full page |

## Project Structure

```
ExtensionFPSMonitor/
├── Program.cs                      # COM server entry point
├── ExtensionFPSMonitor.cs          # IExtension implementation
├── ExtensionFPSMonitorCommandsProvider.cs  # Commands + dock band
├── Pages/
│   └── FpsWidgetPage.cs            # Adaptive Card with SVG chart + live data
├── Services/
│   ├── ChartHelper.cs              # SVG line chart generation (XDocument)
│   ├── FpsDataManager.cs           # Chart data pipeline (1 Hz, normalizes to display Hz)
│   └── FpsMonitorService.cs        # DWM FPS detection (DwmFlush + QPC timing)
└── Assets/                         # App icons
```

## Tech Stack

| Component | Version |
|-----------|---------|
| .NET | 9.0 |
| Windows App SDK | 1.8 |
| Command Palette Extensions SDK | 0.9 |
| Shmuelie.WinRTServer | 2.1 |

## License

MIT © 2026 Enthusjast# FPS-Monitor-for-CmdPal
