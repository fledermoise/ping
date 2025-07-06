# Ping (network latency tracker for Windows)

A lightweight Windows system tray application that continuously monitors network latency to a specified host. The application displays real-time ping values in the system tray icon with color-coded indicators and provides a visual chart for tracking ping history.

## Features:
### System Tray Integration:
![System tray icon showing ping status](res/tray_icon.png "Ping application tray icon")
- Displays current ping values directly in the Windows system tray (e.g., 12ms as shown)
- Color-coded indication: Green (good), yellow (moderate), and red (high latency)

### Chart Window:
![Chart window showing ping history graph](res/screenshot.png "Ping history chart")
- Visual graph of ping history over time
- Open it by right-clicking the icon and selecting "Show chart" or simply double-clicking the icon

### Configuration:
- Configure target host (default: store.steampowered.com)
- Pause/Resume

---

Intended to be a minimalistic, aesthetic add-on to the Windows system tray.