# BrewLand Wiki: Theming System

BrewLand features a sophisticated, system-wide theming engine based on the **Catppuccin** color palette. It allows you to transition the entire desktop environment between **Mocha** (Dark) and **Latte** (Light) flavors instantly.

## The Core Switcher (`theme_switcher.sh`)

The heart of the system is a custom bash script located at `~/.config/brewland/theme_switcher.sh`. It is triggered by the keybinding:

*   **Shortcut**: `$mainMod + Shift + Z`

### How It Works

When triggered, the script performs the following atomic actions:

1.  **Detection**: It reads the current theme from `~/.config/hypr/HLconfigs/theme-colors.conf` (which is a symlink to either `mocha.conf` or `latte.conf`).
2.  **Flavor Selection**: It determines whether to switch to the opposite flavor or a specific flavor if passed as an argument.
3.  **Cross-App Synchronization**: It re-links configuration files and sends signals to running applications to reload their styles without a restart.

## Supported Applications

The theme switcher manages styles for the following components:

| Component | Method |
| :--- | :--- |
| **Hyprland** | Re-links `theme-colors.conf` and calls `hyprctl reload`. |
| **GTK 3/4** | Sets `gsettings` and re-links CSS files in `~/.config/gtk-4.0`. |
| **Waybar** | Updates `@import` in `style.css` and sends `SIGUSR2`. |
| **SwayNC** | Re-links color CSS and calls `swaync-client -rs`. |
| **Kitty** | Updates `include` in `kitty.conf` and sends `SIGUSR1`. |
| **VSCode / Codium** | Modifies `settings.json` via `sed`. |
| **Fish Shell** | Re-links the Catppuccin theme file. |
| **Rofi** | Copies the corresponding `.rasi` theme to `colors.rasi`. |
| **Fastfetch** | Re-links the JSONC configuration. |
| **Cava** | Re-links the `.cava` theme and restarts the process. |
| **Neovim** | Writes the current flavor to a bridge file for Lua detection. |
| **Kvantum** | Sets the global Kvantum theme via `kvantummanager`. |

## Manual Customization

### Global Color Bridge
If you want to manually edit colors that affect multiple components, look at:
*   `~/.config/hypr/themes/mocha.conf`
*   `~/.config/hypr/themes/latte.conf`

### Adding Your Own Themes
To extend the switcher, you would need to:
1.  Add new config templates in each component's directory.
2.  Update the `theme_switcher.sh` script to recognize the new flavor and apply the corresponding changes.

---
*Maintained by BeetleBot.*
