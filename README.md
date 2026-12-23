# comic-tools

Two small command-line tools for converting comic archives and cleaning junk images out of them.

- **`cbr2cbz`** — convert `.cbr` (RAR) comics to `.cbz` (ZIP, stored) next to the originals.
- **`cbz-clean`** — scan existing `.cbz` comics for oddly named images (scene-group ads, watermarks) and remove them after asking.

Both share the same `always remove` config, so an image you mark once is dropped automatically later.

## Requirements

- Python 3.11 or newer (uses `tomllib`)
- `unrar` on `PATH` for `.cbr` conversion
- `xdg-open` (Linux) / `open` (macOS) for the `v`iew option

## Install

Copy the scripts somewhere on your `PATH` and make them executable:

```sh
cp cbr2cbz cbz-clean ~/.local/bin/
chmod +x ~/.local/bin/cbr2cbz ~/.local/bin/cbz-clean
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
- `-a`, `--ask` — one comic at a time; prompt about images whose names don't match the page-naming pattern.

```
a.cbr: odd one out 'zWater.jpg' (732 KB) [K]eep, [r]emove, [a]lways remove, [v]iew?
```

- `k` or Enter keeps the image.
- `r` leaves it out of the new `.cbz`.
- `a` leaves it out and remembers it in `config.toml` for future runs and files.
- `v` opens the image in your default viewer.

Other behavior:

- Writes to a `.part` file and atomically replaces the `.cbz` only after verifying the archive.
- Skips hidden files, `__MACOSX`, `Thumbs.db`, `desktop.ini`, and `.nfo`/`.sfv`/`.url` files; keeps `ComicInfo.xml`.
- If two inputs would produce the same output name (e.g. `Foo.cbr` and `Foo.CBR`), both are reported as failed and you're asked to rename one.
- A failed file doesn't stop the run; exit status is non-zero if anything failed.

## cbz-clean

```sh
cbz-clean [files...]
```

Same odd-image check as `cbr2cbz --ask`, but runs against existing `.cbz` files. With no arguments it checks every `*.cbz` in the current directory. Must be run from an interactive terminal.

There are no flags beyond `-h`/`--help`; pass specific `.cbz` files or let it use the current directory.

It finds the filename pattern most images share and asks about the ones that don't (for example `zWater.jpg` among `Comic 001-0000.jpg` pages). Identical prompts, choices, and viewer option as above.

- Only rewrites an archive if you choose `r` or `a` for something; shows progress while rewriting and verifying.
- Preserves the archive's internal file paths.
- Refuses to remove every image in an archive.
- Matches `always remove` entries by image basename or SHA-256.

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

Whenever you answer `a` in either tool, the image's basename and hash are added and saved atomically. You can edit the file by hand to add names (e.g. `"zzzdqzzz.jpg"`) or remove entries.
