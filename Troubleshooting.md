# BrewLand Wiki: Troubleshooting

Even the best-brewed systems can run into issues. This guide helps you identify and fix common problems with the BrewLand environment.

---

## 1. The First Step: Running the Doctor

If something feels "off", your first move should always be to run the built-in health check:

```bash
~/.config/brewland/brewland-doctor.sh
```

The script will highlight missing packages, broken symlinks, or inactive services in **RED**. For most issues, simply running the `./install.sh` again will fix things.

---

## 2. Common Issues & Fixes

### Issue: Waybar is missing or crashed.
*   **Cause**: A syntax error in `config.jsonc` or a failed service initialization.
*   **Fix**: 
    1.  Relaunch UI: Press `$mainMod+R`.
    2.  Check for errors: Run `waybar` in a terminal to see the debug output.
    3.  Restart Service: `pkill waybar && waybar &`.

### Issue: Theme switching didn't apply to [Application].
*   **Cause**: The application was closed during the toggle, or the config file was manually modified.
*   **Fix**: 
    1.  Toggle theme again: Press `$mainMod+Shift+Z`.
    2.  Check manually: Verify the contents of `~/.config/hypr/HLconfigs/theme-colors.conf`.
    3.  Relaunch the app: Some apps (like older GTK versions) might require a restart to pick up changes.

### Issue: Keybindings are not responding.
*   **Cause**: Hyprland configuration failed to reload or $mainMod is being intercepted.
*   **Fix**: 
    1.  Force reload: `hyprctl reload`.
    2.  Check config: Ensure `hypr/HLconfigs/keybindings.conf` doesn't have syntax errors.
    3.  Check Layer Rules: Ensure no other application (like a full-screen game or a malformed Rofi menu) is grabbing the keyboard focus.

### Issue: No audio or cannot switch devices.
*   **Cause**: PulseAudio/Pipewire service issues.
*   **Fix**: 
    1.  Restart Audio: `systemctl --user restart pipewire wireplumber`.
    2.  Use Rofi Switcher: Press `$mainMod+Shift+A` to manually select the sink/source.

### Issue: Network is not connecting.
*   **Cause**: `iwd` or `impala` conflicts with `NetworkManager`.
*   **Fix**: 
    1.  Check status: `systemctl status iwd`.
    2.  Connect manually: Run `impala` (or `sudo impala`).
    3.  Revert stack: If you prefer NetworkManager, disable iwd and enable NetworkManager via systemctl.

---

## 3. Resetting BrewLand

If your configuration becomes too cluttered or broken, you can perform a "Factory Reset":

1.  **Backup**: Move your `~/.config/` folders to a safe place.
2.  **Re-install**: Run the `./install.sh` script and choose **SAFE COPY**.
3.  **Clean Cache**: Delete `~/.cache/waybar/` and `~/.cache/rofi/` if they exist.

---

## 4. Getting Support

If you still encounter issues:
*   **GitHub Issues**: Report bugs or request features on the [BrewLand Repo](https://github.com/BeetleBot/BrewLand/issues).
*   **Environment Info**: Always include the output of `brewland-doctor.sh` and `fastfetch` when asking for help.

---
*Maintained by BeetleBot.*
