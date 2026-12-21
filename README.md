# avese

English | [日本語](README.ja.md)

avese turns 3D data from numerical simulations and measurements into distribution plots, vector plots, contour plots and bird's-eye views. Drop a text file onto the window and the plot appears.

**[User guide with videos](https://o-server.main.jp/avese/)** ・ **[Download](https://github.com/tetsuji16/avese/releases/latest)**

[![avese showing vectors over a distribution plot. Click to open the user guide](site/media/quick.png)](https://o-server.main.jp/avese/#start)

| Distribution | Vectors | Contours |
|:---:|:---:|:---:|
| ![Distribution](site/media/g-dist.png) | ![Vectors](site/media/g-vector.png) | ![Contours](site/media/g-contour.png) |
| **Bird's-eye view** | **Cylindrical** | **Triangular mesh** |
| ![Bird's-eye view](site/media/g-land.png) | ![Cylindrical](site/media/g-cyl.png) | ![Triangular mesh](site/media/g-mesh.png) |

## Get started

1. Download the Windows (x64) ZIP from the [latest release](https://github.com/tetsuji16/avese/releases/latest), extract it and run `avese.exe`. Nothing needs to be installed. On other OSes, [build from source](#build).
2. Drag and drop a data file onto the window. [Sample data](https://o-server.main.jp/avese/samples/samples.zip) is available to try.
3. Switch the plot in the toolbar and press Redraw. Changes in the settings dialog take effect with OK.
4. Save the image with Save. Drop several files together to open Batch Processing, which makes BMP files or an AVI.

Data is text, one data point per line. Separate values with spaces, tabs or commas.

```
# X  Y  Z  U  V
0  0  1.5  0.2  0.1
1  0  1.8  0.3  0.1
```

Column assignment, holes, labels and embedded settings are explained in the [user guide](https://o-server.main.jp/avese/#data).

## Features

- **Data**: grids, triangular meshes (automatic Delaunay), panels. Embedded settings, `IncludeINI`, `Labels`, Shift-JIS and UTF-8.
- **Plan views**: distribution (linear, cubic spline), scatter, panel, vectors, contours. Cartesian and cylindrical coordinates.
- **Bird's-eye view**: surface and grid lines, adjustable viewpoint.
- **Decoration**: axes, grid, ticks, data points, legend, labels, nine color scales (the default is Google's Turbo).
- **Output**: BMP (8-bit, RLE8), PNG, EMF, WMF, uncompressed 8-bit AVI, clipboard (DIB, enhanced metafile). Batch creation of BMP and AVI.
- **GUI**: menus, toolbars, settings dialog, batch processing, label editing, progress display, coordinates in the status bar, drag and drop, INI load and save, built-in help.

The interface switches between Japanese and English automatically. Windows uses the user's regional setting, macOS uses AppleLocale, and Linux and Unix use `LC_ALL`, `LC_MESSAGES` and `LANG`. Anything that is not English is shown in Japanese.

The design is described in [docs/RENDERING.md](docs/RENDERING.md) (Japanese). Pixel-exact agreement with the original is not a goal.

## Command line

```
avese data.txt
avese --render data.txt out.png [--rle] [--ini settings.ini] [--set key=value]...
avese --avi out.avi --fps 10 [--frame-size 320x240] [--ini settings.ini] [--set key=value]... data1.txt data2.txt ...
```

The format of `--render` output follows the extension (`.png`, `.bmp`, `.emf`, `.wmf`).

Loaded point data can be turned into a triangular mesh with Redraw → Generate triangular mesh, or by writing `Mesh AutoCreate` in the data.

## Build

```
cargo build --release
cargo test
```

GitHub Actions builds and tests every pull request on Linux and Windows. To release, raise the version in `Cargo.toml`, add the notes as `.github/release-notes/vX.Y.Z.md` and merge to main: when the tag `vX.Y.Z` does not exist yet, GitHub Actions tests and builds on Windows, then creates the tag and the release with the Windows ZIP and `avese.exe`.

The user guide lives in [site/](site/).

Original samples are not part of this repository. See [README.ja.md](README.ja.md) for how to run the tests that compare against them, for extracting assets from a local copy of the original, and for the list of known differences.

## More from the author / 作者のほかの公開物

The author's other free tools and open-source software are collected at [御サーバー (o-server.main.jp)](https://o-server.main.jp/), including [Markda](https://o-server.main.jp/markda/) (a source-preserving Markdown editor for VS Code), [Omola](https://o-server.main.jp/omola/) (a Modelica workbench on OpenModelica), [simpylink](https://o-server.main.jp/simpylink/) (a block-diagram simulator that generates Python), and [microProject](https://o-server.main.jp/micro-project/) (a Gantt-chart project planner).

作者が無料で公開しているツールとオープンソースソフトは [御サーバー](https://o-server.main.jp/) にまとめています。

## License

[MIT License](LICENSE).

- Assets of the original software are not covered by the MIT license. Do not add the original exe, help, samples or extracted images to this repository (they are in `.gitignore`).
- Fonts such as MS Gothic are not bundled. avese searches the installed fonts at run time and uses a Japanese font.
- General-purpose toolbar icons use [Phosphor Icons](https://phosphoricons.com/) (MIT).
- Contour tracing uses the [contour](https://crates.io/crates/contour) crate, and the Turbo colors use [colorous](https://crates.io/crates/colorous).

---

<sub>avese is a Rust rewrite of AV似非 (a simplified version of AVS). It is not affiliated with the developers of AVS or AV似非.</sub>
