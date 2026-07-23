# Touchpad Scroll Speed Fix for Ubuntu (GNOME Wayland)

Ubuntu's GNOME desktop has no built-in setting for touchpad scroll speed — only pointer speed. This repo fixes that.

## What it does

- Installs **[Wayland Scroll Factor (WSF)](https://github.com/daniel-g-carrasco/wayland-scroll-factor)** — a global scroll multiplier
- Installs **[Touchpad Speed Control](https://extensions.gnome.org/extension/10008/touchpad-speed-control/)** GNOME extension — per-app scroll speed

## One-command install

```bash
curl -fsSL https://raw.githubusercontent.com/hengXiaoHour/scrolling-touchpad-problem-ubuntu/master/fix-touchpad-scroll | bash
```

Then **log out and back in**.

## Fine-tuning

### Global scroll speed

```bash
wsf set 0.1   # very slow
wsf set 0.15  # recommended starting point
wsf set 0.3   # moderate
wsf set 0.5   # mild slowdown
wsf set 1.0   # default (no change)
```

Check if it's loaded:

```bash
wsf status
```

Look for `gnome-shell library mapped: yes`.

### Per-app scroll speed

After login:

1. Open **Extension Manager** (install via `sudo apt install gnome-shell-extension-manager` if missing)
2. Go to **Installed** tab
3. Enable **Touchpad Speed Control**
4. Click the gear icon to open settings
5. Set different vertical/horizontal factors per app (e.g., slow down Chrome/Firefox, keep Nautilus normal)

### GUI

```bash
wsf-gui
```

## Troubleshooting

**WSF not loaded?** Run:

```bash
wsf repair && wsf enable
```

Then log out/in again.

**Extension not showing?** Make sure WSF is loaded first (check `wsf status`). The extension requires WSF.

## Uninstall

```bash
sudo dpkg -r wayland-scroll-factor
rm -rf ~/.local/share/gnome-shell/extensions/touchpad-speed-control@ritesh
rm -rf ~/.config/wayland-scroll-factor
rm -f ~/.config/environment.d/wayland-scroll-factor.conf
```

Log out/in after removal.
