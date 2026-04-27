# dotfiles

Minimal [Hyprland](https://hyprland.org/) dotfiles for Arch Linux with a clean Tokyo Night aesthetic.

> Dual-monitor laptop setup (eDP-1 + HDMI-A-1) — easily adaptable to any hardware.

---

## Preview

<!-- Add screenshots here -->

---

## Components

| Tool | Role |
|---|---|
| [Hyprland](https://hyprland.org/) | Wayland compositor / window manager |
| [Waybar](https://github.com/Alexays/Waybar) | Status bar |
| [Foot](https://codeberg.org/dnkl/foot) | Terminal emulator |
| [Hyprpaper](https://github.com/hyprwm/hyprpaper) | Wallpaper manager |
| [wofi](https://sr.ht/~scoopta/wofi/) | App launcher |
| [dolphin](https://apps.kde.org/dolphin/) | File manager |

**Font**: JetBrainsMono Nerd Font  
**Theme**: [Tokyo Night](https://github.com/tokyo-night/tokyo-night-vscode-theme) — applied consistently across Hyprland borders, Waybar, and Foot.

---

## Dependencies

Install all required packages on Arch Linux:

```bash
sudo pacman -S hyprland waybar foot hyprpaper wofi dolphin \
               grim slurp wl-clipboard libnotify \
               wireplumber brightnessctl playerctl
```

Install the font (choose one):

```bash
# Via pacman (AUR helper required)
yay -S ttf-jetbrains-mono-nerd

# Or download manually from https://www.nerdfonts.com/font-downloads
```

---

## Installation

**1. Clone the repo**

```bash
git clone https://github.com/simighost/dotfiles.git ~/dotfiles
```

**2. Symlink configs**

Using [GNU Stow](https://www.gnu.org/software/stow/) (recommended):

```bash
cd ~/dotfiles
stow hypr waybar foot
```

Or manually:

```bash
ln -s ~/dotfiles/hypr   ~/.config/hypr
ln -s ~/dotfiles/waybar ~/.config/waybar
ln -s ~/dotfiles/foot   ~/.config/foot
```

**3. Add a wallpaper**

The config expects a wallpaper at `~/walls/12.png`. Create the directory and place any image there:

```bash
mkdir -p ~/walls
cp /path/to/your/wallpaper.png ~/walls/12.png
```

Or edit `~/.config/hypr/hyprpaper.conf` to point to any path you prefer.

**4. Log out and start Hyprland**

```bash
# From a TTY
Hyprland
```

---

## Keybindings

`SUPER` = Windows key

### General

| Keybind | Action |
|---|---|
| `SUPER + Return` | Open terminal (foot) |
| `SUPER + Q` | Close active window |
| `SUPER + V` | Toggle floating |
| `SUPER + D` | Open app launcher (wofi) |
| `SUPER + E` | Open file manager (dolphin) |
| `SUPER + M` | Exit Hyprland |
| `SUPER + R` | Reload Waybar |
| `SUPER + P` | Toggle pseudotile |
| `SUPER + J` | Toggle split direction |
| `SUPER + SHIFT + P` | Launch VS Code |
| `SUPER + SHIFT + S` | Screenshot selection → clipboard |

### Navigation

| Keybind | Action |
|---|---|
| `SUPER + Arrow keys` | Move focus |
| `SUPER + SHIFT + H` | Swap window left |
| `SUPER + SHIFT + L` | Swap window right |
| `SUPER + 1–9` | Switch to workspace |
| `SUPER + SHIFT + 1–9` | Move window to workspace |
| `SUPER + S` | Toggle scratchpad |
| `SUPER + Scroll` | Cycle workspaces |
| `SUPER + LMB drag` | Move window |
| `SUPER + RMB drag` | Resize window |

### Media & System

| Keybind | Action |
|---|---|
| `XF86AudioRaiseVolume` | Volume +5% |
| `XF86AudioLowerVolume` | Volume -5% |
| `XF86AudioMute` | Mute/unmute |
| `XF86AudioMicMute` | Mute/unmute mic |
| `XF86MonBrightnessUp` | Brightness +5% |
| `XF86MonBrightnessDown` | Brightness -5% |
| `XF86AudioPlay/Pause` | Play / pause |
| `XF86AudioNext/Prev` | Next / previous track |

---

## Monitor Setup

Configured for a dual-monitor laptop in `hypr/hyprland.conf`:

```
eDP-1      — 1920x1080@60Hz   — primary (laptop screen)
HDMI-A-1   — 1920x1080@240Hz  — secondary (above primary)
```

Workspaces 1–5 live on `eDP-1`, workspaces 6–9 on `HDMI-A-1`.

To adapt to your setup, edit the `monitor =` lines and workspace assignments at the top of `hypr/hyprland.conf`. See the [Hyprland monitor docs](https://wiki.hypr.land/Configuring/Monitors/) for details.

---

## Waybar Modules

| Module | Display |
|---|---|
| Workspaces | Persistent 1–9, all outputs |
| Window title | Active window name (max 40 chars) |
| Network | `Online` / `Disconnected ⚠` |
| CPU | `CPU: XX%` |
| Memory | `Mem: X.XGiB` |
| Battery | `XX%  HH:MM` |
| Clock | `Mon 27 Apr  02:30 PM` |

---

## Customization

**Change wallpaper**: Update the `path =` lines in `hypr/hyprpaper.conf`.

**Change monitor layout**: Edit `monitor =` lines in `hypr/hyprland.conf`.

**Change colors**: All three configs use Tokyo Night. The palette is defined at the top of `waybar/style.css` as CSS variables — change them there and mirror any updates to `foot/foot.ini` and the `col.active_border` value in `hypr/hyprland.conf`.

**Replace wofi**: Change the `$menu` variable at the top of `hypr/hyprland.conf` to any launcher (e.g. `rofi -show drun`).

---

## Troubleshooting

**Waybar icons are missing boxes or show `?`**  
Install JetBrainsMono Nerd Font and make sure it's the active font (run `fc-cache -fv` after installing).

**Wrong monitor names**  
Run `hyprctl monitors` to list your monitor identifiers and update `hyprland.conf` accordingly.

**Wallpaper not loading**  
Ensure `~/walls/12.png` exists, or update the path in `hypr/hyprpaper.conf`.

**Low-end hardware / animations are slow**  
Disable blur and reduce animation speeds in the `decoration` and `animations` blocks of `hypr/hyprland.conf`.

---

## Credits

- [Hyprland](https://hyprland.org/) and its [wiki](https://wiki.hypr.land/)
- [Tokyo Night theme](https://github.com/enkia/tokyo-night-vscode-theme) by enkia
- [Nerd Fonts](https://www.nerdfonts.com/)
