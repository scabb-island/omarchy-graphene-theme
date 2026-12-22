# Graphene

A dark theme for [Omarchy](https://omarchy.org): night-blue surfaces, light text
and lavender accents, in the colors of a graphene network. The palette was
measured in OKLCH on its own backgrounds (image and video), so the desktop and
the wallpaper share the same tones.

Requires **Omarchy 4.5 or newer** (backgrounds with intros, and the shell's menu
and launcher styles).

![Graphene on the desktop: a terminal with eza and git diff, Neovim, btop and fastfetch](preview.png)

![The intro of the default background, 1-graphene-network](.gitlab/intro.webp)

## Install

```bash
omarchy theme install https://gitlab.com/scabb-island/omarchy-graphene-theme.git
```

Or from the desktop: open the Omarchy menu with `Super + Space`, go to
**Install › Style › Theme** and paste the URL above.

It installs as `graphene` and is applied right away. To pick it again later:
`omarchy theme set graphene`.

- **Update:** `omarchy theme update` (runs `git pull` on the themes installed from git).
- **Uninstall:** `omarchy theme remove graphene`.

Installing by name from [themes.omarchy.org](https://themes.omarchy.org)
(`omarchy theme install graphene`) only brings `colors.toml`, the backgrounds
and the preview. The menu and launcher style, `eza.yml` and the cursor files
need the install from the URL above.

### If there's no background

Versions up to 1.0.1 kept the backgrounds in Git LFS, so installing them
without it left the theme with no background and no intro. Update it and set it
again:

```bash
omarchy theme update
omarchy theme set graphene
```

## Backgrounds

Both are based on the Fedora 29 default wallpaper (see [Credits](#credits)).
Click a thumbnail for the full 2560×1440 image.

| `1-graphene-network` | `2-graphene-bokeh` |
|---|---|
| [![The 1-graphene-network background](.gitlab/backgrounds/1-graphene-network.webp)](backgrounds/1-graphene-network.png) | [![The 2-graphene-bokeh background](.gitlab/backgrounds/2-graphene-bokeh.webp)](backgrounds/2-graphene-bokeh.png) |
| The graphene network. The default background. | The same network, out of focus, with highlights. |

Each one has its intro. Press play to watch it at full quality, or open its
MP4 file (on GitHub the players don't show).

![The intro of 1-graphene-network](backgrounds/intros/1-graphene-network.mp4)

[Intro of 1-graphene-network (MP4, 4.5 MB)](backgrounds/intros/1-graphene-network.mp4)

![The intro of 2-graphene-bokeh](backgrounds/intros/2-graphene-bokeh.mp4)

[Intro of 2-graphene-bokeh (MP4, 4 MB)](backgrounds/intros/2-graphene-bokeh.mp4)

Switch between them with `omarchy theme bg next`. Turn the intros off with
`omarchy theme bg intro disable`.

## In the apps

Omarchy generates every app's colors from `colors.toml`. Click an image to see
it at full size.

| Terminal: `eza` and `git diff` | Neovim |
|---|---|
| [![A terminal with eza -l and git diff](.gitlab/apps/terminal.webp)](.gitlab/apps/terminal.webp) | [![Neovim with Lua code, the status line and git signs](.gitlab/apps/neovim.webp)](.gitlab/apps/neovim.webp) |
| **btop** | **fastfetch** |
| [![btop with CPU, memory and disks](.gitlab/apps/btop.webp)](.gitlab/apps/btop.webp) | [![fastfetch with the Omarchy logo and the ANSI colors](.gitlab/apps/fastfetch.webp)](.gitlab/apps/fastfetch.webp) |

## Palette

![The Graphene palette: surfaces, text, accents and the 16 ANSI colors, with their names and hex values](.gitlab/palette.webp)

WCAG contrast on the background (`#152235`): 4.5 for text, 3.0 for interface
elements.

| Role | Color | Name | Contrast |
|---|---|---|---|
| Background | `#152235` | navy0 | — |
| Panels | `#222e42` | navy1 | — |
| Selection | `#545679` | navy0 + 45% lavender | — |
| Text | `#d2dbec` | snow4 | 11.5 |
| Accent | `#a295cb` | lavender | 5.9 |
| Comments, placeholders | `#7785ab` | periwinkle | 4.4 |
| Errors, deletions (red) | `#d091d2` | orchid | 6.6 |
| Success, additions (green) | `#89d4cf` | teal | 9.4 |
| Warnings (yellow) | `#e2b487` | amber | 8.5 |
| Blue | `#7ba2cc` | sky | 6.0 |
| Cyan | `#82c3d3` | ice | 8.2 |

Red and green differ both in hue (orchid and teal) and in lightness.

## What's included

| File | What it does |
|---|---|
| `colors.toml` | The palette. Omarchy generates the colors of the terminal, the bar, GTK, Neovim, btop and the rest from it. |
| `shell.menu.toml`, `shell.launcher.toml` | The shell's menu and launcher: the selected row with a periwinkle fill, ice text and a lavender border. |
| `backgrounds/` | 2 backgrounds at 2560×1440, each with its own **intro**: a video that plays when you log in or switch to this theme, and ends exactly on the image. |
| `eza.yml` | Colors for `eza` (optional, see below). |
| `cursor.theme`, `hyprcursor.theme` | The Nordzy cursor (optional, see below). |

![The Omarchy menu and the app launcher, with the selected row in periwinkle, ice and lavender](.gitlab/menu-launcher.webp)

Omarchy draws the system icons with the colors in `colors.toml`, so they already
match Graphene with nothing else to install.

## Terminal

Omarchy ignores the terminal configs of a theme installed from git
(`foot.ini`, `alacritty.toml`, `kitty.conf`, `ghostty.conf`) and generates them
from `colors.toml` with its own templates, so Graphene ships none. Those
templates use the background color as **ANSI black** (`color0`), so anything a
program draws in black is invisible on the terminal background. This is the
same for every Omarchy theme.

## eza (optional)

`eza` doesn't read theme files: it only reads `~/.config/eza/theme.yml`. To make
it follow the active theme, link it once:

```bash
mkdir -p ~/.config/eza
ln -sf ~/.local/state/omarchy/current/theme/eza.yml ~/.config/eza/theme.yml
```

With a theme that has no `eza.yml`, the link is broken and eza falls back to
its default colors, without any error.

## Cursor (optional)

Graphene declares the [Nordzy](https://gitlab.com/gboehm/Nordzy-cursors) cursor
(`Nordzy-cursors` for GTK and XWayland, `Nordzy-hyprcursors` for Hyprland), but
Omarchy doesn't apply a theme's cursor. Without these steps you keep your
current cursor.

1. Install the cursor (AUR):

   ```bash
   yay -S nordzy-cursors nordzy-hyprcursors
   ```

2. Add a hook that applies it on every theme change, at
   `~/.config/omarchy/hooks/theme-set.d/cursor`:

   ```bash
   # Applies the cursor the active theme declares (cursor.theme, hyprcursor.theme).
   # A theme that declares none, or a cursor that isn't installed, changes nothing.
   theme="$HOME/.local/state/omarchy/current/theme"
   read_name() {
     [[ -r $theme/$1 ]] && tr -d '[:space:]' <"$theme/$1" | grep -xE '[A-Za-z0-9._-]+'
   }

   xcursor=$(read_name cursor.theme) || exit 0
   [[ -f /usr/share/icons/$xcursor/index.theme ]] || exit 0

   cursor=$xcursor
   hypr=$(read_name hyprcursor.theme) && [[ -f /usr/share/icons/$hypr/manifest.hl ]] && cursor=$hypr

   hyprctl setcursor "$cursor" "${XCURSOR_SIZE:-24}" >/dev/null 2>&1
   gsettings set org.gnome.desktop.interface cursor-theme "$xcursor" 2>/dev/null
   exit 0
   ```

   Omarchy runs every file in `theme-set.d/` with `bash`. The hook switches the
   cursor of Hyprland and of GTK apps immediately. After switching to a theme
   without its own cursor, Nordzy stays until your next session.

3. To have Nordzy from login onwards, XWayland apps included, add this at the
   end of `~/.config/hypr/hyprland.lua`:

   ```lua
   hl.env("XCURSOR_THEME", "Nordzy-cursors")
   hl.env("HYPRCURSOR_THEME", "Nordzy-hyprcursors")
   ```

   This step sets Nordzy for every theme. If you use other themes with their
   own cursor, the hook alone is enough.

## Credits

The backgrounds are based on the
[Fedora 29 default wallpaper](https://fedoraproject.org/wiki/F29_Artwork) by
Micah Denn (Fedora Design Team), licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and published in
[fedoradesign/backgrounds](https://github.com/fedoradesign/backgrounds). They
were modified: recomposed, recolored and turned into intro videos. Graphene is
not affiliated with or endorsed by the Fedora Project.

## License

- Backgrounds, intros, `preview.png` and the images in `.gitlab/` derived from
  them: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), as
  adaptations of the Fedora 29 wallpaper. Free to reuse and adapt, with credit
  and under the same license.
- Everything else: MIT.

See [LICENSE](LICENSE) (MIT) and [LICENSE-images.md](LICENSE-images.md)
(CC BY-SA 4.0, with the credit) for details.
