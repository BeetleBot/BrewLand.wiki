# BrewLand Wiki: Utility Tools

BrewLand includes several custom scripts to automate system maintenance, workflow management, and UI interactions. These scripts are located in `~/.config/brewland/` and `~/.config/rofi/scripts/`.

---

## 1. BrewLand Doctor (`brewland-doctor.sh`)

The "Doctor" is a health-check utility designed to verify the integrity of your BrewLand installation.

### What it checks:
*   **Core Packages**: Verifies if `hyprland`, `waybar`, `rofi`, `swaync`, and other critical tools are installed.
*   **AUR Helpers**: Ensures `yay` is present.
*   **Configuration Links**: Checks if your `~/.config/` folders are correctly symlinked or copied from the repository.
*   **Active Services**: Confirms that background processes like `swww`, `hypridle`, and `swaync` are running.
*   **XDG Portal**: Validates the status of `xdg-desktop-portal-hyprland`.

### Usage:
```bash
~/.config/brewland/brewland-doctor.sh
```

---

## 2. Pomodoro Timer (`pomodoro.sh`)

A specialized CLI and Waybar integration for the Pomodoro technique.

*   **Location**: `~/.config/brewland/pomodoro/pomodoro.sh`
*   **Bar Integration**: Shows the current timer status (Work/Break) and time remaining in the Waybar.
*   **Controls**:
    *   **Left Click**: Start/Pause the timer.
    *   **Middle Click**: Reset the timer.
*   **Notifications**: Sends a system-wide notification (via SwayNC) and plays a sound when a session ends.

---

## 3. Rofi Power Menu (`power_menu.sh`)

A minimalist session management menu triggered by `$mainMod+Shift+X`.

### Options:
*   **Lock**: Triggers `hyprlock`.
*   **Logout**: Exits the Hyprland session.
*   **Reboot**: Restarts the system.
*   **Shutdown**: Power off the system.

---

## 4. UI Relauncher (`relaunchwaybarswaync.sh`)

A quick-fix script triggered by `$mainMod+R`.

*   **Action**: Force-kills and relaunches both `waybar` and `swaync`.
*   **Use Case**: Use this if the bar disappears, modules stop updating, or you've manually tweaked the CSS and want to see immediate changes.

---

## 5. Toggle Power (`toggle_power.sh`)

A utility to switch between different power management profiles (e.g., Performance vs. Power Save).

*   **Action**: Modifies CPU frequency scaling and background service activity to optimize for battery life or raw speed.

---

*Maintained by BeetleBot.*
