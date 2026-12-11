<div align="center">

<img src="assets/io.github.untushot.UntuShot.svg" width="88" height="88" alt="UntuShot icon">

# UntuShot

### Make your screenshots speak.

**Capture a moment. Explain the detail. Keep every layer.**

A native screenshot editor for Linux and Wayland, built with Rust, GTK 3 and Cairo.

**Linux / Wayland · Editable projects · Native desktop UI · MIT**

[Get started](#get-started) · [Explore the features](#the-feature-tour) · [Keyboard shortcuts](#keyboard-shortcuts) · [Languages](#your-desktop-your-language) · [Development](docs/DEVELOPMENT.md)

![Select a detail, copy it to a new layer, enlarge it and add a border and shadow in UntuShot](docs/media/03-detail.gif)

**Select → lift → resize → highlight. The original stays intact.**

</div>

UntuShot turns a screenshot into an explanation. Add arrows, shapes and text;
lift a small detail into a larger image layer; arrange a sequence of screenshots;
then share a PNG or save an editable project and come back later.

Every annotation is an object. Your original image, crop, text, image layers,
borders and shadows remain editable in a `.untushot` project.

## Get started

Download the [latest release](https://github.com/dryaf/untushot/releases/latest).
Prebuilt packages are available for **x86-64 / amd64**:

| Package | Runtime |
| --- | --- |
| `.deb` | Ubuntu 22.04+ / Debian 12+; GTK supplied by your distribution |
| `.AppImage` | Linux with glibc 2.35+; bundled GTK and Adwaita theme |

```sh
# Debian / Ubuntu package
sudo apt install ./untushot_1.1.0_amd64.deb

# Portable AppImage
chmod +x UntuShot-1.1.0-x86_64.AppImage
./UntuShot-1.1.0-x86_64.AppImage
```

Without FUSE, prefix the AppImage command with `APPIMAGE_EXTRACT_AND_RUN=1`.
The release includes `SHA256SUMS` and build information. See the
[release notes](docs/releases/v1.1.0.md) for installation details.

### Build from source

Requires **Rust 1.75+**, **GTK 3.24+** development files and `pkg-config`.
On Debian or Ubuntu:

```sh
sudo apt install build-essential pkg-config libgtk-3-dev
cargo build --release --locked
./target/release/untushot --demo
```

The demo uses synthetic images. To capture your desktop, run without `--demo`.
UntuShot uses **grim** where the compositor supports it, otherwise the
**XDG Screenshot Portal**. Install `grim` for supported compositors, or
`xdg-desktop-portal` and your desktop's matching portal backend.

For a local desktop installation:

```sh
# Optional tray support on Ubuntu/GNOME
sudo apt install libayatana-appindicator3-1 gnome-shell-extension-appindicator python3-gi

# Run as your normal user, inside your graphical session
make install
```

On GNOME, the installer also sets up **Ctrl+Shift+X**, a tray icon and login
autostart. It backs up an existing shortcut assignment for restoration on
uninstall. To install only the files, use `make install DESKTOP_INTEGRATION=off`.
See [installation and desktop integration](docs/DEVELOPMENT.md#installation-and-desktop-integration).

## The feature tour

**Open a demo to see the feature in action.** Every animation below shows real
UntuShot GTK widgets in English, using generated sample content. Capture results
and monitor layouts are synthetic; the tray clip previews the application's menu.
These recordings do not demonstrate a real portal permission dialog or validate
physical mixed-DPI capture.

### Capture and frame

<details>
<summary><strong>01 · Capture your way</strong> — region, full screen, system selection and a cancellable timer</summary>

On GNOME and other desktops using the portal, **New screenshot** and **Ctrl+N**
open the desktop chooser directly. Cancelling returns to your current image.
Use **Capture options…** in the menu for an optional **0–60 second delay**.
With direct capture (grim), choose a mode first; expand **Options** to select a
screen or set the delay. Web import and the demo are in the application
menu. For a region capture,
select and confirm the area before the editing tools appear. Cancel a countdown
without losing the document you were working on. Portal captures (including the
Ctrl+Shift+X shortcut on GNOME) open the desktop capture chooser for confirmation
before opening the confirmed image directly in UntuShot’s editor. No second
region selection is required; the Crop tool remains available for adjustments.
This also works when starting the app
from a closed state, without a background permission prompt.

![Compact capture options, cancellable delay and editing without a second selection](docs/media/19-capture.gif)

</details>

<details>
<summary><strong>02 · One canvas across monitors</strong> — monitor presets and selections across display boundaries</summary>

Inspect the visual monitor map, choose one display or draw a crop across the
combined image. Monitor guides help while editing and stay out of the export.
With a portal capture, the desktop controls the image area; exact monitor presets
are offered only when the mapping is known.

![Synthetic two-monitor layout, monitor selection and a crop across the boundary](docs/media/20-monitors.gif)

</details>

<details>
<summary><strong>03 · Crop with confidence</strong> — eight handles, keyboard nudging and undo</summary>

Draw a crop, adjust its edges or move it from the inside. Use the arrow keys for
**1 px** adjustments or Shift for **10 px**. The original remains available when
you revise the crop or undo it. Region selection also provides a pixel magnifier.

Use the rotation buttons beside zoom to turn the whole screenshot 90° left or
right. The crop and layers turn with it. To rotate one unlocked layer around
its center, select it and use the rotation buttons in the layer inspector.

![Drawing a crop, confirming it and restoring the full image with undo](docs/media/02-crop.gif)

</details>

### Explain what matters

<details>
<summary><strong>04 · A complete annotation toolkit</strong> — pen, line, arrow, rectangle, ellipse, highlighter and redaction</summary>

Sketch freely, point to a result, frame a section or underline the next step.
The highlighter keeps the text beneath it readable. **Redaction writes fully
opaque pixels into the exported image.** Each mark remains a separate layer in
the editable project, which also retains the original image.

![All seven drawing tools, including opaque redaction, demonstrated on a sample dashboard](docs/media/01-annotate.gif)

</details>

<details>
<summary><strong>05 · Text that stays editable</strong> — in-place editing, size previews and local undo</summary>

Double-click text to edit it on the canvas. Enter applies; Shift+Enter adds a line;
Escape discards the session. The font picker previews common sizes with **Sample**;
custom sizes range from **6–512 image pixels**.

Undo and redo individual typing, deletion, paste and style changes while keeping
the cursor and selection. Applying the finished session creates **one document
undo step**.

![In-place text editing, typing undo and redo, and the anchored font-size preview](docs/media/04-text.gif)

</details>

<details>
<summary><strong>06 · Style controls where you need them</strong> — anchored color palettes and stroke previews</summary>

Choose colors beside the tool, not in a detached dialog. Stroke presets show
consistent **1:2 thickness previews**; enter any exact width from **1–100 px**.
Text size is independent of line width. Changes to selected objects are reversible.

![Stroke presets and the color picker anchored to their controls](docs/media/05-style.gif)

</details>

### Bring the details forward

<details>
<summary><strong>07 · Turn a selection into a new layer</strong> — copy, paste, enlarge and reposition</summary>

Use **M** to select visible pixels, then **Ctrl+J** to lift them into a new image
layer. Or copy with Ctrl+C and paste with Ctrl+V. The selection includes visible
annotations; the original layers remain intact. Images copied from other apps can
also be pasted directly as layers.

![Selecting a metric, copying it to a new layer and enlarging it with border and shadow](docs/media/03-detail.gif)

</details>

<details>
<summary><strong>08 · Borders and shadows</strong> — live, adjustable effects for image layers</summary>

Set border color and width, then tune shadow opacity, blur and offset. Changes
appear immediately. Image layers preserve their proportions when resized, and
all effects are retained in the project and rendered in PNG and clipboard output.

![Live changes to image-layer border width, shadow blur, opacity and offset](docs/media/06-effects.gif)

</details>

<details>
<summary><strong>09 · Pixel-precise geometry</strong> — X, Y, width, height and eight resize handles</summary>

Open **Position and size** to enter exact values with live preview. Images and
text keep their aspect ratio. A continuous edit to one property forms one undo
step; invalid values leave the last valid result intact.

![Editing numeric object position and dimensions, then resizing with an on-canvas handle](docs/media/09-precision.gif)

</details>

<details>
<summary><strong>10 · Snapping and alignment guides</strong> — edges, centers and a temporary free-move override</summary>

Press **S** to toggle snapping to visible objects and the image area. Hold **Alt**
while dragging to move freely. Guides appear only during the move and never become
part of the exported image.

![Moving a text object into alignment with on-canvas snapping guides](docs/media/10-snapping.gif)

</details>

### Stay in control of every layer

<details>
<summary><strong>11 · A proper layer stack</strong> — selection, inline renaming, drag reordering and visibility</summary>

Click to select one layer, Ctrl-click to toggle additional layers, or Shift-click
to select a range. Double-click a name or press **F2** to rename it in place.
Drag a row to reorder it: insertion guides show the target, and the list scrolls
near its edges. The eye icon hides a layer without deleting it.
The padlock protects a layer from moving, resizing, renaming, reordering and
deletion. Locked layers are skipped when clicking the canvas; select their row
to unlock them. You can still toggle visibility or make an unlocked duplicate.
Locks support undo/redo and persist in projects and recovery.

The original screenshot or opened image starts as a **Background** layer. You can
select, move, resize, hide, duplicate, reorder, rename, or delete it like any other
image layer. Moving or deleting it reveals transparency while the canvas keeps its
size. A checkerboard makes transparent areas visible in the editor, including
partly transparent pixels; it is never included in exported or copied images.
Existing projects gain this layer automatically when opened.

![Layer selection, inline renaming, drag-and-drop insertion guides and visibility controls](docs/media/07-layers.gif)

</details>

<details>
<summary><strong>12 · Work with groups</strong> — multi-selection, duplication, alignment and deletion</summary>

Move selected objects together, duplicate the group with **Ctrl+D**, and align
its edges or centers. Group deletion and duplication are single undo steps.

![Selecting multiple layers, duplicating them, aligning them and undoing a group deletion](docs/media/08-groups.gif)

</details>

<details>
<summary><strong>13 · Object actions at your pointer</strong> — a focused right-click menu</summary>

Right-click an object to duplicate it, move it forward or backward, delete it or
edit its text. Right-clicking a selected group member preserves the multi-selection.

![The actual object context menu, followed by duplication and undo](docs/media/22-object-actions.gif)

</details>

<details>
<summary><strong>14 · A workspace that makes room</strong> — zoom, pan, collapsible panels and a resizable inspector</summary>

Zoom around the pointer with **Ctrl+wheel**, pan with **Space+drag** or the middle
mouse button, and press **0** to fit the image. F8/F9 toggle the tool and layer
panels; Ctrl+F6 toggles both. Tab and Shift+Tab navigate controls; F6 focuses the
canvas. Resize the layer sidebar by dragging its divider. The layer panel opens
automatically when you add your first annotation. Drag the divider between layers
and properties to resize them; each section scrolls independently.

![Zooming, panning, hiding both sidebars and resizing the layer inspector](docs/media/11-workspace.gif)

![Scrolling a 25-layer stack while image effects retain their space, including in a compact window](docs/media/23-layer-space.gif)

</details>

### Share the result. Keep the work.

<details>
<summary><strong>15 · Editable projects</strong> — save and reopen the original, crop and every layer</summary>

Edits save automatically in the background. A saved screenshot gets an editable
sidecar, for example `Screenshot.png.untushot`, beside the image. Captures without
a filename get a uniquely named `.untushot` project in **Pictures/Screenshots**
(or your chosen export folder). Existing named projects save in place.

Opening a screenshot restores its matching sidecar, including individual layers
and the crop. Switching captures or closing the app finishes saving without a
project-save prompt. **Save project as** remains available for a separate copy.
Sidecars contain the original image, including cropped or covered content;
export the PNG when sharing. PNG exports remain explicit and are not rewritten
by background editing. Conflicting or unwritable destinations are reported and
never silently discarded.

![Automatically saving editable sidecars and reopening a screenshot with its layers](docs/media/12-projects.gif)

</details>

<details>
<summary><strong>16 · PNG and clipboard output</strong> — clear destinations and separate save states</summary>

Copy the rendered image or export a PNG. Open text and numeric edits are applied
first. **Image export, editable project and autosave have independent status
indicators**, so you can tell exactly what is saved. Opening an image never
silently makes its original path an overwrite target.

![Copying an image, exporting a PNG and inspecting the independent save states](docs/media/13-sharing.gif)

Keep UntuShot running until you paste, unless a clipboard manager retains the
image. Hiding the window to the tray is fine.

</details>

<details>
<summary><strong>17 · Session recovery</strong> — automatic background saving with confirmed status</summary>

Recovery files preserve the original image and editable state. “Automatically
saved” appears only after the write succeeds. An unlocked saved session can be restored
on the next start; active sessions are protected by locks. Automatic editable
saves remain available after switching screenshots, and the last session keeps
its autosave destination across restarts.

![Saving a recovery file and restoring all annotations from it](docs/media/17-recovery.gif)

</details>

### Keep the workflow moving

<details>
<summary><strong>18 · Recent screenshots</strong> — a collapsible history below the canvas</summary>

Browse up to **60 recently modified PNG/JPEG images** in your screenshot folder.
Previews load in the background. Opening a capture preserves the original; the
history retains your scroll position as files are added or refreshed.

![Expanding and collapsing screenshot history and opening a recent image](docs/media/14-history.gif)

</details>

<details>
<summary><strong>19 · Multi-image walkthroughs</strong> — compose a flow from several screenshots</summary>

Use **Ctrl+I** or the history context menu to append an image on the right.
The canvas grows with a transparent gap; the original and appended images become
editable layers. Existing annotations remain separate. Undo reverses the append
and the canvas expansion together.

![Combining three screenshots into an editable horizontal walkthrough](docs/media/15-composition.gif)

</details>

<details>
<summary><strong>20 · Full-page image import</strong> — a scrollable preview for long browser screenshots</summary>

Capture and copy the page in your existing browser session, then use **Import
web page**. Check the preview at fit-to-width or 100%, scroll to the bottom and
open the full-resolution image in the editor. UntuShot imports the image;
it does not automatically control or scroll your browser tab.

![Pasting a long page image, inspecting it at full size and scrolling to the page end](docs/media/16-web-pages.gif)

</details>

<details>
<summary><strong>21 · Native appearance and four languages</strong> — your desktop's theme, accent and language</summary>

GTK controls follow the desktop appearance, including light/dark themes and
supported accent colors. The interface automatically chooses **English, German,
French or Spanish**, with English as the fallback.

![The same English interface in light, dark and accent-colored desktop themes](docs/media/18-appearance.gif)

</details>

<details>
<summary><strong>22 · Ready in the tray</strong> — quick capture, delayed capture and desktop shortcuts</summary>

Start a capture from the tray without opening the editor first. On GNOME and
other desktops using the native capture chooser, the menu offers **Take
screenshot**, **Open capture chooser in 3 seconds**, **Open editor** and **Quit**.
The chooser handles region, window and screen selection. Direct grim capture
keeps separate capture modes. **Cancel capture** appears while a capture is
running. On supported GNOME setups,
installation adds **Ctrl+Shift+X**, login autostart and **Open with** for PNG/JPEG.

![Preview of UntuShot's actual tray menu with capture and quit actions](docs/media/21-tray.gif)

The clip shows the application menu on an isolated display. Tray availability,
portal permissions and global shortcuts depend on the desktop environment.

</details>

## Your desktop, your language

| Interface language | Recognized locale examples |
| --- | --- |
| English | `en_US`, `en_GB` |
| Deutsch | `de_DE`, `de_AT`, `de_CH` |
| Français | `fr_FR`, `fr_CA` |
| Español | `es_ES`, `es_MX` |

UntuShot checks `LANGUAGE` (including preference lists), then `LC_ALL`,
`LC_MESSAGES` and `LANG`. Regional variants select the matching language;
unsupported locales fall back to English. Translations are embedded in the binary.
Your text, layer names and file paths are never translated.

To try a language in a separate demo window:

```sh
LANGUAGE=en untushot --demo
LANGUAGE=de untushot --demo
LANGUAGE=fr untushot --demo
LANGUAGE=es untushot --demo
```

The running background instance keeps the language it started with. Fully quit
UntuShot, including the tray, and restart it after changing your system language.
This README and all feature-tour GIFs use English.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Capture from the desktop¹ / new capture in the editor | `Ctrl+Shift+X` / `Ctrl+N` |
| Move objects / select pixels / crop | `V` / `M` / `1` |
| Fill a connected area with the current color | `F`, then click the area |
| Clear selected pixels to transparency | `Delete` or `Backspace` with the pixel selection tool (`M`) |
| Pen / line / arrow / rectangle / ellipse / highlighter / redact / text | `2` through `9` |
| Copy pixels to a new layer / paste an image layer | `Ctrl+J` / `Ctrl+V` |
| Import clipboard image with preview / append image on the right | `Ctrl+Shift+V` / `Ctrl+I` |
| Duplicate / rename / delete | `Ctrl+D` / `F2` / `Delete` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Shift+Z` or `Ctrl+Y` |
| Nudge / larger nudge | Arrow keys / `Shift` + arrow keys |
| Zoom / pan / fit image | `Ctrl` + wheel / `Space` + drag / `0` |
| Snap / temporarily bypass snapping | `S` / hold `Alt` |
| Toggle tools / layers / both panels | `F8` / `F9` / `Ctrl+F6` |
| Navigate controls / focus canvas / shortcut help | `Tab` and `Shift+Tab` / `F6` / `F1` |
| Open image or project | `Ctrl+O` |
| Export image / export image as | `Ctrl+S` / `Ctrl+Shift+S` |
| Save editable project / save editable project as | `Ctrl+Alt+S` / `Ctrl+Alt+Shift+S` |
| Apply / cancel the current edit | `Enter` / `Esc` |
| Fullscreen / close window / quit completely | `F11` / `Ctrl+W` / `Ctrl+Q` |

Select pixels with `M`, then use **Delete selection** or press `Delete` to clear
the visible content in that rectangle. Use **Fill** (`F`) and click to fill a
connected area with the current color, including transparent space. **Tolerance**
runs from 0% (exact color) to 100% (all colors); increase it to include similar
colors. Matching compares each pixel with the clicked color, including opacity.
The last tolerance is remembered. Both actions respect the crop, support undo/redo,
and are saved in editable projects. Deletions retain the underlying layers; fills
create a new image layer. These operations act on the visible composite, so they
can cover locked layers without changing those layers.

¹ Set up by the supported desktop integration; other desktops can bind the same
command manually. Closing the window quits UntuShot by default. Enable **Keep running
when the window closes** in the application menu to keep tray capture shortcuts
active. **Quit UntuShot** or Ctrl+Q always exits completely.

## A few useful commands

```sh
untushot --capture region --delay 3   # Prepare, capture, select, annotate
untushot --capture full              # Capture the full source
untushot --capture system            # Use the desktop portal's selection
untushot --backend grim              # Direct capture on supported compositors
untushot --backend portal            # Use the desktop portal
untushot --list-monitors             # Inspect monitor IDs and geometry
untushot --open image.png            # Edit an existing image
untushot --background                # Start in the tray
untushot --status                    # Query the background instance
untushot --quit                      # Save the session and quit
```

## Built to keep your work editable

- **100 document undo steps**, with a separate history while editing text.
- **Original image retained**; PNG and clipboard render the finished composition.
- **Atomic saves** for projects and recovery files.
- **Shared rendering** for preview and export, with bounded preview caches.
- **No browser runtime**: Rust, GTK 3 and Cairo handle the editor.

Automated checks cover text editing, layers, projects, clipboard transport,
recovery, rendering, locale selection and a 30-layer session with 140 document
changes followed by 100 undo and 100 redo steps. Real mixed-DPI monitor and
hotplug acceptance remains a separate hardware check.

Automatic browser-tab capture, timed capture sequences and GTK4 migration remain
future work. See the [development guide](docs/DEVELOPMENT.md) for tests, architecture,
limits and how to regenerate the GIFs. The previous detailed German notes are
preserved in the [technical reference](docs/handbook-de.md).

---

**MIT licensed.** See [LICENSE](LICENSE). Inspired by the screenshot-and-annotate
workflow popularized by Flameshot; an independent implementation.
