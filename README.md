# comic-tools

Two small command-line tools for converting comic archives and cleaning junk images out of them.

- **`cbr2cbz`** — convert `.cbr` (RAR) comics to `.cbz` (ZIP, stored) next to the originals.
- **`cbz-clean`** — scan existing `.cbz` comics for oddly named or oddly sized images (scene-group ads, watermarks) and remove them after asking.
- **`comics-gui`** — ttkbootstrap-themed Tkinter window front end for both tools, with image previews for cleanup prompts.

`cbz-clean` remembers `always remove` choices in a shared config, so an image you mark once is dropped automatically later.

## Requirements

- Python 3.11 or newer (uses `tomllib`)
- `unrar` on `PATH` for `.cbr` conversion
- `xdg-open` (Linux) / `open` (macOS) for the `v`iew option
- Tkinter for `comics-gui`
- Pillow for `comics-gui` image previews (`pip install pillow` / Void: `python3-Pillow`)
- ttkbootstrap for `comics-gui` theming and dialogs (`pip install ttkbootstrap`)
- jeepney for `comics-gui`'s native XDG desktop-portal folder picker on Linux (`pip install jeepney` / Void: `python3-jeepney`); without it, `comics-gui` falls back to `kdialog`, `zenity`, or its built-in chooser

Optional add-ons for `comics-gui` previews: `python3-pillow-avif` and `python3-pillow-jxl`.

## Install

Copy the scripts somewhere on your `PATH` and make them executable. Keep all three in the same folder so `comics-gui` can load `cbr2cbz` and `cbz-clean` from beside itself:

```sh
cp comics-gui cbr2cbz cbz-clean ~/.local/bin/
chmod +x ~/.local/bin/cbr2cbz ~/.local/bin/cbz-clean ~/.local/bin/comics-gui
```

## cbr2cbz

```sh
cbr2cbz [options] [files...]
```

With no file arguments it converts every `*.cbr` in the current directory. Output is written next to each input as `<name>.cbz` and your originals are left alone. `.cbr` files that are really ZIPs are copied as-is.

Options:

- `-h`, `--help` — show usage and exit.
- `-j N`, `--jobs N` — convert up to N files at once (default: 4 or CPU count). Use `-j 1` on spinning disks or NAS.
- `-f`, `--force` — overwrite an existing `.cbz` instead of skipping it.

After converting, if run from an interactive terminal, it offers to check the new `.cbz` files with `cbz-clean` (when `cbz-clean` is on `PATH` or next to `cbr2cbz`).

Other behavior:

- Writes to a `.part` file and atomically replaces the `.cbz` only after verifying the archive.
- Skips hidden files, `__MACOSX`, `Thumbs.db`, `desktop.ini`, and `.nfo`/`.sfv`/`.url` files; keeps `ComicInfo.xml`.
- If two inputs would produce the same output name (e.g. `Foo.cbr` and `Foo.CBR`), both are reported as failed and you're asked to rename one.
- A failed file doesn't stop the run; exit status is non-zero if anything failed.

## cbz-clean

```sh
cbz-clean [options] [files...]
```

Scans existing `.cbz` files. With no arguments it checks every `*.cbz` in the current directory. Must be run from an interactive terminal unless using `--dry-run`.

It flags images for two reasons and shows why in the prompt (e.g. `[odd name]`, `[odd size, 800x600]`, or `[odd name and size, ...]`):

- **Odd name** — the filename doesn't match the pattern most images share (for example `zWater.jpg` among `Comic 001-0000.jpg` pages).
- **Odd size** — height is more than 25% off the book's typical page, or width/height shape is more than 15% off. Double-page spreads at normal height are allowed; if more than a quarter of the pages look odd-sized, size checking is skipped for that book. Reads JPEG, PNG, GIF, BMP, WebP and AVIF without extra packages; JXL is checked by name only.

Prompt:

```
'a.cbz: zWater.jpg [odd name, 800x1200]' (732 KB) [K]eep, [r]emove, [a]lways remove this image, always remove this [n]ame, [v]iew, [q]uit?
```

- `k` or Enter keeps the image.
- `r` leaves it out of the archive.
- `a` leaves it out and remembers its hash (only that image, even if it later has a normal page name).
- `n` leaves it out and remembers the basename for odd images.
- `v` opens the image in your default viewer.
- `q` or Ctrl-C stops without changing the current book.

Options:

- `-h`, `--help` — show usage and exit.
- `-n`, `--dry-run` — list what would be flagged or removed; changes nothing and works non-interactively.

Other behavior:

- Only rewrites an archive if you choose `r`, `a` or `n` for something; shows progress while rewriting and verifying.
- Preserves internal file paths, zip comment, file permissions and symlinks (rewrites the target, not the link).
- Refuses to remove every image in an archive.
- Rewrites only the `[always_remove]` section of the config, leaving other settings and comments alone.

## comics-gui

```sh
comics-gui [folder]
```

Graphical front end for `cbr2cbz` and `cbz-clean` using a ttkbootstrap theme (`darkly`). Pick a folder (or pass one as an argument) and choose **Convert CBR to CBZ** or **Clean up CBZ**. The folder picker uses the desktop's XDG portal via `jeepney` when available, then `kdialog`/`zenity`, then a built-in fallback chooser.

Options:

- **Include subfolders** — search the chosen folder recursively.
- **Overwrite existing .cbz** — same as `cbr2cbz --force`.
- **Keep .bak when cleaning** — saves a `.bak` copy before rewriting a `.cbz` (on by default; removed if the file wasn't changed).

Cleanup prompts show a preview of the flagged image with **Keep (K)**, **Remove (R)**, **Always remove this image (A)** and **Always remove this name (N)** buttons or keyboard keys. **Stop** cancels; the current file is left unchanged. Output and progress appear in the log pane.

## Config

Saved preferences live in:

```
${XDG_CONFIG_HOME:-~/.config}/cbr2cbz/config.toml
```

```toml
# Images to drop without asking (names match basenames, case-insensitive)
[always_remove]
names = ["zwater.jpg"]
hashes = []
```

In `cbz-clean`, answering `a` saves the image's hash and `n` saves its basename. You can edit the file by hand to add names (e.g. `"zzzdqzzz.jpg"`) or remove entries.
