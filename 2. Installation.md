# BrewLand Wiki: Installation Guide

BrewLand is designed for the Arch Linux landscape. This guide covers the various ways to deploy BrewLand and ensure it is healthy and ready for your daily workflow.

## Prerequisites

Before installing, ensure you have:
*   A clean or existing **Arch Linux** installation.
*   An active internet connection.
*   A user with **sudo** privileges.
*   **Git** installed (if not using the remote bootstrapper).

## 1. Remote Bootstrap Installation (Recommended)

This method is the simplest for most users. It clones the repository into `~/BrewLand`, records the installation path for future updates, and launches the main installer.

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/BeetleBot/BrewLand/main/setup.sh)"
```

### What happens during setup?
*   It checks for `git` and installs it via `pacman` if missing.
*   It clones the BrewLand repository from GitHub.
*   It automatically launches `install.sh`.

## 2. Manual Installation

If you prefer to clone the repository manually:

```bash
git clone https://github.com/BeetleBot/BrewLand.git
cd BrewLand
chmod +x install.sh
./install.sh
```

## 3. The Installation Process (`install.sh`)

When you run the installer, it goes through several phases:

### Phase 1: Pre-flight Check
*   Verifies internet connectivity.
*   Ensures the OS is Arch-based.
*   Checks for sudo access.

### Phase 2: Core Package Injection
Installs essential Wayland and Hyprland components:
*   `hyprland`, `waybar`, `rofi`, `swaync`, `hypridle`, `hyprlock`.
*   Various utility tools: `kitty`, `thunar`, `fastfetch`, `jq`, `curl`, `brightnessctl`, etc.

### Phase 3: AUR Access
*   Checks for the `yay` AUR helper.
*   If missing, it offers to install it.
*   Installs AUR packages: `grimblast-git`, `hyprpicker`, `kvantum-theme-catppuccin-git`.

### Phase 4: Font & Theme Deployment
*   Syncs the bundled Catppuccin fonts to `~/.local/share/fonts`.
*   Rebuilds the font cache (`fc-cache -f`).

### Phase 5: Dotfile Migration
You will be asked to choose a **Deployment Mode**:
1.  **SAFE COPY**: Creates a full copy of the configuration in `~/.config/`. Recommended for most users.
2.  **SYMLINK MODE**: Creates symbolic links to the cloned repository. Recommended for developers who want their changes to be tracked by `git`.

**Note**: A backup of your existing configuration is automatically created at `~/ConfigBackups/[timestamp]`.

### Phase 6: Network Configuration (Optional)
Offers to switch your network stack to `iwd` and `impala` for a more minimalist, command-line-first network experience.

## 4. Post-Installation

Once the installer finishes:
1.  **Reboot your system**: Essential to ensure all services and environment variables are initialized correctly.
2.  **Verify Status**: Run the health check tool:
    ```bash
    ./brewland/brewland-doctor.sh
    ```
3.  **Start Hyprland**: Log in and enjoy the BrewLand experience!

---
*Maintained by BeetleBot.*
