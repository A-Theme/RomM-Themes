<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C8DFF,50:8A6BFF,100:9CC2FF&height=190&section=header&text=RomM-Themes&fontSize=56&fontColor=07080F&animation=fadeIn&fontAlignY=38&desc=themes%20for%20the%20RomM%20Switch%20client&descAlignY=58&descSize=18" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=4C8DFF&center=true&vCenter=true&width=640&lines=19+semantic+colour+roles.;Backgrounds%2C+motion%2C+sprite-sheet+animation.;Your+own+font%2C+mascot+and+music.;One+folder+on+the+SD+card.;Validated+in+CI+before+it+ever+boots.;Every+one+converts+for+CyberFoil.)](#)

<img src="assets/hero.svg" alt="The RomM client library screen in the Midnight Borb theme, with the focus ring travelling between cards" width="100%"/>

<br/>

[![themes](https://img.shields.io/badge/dynamic/json?label=themes&query=%24.count&url=https%3A%2F%2Fraw.githubusercontent.com%2FA-Theme%2FRomM-Themes%2Fmain%2Fmanifest.json&style=for-the-badge&color=4C8DFF&labelColor=141A2C)](manifest.json)
[![colour roles](https://img.shields.io/badge/colour%20roles-19-8A6BFF?style=for-the-badge&labelColor=141A2C)](#the-format)
[![validated in CI](https://img.shields.io/github/actions/workflow/status/A-Theme/RomM-Themes/validate.yml?branch=main&label=validated&style=for-the-badge&color=4FC08D&labelColor=141A2C)](../../actions/workflows/validate.yml)
[![editor](https://img.shields.io/badge/visual-editor-9CC2FF?style=for-the-badge&labelColor=141A2C)](https://github.com/A-Theme/Theme-App/blob/main/romm-theme-editor.html)
[![sprite sheet maker](https://img.shields.io/badge/sprite%20sheet-maker-8A6BFF?style=for-the-badge&labelColor=141A2C)](tools/spritesheet-maker)
[![CyberFoil](https://img.shields.io/badge/CyberFoil-convertible-9D4EDD?style=for-the-badge&labelColor=141A2C)](#use-them-in-cyberfoil)
[![licence](https://img.shields.io/badge/licence-MIT-5AA9E6?style=for-the-badge&labelColor=141A2C)](LICENSE)

</div>

---

Themes for the **RomM Switch client** — recolour it, give it a background, its
own font, mascot art, and music. A theme is a folder on the SD card, and the
smallest useful one is a single file.

This is where the A-Theme project's theming work happens now. The older
[Tinfoil](https://github.com/A-Theme/Tinfoil-Themes) side is stable and still
served, but the RomM client does far more with a theme — and everything here is
validated in CI against the rules the client itself enforces.

<div align="center">

<!-- SCREENSHOTS:START -->
<div align="center">
<img src="https://raw.githubusercontent.com/A-Theme/RomM-Themes/main/screenshots/Brass%20Infirmary.webp" width="320" alt="Brass Infirmary" title="Brass Infirmary"/>
<img src="https://raw.githubusercontent.com/A-Theme/RomM-Themes/main/screenshots/Verdant%20Pearl.webp" width="320" alt="Verdant Pearl" title="Verdant Pearl"/>
<img src="https://raw.githubusercontent.com/A-Theme/RomM-Themes/main/screenshots/Twilight%20March.webp" width="320" alt="Twilight March" title="Twilight March"/>
</div>
<!-- SCREENSHOTS:END -->

</div>

## Install a theme

1. Download the theme's folder from [`themes/`](themes/).
2. Copy the **whole folder** to your SD card:

   ```
   sdmc:/switch/romm-client/themes/<Theme Name>/
   ```

3. Launch the client and pick it in **Settings → Theme**.

The folder name is the theme's identity, so keep it intact — renaming it
deselects the theme. Everything else about a theme lives inside its folder;
nothing is installed anywhere else and nothing outside that folder is touched.

## What a theme looks like

```
themes/Midnight Borb/
    theme.json          required - colours and settings
    bg.png              optional - 1280x720 background
    font.ttf            optional - replaces the UI font
    mascot.png          optional - replaces the mascot
    song.mp3            optional - looping music
```

The smallest valid theme is one file:

```json
{
  "name": "Just Blue",
  "author": "you",
  "colors": { "accent": "#4488FF" }
}
```

Anything a theme does not mention keeps the client's built-in value, so you can
tint one thing without restating the other eighteen colours.

## Themes here

**160 themes**, every one with a focus effect. See
[`manifest.json`](manifest.json) for the machine-readable index — it is
generated, one entry per theme, with what each one changes and how big it is,
and [`screenshots/`](screenshots) for a card per theme drawn by the client's
own rendering code.

Where they stand today:

| | |
|---|---|
| A focus effect | all 160 |
| Border treatments | 21 themes, covering all eleven kinds |
| A bundled font | 18 themes |
| An animated background | 6 themes |

### Focus effects

A theme decorates whatever is selected. Seventeen kinds, all procedural — no
art and no texture memory — and the colour is a palette role rather than a hex,
so the effect moves with the theme:

- **Particles** — `smoke`, `embers`
- **The focus ring, lit** — `glow`, `shimmer`, `pulse`, `fade`
- **Border treatments**, which *replace* the ring — `ring`, `runner`,
  `gradient`, `notched`, `ticks`, `breathe`, `rails`, `sidebar`, `brackets`,
  `inner_glow`, `lift`

`amount` means density for the particle kinds and a percentage of that kind's
own range for the border treatments, so a value carried across from `embers`
is wrong for `rails`. The editor previews all seventeen live, and its maths is
diffed against the client's C++ rather than reimplemented by eye.

### Fonts

A theme can ship a `.ttf` or `.otf`. The console's shared font stays loaded
behind it and is used for any string the theme's face has no glyph for, so a
Latin-only typeface does not turn Japanese titles into empty boxes. That needs
a client at 2.4.5 or newer.

Bundle the licence with the font — the SIL OFL and Apache 2.0 both require it,
and the validator expects a `FONT-LICENSE.txt` beside it.

## Make one without writing JSON

There is a visual editor for this format:
**[RomM Theme Editor](https://github.com/A-Theme/Theme-App/blob/main/romm-theme-editor.html)**
(in [Theme-App](https://github.com/A-Theme/Theme-App) — runs in a browser,
installs as an app, works offline).

It previews the real client screens at the console's actual 1280×720, checks
your colours for readability, shows the animated-background memory budget live,
and exports either a `theme.json` or a ready-to-drop `.zip` pack.

Worth using even if you are comfortable with JSON, for two reasons it can catch
and a text editor cannot: whether `focus_ring` is actually visible against the
card it outlines, and whether an animated background fits in the texture budget.

## Make an animated background

A sprite sheet is the cheap way to animate a background, but it has to be laid
out exactly the way the client reads it, and a sheet hand-cropped in an image
editor usually is not. **[`tools/spritesheet-maker`](tools/spritesheet-maker)**
builds one:

```bash
cd tools/spritesheet-maker
pip install -r requirements.txt
python3 launcher.py                    # opens http://127.0.0.1:8753 in your browser
```

Or skip Python entirely — the [latest release](../../releases/latest) carries
two downloads per platform:

| download | what it is |
|---|---|
| `spritesheet-maker-<os>-with-ffmpeg.zip` | **the one to take.** Unzip, run it, done — ffmpeg is in the folder, so video input and WebM export work with nothing installed. |
| `spritesheet-maker-<os>` | ~20 MB instead of ~80 MB, for when ffmpeg is already on your machine or you only need GIF, APNG and stills. |

Double-click it and the page opens; the black console
window it leaves behind is how you close it again. The app uses whatever ffmpeg it finds on PATH, and otherwise the one sitting in
its own folder — which is why the bundled zip needs no setup. Without ffmpeg at
all it still does GIF, APNG, animated WebP, stills, every sheet and slice
operation, and GIF/APNG/ZIP export; the page says what is missing, links the
download, and picks it up when you click **Check again**, no restart.

Drop in a GIF, an MP4/WebM, an animated WebP or APNG, or a single still image.
The sheet, a playable preview and the matching `theme.json` are built as soon as
the file lands — the settings are there to adjust a result you can already see,
not a form to fill in first. It runs entirely on your own machine; nothing is
uploaded anywhere.

What makes it worth using rather than a generic packer:

- **It packs the way the client reads.** The client slices
  `cols = sheet_w / frame_width` from the top-left corner, so a sheet with
  padding between cells or an outer margin misaligns every frame after the
  first. **Tune layout for RomM** sets the frame size, zeroes padding and
  margin, and picks a grid with no spare cells.
- **It tells you what the client will refuse** before the console does: the
  48 MB texture budget (320×180 gives you 218 frames, 640×360 gives you 54,
  720p gives you 13), the 240-frame and 60 fps ceilings, a cell that is not 16:9
  and would be stretched, and a frame count the sheet cannot hold.
- **It checks the frames for brightness**, the same way
  [`scripts/validate-themes.py`](scripts/validate-themes.py) does — `dim` is
  tuned against the still image, but the frames are what your text sits on.
- **It writes the `theme.json` block from the sheet it just packed**, so the
  numbers describe the file rather than your intentions.

It also slices an existing sheet back into frames and plays them, and exports a
frame set as GIF, WebM, APNG or a zip of PNGs — so it doubles as a way to check
a sheet someone sent you.

There is a still-image mode too: pan, rotate, pulse, mirror, bounce or fade a
single image into an N-frame loop, for when you want motion and have one piece
of art.

Six themes here use a sheet, if you want something to compare against or to
open in the slicer: [`Aramaki`](themes/Aramaki),
[`Gandalfsax`](themes/Gandalfsax), [`Moonwake`](themes/Moonwake),
[`Overdrive`](themes/Overdrive), [`Pulse`](themes/Pulse) and
[`Sunlit Deep`](themes/Sunlit%20Deep).

## Use them in CyberFoil

[CyberFoil](https://github.com/luketanti/CyberFoil) 1.5.0 reads themes too, but
in its own format — and **a folder from here copied into CyberFoil's theme
directory does not show up at all.** CyberFoil skips any theme whose `version`
is not the number `1`, and every theme here carries a version string. Run
against CyberFoil's own loader, it lists none of the 160 as they stand.

The **[CyberFoil editor](https://github.com/A-Theme/Theme-App/blob/main/cyberfoil-theme-editor.html)**
in Theme-App converts them. **Convert a RomM theme** lists this catalog; pick one
and download the pack. Converted, CyberFoil lists all 160, every one keeping
its colours and art and passing the readability checks.

<div align="center">

<img src="assets/cyberfoil.webp" alt="Three themes from this repo side by side: on the left as the RomM client draws them, on the right converted and previewed on CyberFoil's main menu" width="100%"/>

</div>

What comes across, and what cannot:

| | in CyberFoil |
|---|---|
| **Colours** | 19 roles mapped onto CyberFoil's 11, keeping the pairs that decide legibility together — focused text on `surface_hover`, body text on `surface_raised` |
| **Background** | the still image, **darkened by the theme's own `dim`** in the pixels, since CyberFoil has no dim setting |
| **Font** | CyberFoil keeps its own UI font, so the theme's font draws a banner with the theme's name instead |
| **Mascot** | carried across; CyberFoil's own anime mascots are hidden for themes without one |
| **Motion, animation, focus effects, music** | not in CyberFoil's format — the editor lists each one it leaves behind |

Unzip the pack into `sdmc:/switch/CyberFoil/theme/` and pick it in
**Settings → System → Theme**. It applies at once.

## Contributing a theme

Read [CONTRIBUTING.md](CONTRIBUTING.md). The short version:

```bash
mkdir -p "themes/My Theme"
$EDITOR "themes/My Theme/theme.json"
./scripts/validate-themes.py          # validates and updates manifest.json
```

CI runs the same validator on every pull request, so a typo'd colour role or a
background you forgot to commit is caught before it reaches anyone's console.

## The format

The full format reference is [`docs/THEME-FORMAT.md`](docs/THEME-FORMAT.md) —
a copy of the client's own theme documentation, kept here so theme authors have
it to hand. `source/ui/theme_spec.h` in the client is the normative
implementation this repo validates against.

<div align="center">

<img src="assets/palette.svg" alt="The 19 semantic colour roles, shown with the Midnight Borb values" width="100%"/>

</div>

Quick reference:

| block | what it sets |
|---|---|
| `colors` | 19 semantic roles, CSS hex (`#RGB`, `#RRGGBB`, `#RRGGBBAA`) |
| `background` | still image, `dim`, free `motion`, or a frame `animation` |
| `font` | a `.ttf`/`.otf` replacing the UI face at all sizes |
| `assets` | `mascot` art |
| `audio` | `bgm` track and `volume`; `"bgm": "none"` for silence |

Two things worth knowing before you build something ambitious:

- **Animated backgrounds are budgeted.** One 720p frame is 3.6 MB of texture,
  so there is a 48 MB ceiling. A **sprite sheet** (`"kind": "sheet"`) is one
  texture no matter how many frames and is the cheap path; an animated GIF is
  billed at full screen per frame, and 30 frames already busts the budget.
  Always ship a still `image` as the fallback.
  [`tools/spritesheet-maker`](tools/spritesheet-maker) packs the sheet and works
  the budget out for you.
- **`motion` is free.** Drift, pan or zoom on a still image costs no extra
  memory at all and often looks better than a short loop.

## Part of the A-Theme project

| repo | what it is | |
|---|---|---|
| **RomM-Themes** | you are here — themes for the RomM Switch client | **active** |
| [`tools/spritesheet-maker`](tools/spritesheet-maker) | builds the animated backgrounds in this repo | **active** |
| [Theme-App](https://github.com/A-Theme/Theme-App) | the visual editors — [the RomM one](https://github.com/A-Theme/Theme-App/blob/main/romm-theme-editor.html) is the one for this format, and [the CyberFoil one](https://github.com/A-Theme/Theme-App/blob/main/cyberfoil-theme-editor.html) converts these themes for CyberFoil | active |
| [Tinfoil-Themes](https://github.com/A-Theme/Tinfoil-Themes) | the Tinfoil theme database, a separate and older format | stable |
| [Switch-Theme-Installer](https://github.com/A-Theme/Switch-Theme-Installer) | on-console installer for Tinfoil themes | stable |
| [A-Theme](https://github.com/A-Theme) | the org | |

## Licence

Theme metadata and this repo's tooling: MIT (see [LICENSE](LICENSE)).

Individual themes may bundle fonts, music and artwork under their own terms —
each theme's `theme.json` credits its author. **Only submit assets you have the
right to redistribute.** Fonts and music are the usual traps: plenty of both
are free to *use* but not to *bundle and redistribute*.

<div align="center">

<br/>

[![A-Theme](https://img.shields.io/badge/A--Theme-org-8A6BFF?style=for-the-badge&labelColor=141A2C)](https://github.com/A-Theme)
[![Theme-App](https://img.shields.io/badge/Theme--App-editors-4C8DFF?style=for-the-badge&labelColor=141A2C)](https://github.com/A-Theme/Theme-App)
[![Tinfoil-Themes](https://img.shields.io/badge/Tinfoil--Themes-tinfoil%20database-5AA9E6?style=for-the-badge&labelColor=141A2C)](https://github.com/A-Theme/Tinfoil-Themes)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:9CC2FF,50:8A6BFF,100:4C8DFF&height=110&section=footer" width="100%"/>

</div>
