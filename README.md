# Filter Curve Digitizer

> **Python v1.4.0:** [Download the complete source ZIP](https://github.com/crinconlab/filter-curve-digitizer/archive/refs/tags/v1.4.0.zip) · [Installation instructions: Windows, macOS and Linux](#run-from-python-source-windows-macos-or-linux)
>
> **Versión Python v1.4.0:** [Descargar el código completo en ZIP](https://github.com/crinconlab/filter-curve-digitizer/archive/refs/tags/v1.4.0.zip) · [Instrucciones de instalación en español](#español-descargar-e-instalar-la-versión-python)

**Version 1.4.0 · Windows via Python, macOS Intel / Apple Silicon, Linux x86_64 AppImage · Python source**

> **Windows:** The standalone EXE download is temporarily suspended. [Install from Python source instead](#run-from-python-source-windows-macos-or-linux).
>
> **Windows (ES):** La descarga del EXE está suspendida temporalmente. [Instala la versión Python](#español-descargar-e-instalar-la-versión-python).

Digitize colour-coded filter transmission curves from manufacturers' charts, then export wavelength and transmission data for PixInsight FilterManager or Siril SPCC.

The application exports CSV definitions for **PixInsight FilterManager** and JSON definitions intended for **Siril's SPCC filter database**.

Developed by **Carlos Rincón**, a PixInsight CPD. Filter Curve Digitizer is an independent application; CPD status is background about its developer, not PixInsight certification or endorsement of this program. Inspired by the filter digitization workflow shared by Sweetman Astrophotography.

**[Code signing policy](docs/CODE_SIGNING.md)** · [Privacy policy](docs/PRIVACY.md) · [Removal instructions](docs/UNINSTALL.md). The free SignPath Foundation application was declined on 25 November 2026 because the project does not yet meet the program's public visibility and track-record requirements. This signing route is closed for now; no paid signing plan will be pursued. Existing releases remain unsigned and the optional signing integration remains disabled.

> **Status:** The Windows executable and CSV/JSON file generation have been tested with an Astronomik CLS transmission chart. The Siril JSON has **not yet been verified by importing it into Siril**. This is a digitization utility, not a spectrophotometer; extracted values are approximations of the source graphic.

## Security notice

> [!IMPORTANT]
> **Unsigned applications (Windows and macOS)**
>
> Filter Curve Digitizer is currently distributed without developer code signing or Apple notarization. On first launch, the operating system may warn that the developer cannot be verified or that the publisher is unknown. This warning does not by itself indicate malware, but the software's origin has not been authenticated through the operating system's signing process.
>
> **Only continue if you trust the source and downloaded the application from this project's GitHub repository.**
>
> **macOS:** First try opening `Filter Curve Digitizer.app`. If blocked, open **System Settings → Privacy & Security** and look for **Open Anyway** near the blocked app notice. Confirm the prompt. The wording and availability depend on your macOS version. Do not disable Gatekeeper globally.
>
> **Windows:** The standalone EXE download is temporarily suspended. If you already have the unsigned executable, SmartScreen may report an unknown publisher. Do not disable SmartScreen or bypass a security warning. Use the Python installation instructions below.

## Contents

- [Security notice](#security-notice)
- [Download and installation](#download-and-installation)
- [Python source: download and setup](#run-from-python-source-windows-macos-or-linux)
- [Python: instrucciones en español](#español-descargar-e-instalar-la-versión-python)
- [Quick start: the seven clicks](#quick-start-the-seven-clicks)
- [Understanding calibration](#understanding-calibration)
- [Controls and prompts](#controls-and-prompts)
- [Example: Astronomik CLS](#example-astronomik-cls)
- [Checking extraction quality](#checking-extraction-quality)
- [Exporting to PixInsight](#exporting-to-pixinsight)
- [Exporting to Siril](#exporting-to-siril)
- [Troubleshooting](#troubleshooting)
- [Limitations and data quality](#limitations-and-data-quality)
- [Building the Windows executable](#building-the-windows-executable)
- [Credits, license and changelog](#credits-license-and-changelog)

## Download and installation

For macOS and Linux, download the appropriate asset from [GitHub Releases](https://github.com/crinconlab/filter-curve-digitizer/releases). Use the version and architecture matching your computer. See [v1.4 release notes](.github/RELEASE_NOTES_v1.4.md) for changes and limitations.

| Platform | v1.4 download |
| --- | --- |
| Windows (x64) | Standalone EXE download temporarily suspended. [Install from Python source](#run-from-python-source-windows-macos-or-linux). |
| macOS Intel | `Filter-Curve-Digitizer-v1.4-macOS-Intel.zip` |
| macOS Apple Silicon / M-series | `Filter-Curve-Digitizer-v1.4-macOS-Apple-Silicon.zip` |
| Linux x86_64 (beta) | `Filter-Curve-Digitizer-v1.4-Linux-x86_64.AppImage` |
| Python source (Windows / macOS / Linux) | [Complete v1.4.0 source ZIP](https://github.com/crinconlab/filter-curve-digitizer/archive/refs/tags/v1.4.0.zip) · [Setup instructions](#run-from-python-source-windows-macos-or-linux) |

**Windows:** Use the [Python source installation instructions](#run-from-python-source-windows-macos-or-linux) while the standalone EXE download is suspended.

**macOS:** Extract the ZIP, then open `Filter Curve Digitizer.app`. Select Intel or Apple Silicon according to your processor. The application is not notarized; follow the Security notice if macOS blocks it.

**Linux (beta):** Use the single AppImage. In a terminal, from its containing folder:

```bash
chmod +x Filter-Curve-Digitizer-v1.4-Linux-x86_64.AppImage
./Filter-Curve-Digitizer-v1.4-Linux-x86_64.AppImage
```

A corresponding `.AppImage.sha256` checksum is also distributed. Some Linux distributions may require additional runtime libraries; compatibility beyond tested environments is not guaranteed. No separate `.tar.gz` Linux package is planned for v1.4.

### Version checks and update downloads

From **Help → Check for updates…**, the app checks GitHub for newer **stable** Releases; prereleases are excluded. By default it also checks periodically after opening (at most once every 24 hours). Disable the automatic option in the Help menu if preferred.

When a newer stable version has a matching release asset for your system, the app can download it directly to your Downloads folder. It checks the HTTPS certificate and requires a matching SHA-256 digest from GitHub's release asset metadata. The downloaded file is **never automatically installed or executed**. If no compatible asset is available, a link to Releases is offered instead. This capability has not yet undergone a full published-release-to-published-release end-to-end test.

### Run from Python source (Windows, macOS or Linux)

**[Download the complete Python source for v1.4.0 (ZIP)](https://github.com/crinconlab/filter-curve-digitizer/archive/refs/tags/v1.4.0.zip)** · [Browse this release's source](https://github.com/crinconlab/filter-curve-digitizer/tree/v1.4.0)

This download is the complete project at the published **v1.4.0** tag, rather than the changing development branch. Extract the ZIP and open a terminal in the extracted `filter-curve-digitizer-1.4.0` folder. Keep `Filter_Curve_Digitizer.py`, `update_download.py` and `requirements.txt` together; downloading only the main `.py` file is not enough.

Use **Python 3.12 with Tkinter**, the Python version used for the release builds. The dependencies are **NumPy, Pillow and certifi**, installed from the included `requirements.txt`. An internet connection is needed to install them. The commands below create a separate environment for this project and do not require activating it.

**Windows — Command Prompt or PowerShell:**

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m tkinter
.venv\Scripts\python.exe Filter_Curve_Digitizer.py
```

**macOS or Linux — Terminal:**

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m tkinter
.venv/bin/python Filter_Curve_Digitizer.py
```

The Tkinter check opens a small test window; close it before launching the digitizer. If `py -3.12` or `python3.12` is not found, install Python 3.12 first. Tkinter is provided by the Python installation or your operating system's package manager, not by pip. On Linux, the matching Tkinter and venv packages may need to be installed separately. On macOS, use a Python installation with working Tk support.

**Windows antivirus review (23 November 2026):** Some engines still flag the v1.4 Windows EXE. Microsoft has reviewed that exact executable (SHA-256 `80d87fca701f50c53dcbe9245ffeda7a35538dc255995df14ab06a2f70dd8e64`), classified it as **Not malware** and removed its detection; other vendor reviews remain pending. Running from Python avoids the compiled one-file EXE packaging, but is **not a guarantee of safety** or a reason to bypass security warnings.

The Python source has the same optional GitHub version checks and user-initiated update downloads as the desktop application. See [Version checks and update downloads](#version-checks-and-update-downloads). Dependencies in this release are not version-pinned; a later installation may resolve different dependency versions.

#### Español: descargar e instalar la versión Python

 Descarga el [ZIP completo de v1.4.0](https://github.com/crinconlab/filter-curve-digitizer/archive/refs/tags/v1.4.0.zip), extráelo y abre una terminal dentro de `filter-curve-digitizer-1.4.0`. Conserva juntos el archivo principal, `update_download.py` y `requirements.txt`. Necesitas **Python 3.12 con Tkinter**. Ejecuta, en orden, los cuatro comandos de tu sistema indicados arriba: crean un entorno separado, instalan NumPy, Pillow y certifi, comprueban Tkinter y abren la aplicación. Cierra la ventana de prueba de Tkinter antes del último comando. No hace falta activar el entorno. Si falta Tkinter, instálalo mediante tu distribución de Python o el gestor de paquetes del sistema, no con pip. La alternativa Python evita el empaquetado del EXE, pero no garantiza por sí sola que el programa sea seguro. Microsoft ha retirado su detección del EXE; las revisiones de otros fabricantes siguen pendientes.

Supported input file types: PNG, JPEG, WEBP, BMP, and TIFF.

## Quick start: the seven clicks

1. Click **Open image…** and select a transmission plot.
2. Set **X reference 1 (nm)** and **X reference 2 (nm)** to two *labeled wavelength ticks* you can identify unambiguously, for example **400** and **700**. Set **Y reference 1 (%)** and **Y reference 2 (%)**, usually **0** and **100**. Set **Step (nm)**, typically **1**.
3. Follow the seven prompts and click on the image **in this exact order**:

| Click | On-screen prompt | What to click |
| --- | --- | --- |
| 1 | `Click exactly on the X-axis tick corresponding to X Reference 1.` | The **400 nm** tick if X reference 1 = 400. |
| 2 | `Click exactly on the X-axis tick corresponding to X Reference 2.` | The **700 nm** tick if X reference 2 = 700. |
| 3 | `Click on the Y-axis tick corresponding to Y Reference 1.` | The **0%** line/tick if Y reference 1 = 0. |
| 4 | `Click on the Y-axis tick corresponding to Y Reference 2.` | The **100%** line/tick if Y reference 2 = 100. |
| 5 | `Click the LEFT boundary of the plot area to digitize.` | Left edge of the **actual plotted data area**, which can be left of the 400 nm reference. |
| 6 | `Click the RIGHT boundary of the plot area to digitize.` | Right edge of the plotted data area, even if it differs from reference 2. |
| 7 | `Click the transmission curve to sample its color.` | A clear, saturated part of the **target curve**, not a grid line, text, or secondary plotted curve. |

4. Click **Extract curve**.
5. **Inspect the continuous green line** over the original curve. If it follows the wrong line, reset and try again, or adjust **Color tolerance** and extract again.
6. Click **CSV PixInsight…**, **JSON Siril…**, and/or **Save overlay…**.

**Important:** X reference values are calibration markers, **not** the start/end of the export. Clicks 5 and 6 independently delimit the portion of the image to digitize.

### Visual walkthrough

The example below uses an **original demonstration transmission plot**, created for this project. It does not reproduce a manufacturer's published chart.

**Step 1 — Calibrate the plot and select the curve.** The screenshot shows the X-axis reference ticks (400 and 750 nm), the Y-axis references (0% and 100%), the left and right plot boundaries, and the sampled red curve. The blue marks indicate the calibration clicks.

![Filter Curve Digitizer: seven calibration clicks on an original demonstration plot](docs/images/calibration-example.jpg)

**Step 2 — Extract and inspect the result.** The continuous **green line** follows the original **red transmission curve**. Compare the rising and falling edges, passband plateaus, and baseline before exporting.

![Filter Curve Digitizer: green extracted transmission curve overlaid on the red demonstration curve](docs/images/extraction-overlay.jpg)

These screenshots demonstrate the Windows v1.3b interface. The illustrated filter is **synthetic** and its shape is for software testing and instruction, not a commercial filter specification.


## Understanding calibration

The horizontal axis is assumed to be **linear in wavelength**. Two known tick positions let the application convert every horizontal pixel position to wavelength:

```text
wavelength(x) = reference1_nm
              + (x - reference1_pixel)
              * (reference2_nm - reference1_nm)
              / (reference2_pixel - reference1_pixel)
```

For example, you may click the 400 nm and 700 nm ticks to establish the scale, then set the plot's left boundary at approximately 360 nm. The application **extrapolates the X scale** from the reference ticks, and samples the visible graph over the selected width.

The two Y reference clicks similarly map vertical pixel positions to transmission percentages; they need not be at the same X position as the wavelength reference clicks.

**Extrapolating an axis does not create missing data.** The graph must actually contain the curve within the chosen boundaries. The program cannot infer transmission beyond the image.

For best results, click the center of each tick/line accurately. Reference ticks should be sufficiently far apart (the program requires at least 50 source-image pixels between the X references and between the Y references).

## Controls and prompts

| Control | Purpose |
| --- | --- |
| **Open image…** | Load a source graph; resets calibration. |
| **Reset calibration** | Clear the seven clicks and start again. |
| **Extract curve** | Trace matching colored pixels and calculate transmission samples. |
| **CSV PixInsight…** | Save a PixInsight FilterManager CSV definition. |
| **JSON Siril…** | Save a JSON filter definition intended for Siril SPCC. |
| **Save overlay…** | Save the source image with the extracted curve drawn in green. |
| **Name** | Filter name included in exported files. Initially taken from the image filename. |
| **X reference 1 / 2 (nm)** | Wavelength values of the first two X ticks clicked; not export bounds. |
| **Y reference 1 / 2 (%)** | Transmission percentages of the Y ticks clicked. |
| **Step (nm)** | Approximate spectral spacing of exported samples, typically 1 nm. The exact visible end point may be included as one extra sample. |
| **Manufacturer (Siril)** | Manufacturer metadata for the JSON file. |
| **Type** | `OSC_FILTER` or `MONO_FILTER` for the JSON metadata. |
| **Mono channel** | `LUM`, `RED`, `GREEN`, or `BLUE` when type is `MONO_FILTER`. |
| **Color tolerance** | How far pixel colors may differ from the sampled curve color. Lower is stricter; higher is more permissive. |

After the seventh click, the application prompts you to extract the curve and **check the green overlay**. The status line reports the wavelength interval, number of exported points, and proportion of image columns in which matching colored pixels were detected. The detection percentage is **not** a scientific accuracy score.

## Example: Astronomik CLS

A worked example using an Astronomik CLS manufacturer's transmission graphic:

- **X reference 1:** `400` nm; click its tick.
- **X reference 2:** `700` nm; click its tick.
- **Y reference 1:** `0`%; click the baseline.
- **Y reference 2:** `100`%; click the upper horizontal reference.
- **Step:** `1` nm.
- **Left plot boundary:** the left edge of the visible axes (approximately 360 nm on this image).
- **Right plot boundary:** the right edge (approximately 700 nm on this image).
- **Color sample:** a red part of the transmission line.

Click **Extract curve** and compare the green overlay with the red line. On the example tested, the first high-transmission band is around **450–540 nm**, while the second rises near **635–640 nm** and continues to the right edge of the chart. These are approximate readings of that particular image, not certified filter specifications.

The image has other colored lines marking spectral references: make sure you select the **red transmission curve**. Save the overlay for review before exporting.

## Checking extraction quality

The extraction searches the selected plot area for pixels similar in color to the sampled curve. If some columns have no matching pixels, short gaps can be interpolated; larger gaps are handled as low/zero transmission. This makes **visual verification essential**.

Check especially:

- Rising and falling edges of each passband.
- Peaks, plateaus, and narrow notches.
- Regions close to the zero-transmission baseline.
- Crossings with grid lines, labels or other colored curves.
- The left and right borders of the selected plot.

The green overlay is **three pixels wide** in the source image. Use **Save overlay…** if you want to share the verification image.

Do **not** assume that a high detected-column percentage means the spectrum is accurate.

## Exporting to PixInsight

1. After verifying the overlay, click **CSV PixInsight…**.
2. Save the file (default prefix `FilterManager_`).
3. In **PixInsight**, open **FilterManager** and use **Merge CSV filter definitions**.
4. Check that the imported filter name and spectral response are correct before using it for color calibration.

The generated CSV contains the records `type`, `name`, `channel`, `wavelength` and `transmission`. Transmission is a normalized fraction **0–1**, not a percentage 0–100. The filter is written as `channel,L` by this version.

**Validation status:** CSV export has been tested; verify the import and intended behavior in your installed PixInsight version.

## Exporting to Siril

1. Set the **Manufacturer**, **Type**, and (if relevant) **Mono channel**.
2. After verifying the overlay, click **JSON Siril…**.
3. Save the file (default prefix `Siril_`).
4. The JSON is a **filter definition intended for Siril's local SPCC filter database**. It is **not an automatic importer**. Follow Siril's documentation for your installed version to determine whether/how a custom filter definition can be added, then verify that Siril recognizes it.

The JSON contains the filter name/model, type, quality and source metadata, wavelengths in **nm**, and normalized transmission values **0–1**.

**Important:** The JSON's structure and values have been checked, but **successful import into Siril has not yet been demonstrated**. Do not assume interoperability until tested. For narrowband or multiband filters, consider whether Siril's dedicated narrowband calibration workflow is more appropriate.

## Troubleshooting

**The X positions or passbands are shifted.**  
Make sure X reference 1/2 match the **actual ticks you click** (for example 400/700). The first two clicks are **not** the plot boundaries. Set the visible plot edges separately in clicks 5/6. Reset calibration after any ambiguous click.

**My curve starts/ends too early.**  
Review plot boundary clicks 5 and 6; they govern the export interval. Extrapolation is valid only over image content that exists.

**I see a sharp transmission drop at the edge.**  
Make sure you selected the real plot edge, not an area beyond the plotted curve. Review the overlay at the edge; never interpret an image/extraction artifact as a real optical cutoff.

**Wrong line detected, or the curve looks noisy.**  
Click a saturated portion of the correct line. Lower **Color tolerance**, avoid intersecting colored grid/reference lines, or use a cleaner/cropped source chart. You can re-extract after adjusting tolerance; to choose a different curve color, reset the calibration.

**Not enough curve pixels detected.**  
Confirm the seventh click selected a visibly colored line. Increase tolerance moderately or try a higher-resolution source image.

**Black or white transmission curve — “No color detected”.**  
The current color-based extraction algorithm cannot select achromatic (black, white or gray) curves reliably. Recolor the target curve using an image editor, choosing a saturated color not already used in the plot. Alternatively, upload the original chart to an AI image-editing tool and use this prompt (replace red with another unused color if necessary):

> Recolor only the black or white spectral transmission curve in this graph to pure red (RGB 255, 0, 0). Preserve the exact shape, position, thickness and geometry of the original curve. Do not smooth, interpolate, redraw or modify it. Keep the original image dimensions, aspect ratio, axes, numerical labels, grid lines, wavelength range and transmission scale unchanged. Ensure that no other elements are changed to red. Remove interfering watermarks only if this can be done without altering the curve or calibration marks. The resulting image will be used for numerical spectral transmission curve digitization, so geometrical accuracy and fidelity to the original data are essential.

AI image editing can alter curve geometry or axis labels even when explicitly instructed not to. Compare the edited image against the original before importing it; prefer direct pixel recoloring with an image editor if accuracy cannot be verified. Then calibrate the edited chart, select the recolored curve and inspect the green extraction overlay before exporting.

**The image contains multiple similarly colored curves.**  
The current algorithm selects pixels by color and cannot reliably distinguish overlapping curves of the same color. Crop, isolate or clean the target line before importing the image.

**Nothing happens when I try to export.**  
You must first complete the seven clicks and click **Extract curve**. If the extraction reports an error, resolve it before exporting.

**The program does not start from Python.**  
Check the Python installation, Tkinter support, and install dependencies with `python3 -m pip install -r requirements.txt`.

**Windows warns about an unknown publisher.**  
The standalone executable is unsigned and its download is temporarily suspended. Use the [Python source installation instructions](#run-from-python-source-windows-macos-or-linux) rather than bypassing warnings.

## Limitations and data quality

- The tool digitizes **published curves in images**. It does not measure the filter itself.
- The source graph is assumed to have **linear wavelength and transmission axes**, with correct axes/tick labels.
- The tracing algorithm relies on color separation; antialiasing, compression, background patterns and crossings can affect results.
- It does not reconstruct an invisible or cropped portion of a curve.
- Strongly overlapping curves or grayscale plots may require manual image cleanup.
- Absolute wavelength precision depends on the image resolution and the user's reference clicks.
- Nonzero residuals near 0% transmission may be graphic/digitization artifacts; this version does not automatically remove weak values.
- Output arrays are **digitized approximations**, not independently validated manufacturer measurement tables.
- The JSON compatibility with Siril requires an actual import test.

Please keep source attribution to the manufacturer when sharing digitized data, and respect the copyright/license of the original chart.

## Building the Windows executable

The private repository contains `.github/workflows/windows-exe.yml`. It uses **GitHub Actions, Windows x64, Python 3.12 and Nuitka** to compile a one-file GUI executable, using `Filter_Curve_Digitizer.ico` as the Windows icon.

To create a new build, open **Actions → Build Windows EXE (Nuitka) → Run workflow** and select the correct branch. New pushes to the script, icon, requirements, or workflow can also trigger builds. The resulting ZIP is under **Artifacts** on a successful run. Artifacts are temporary; source commits remain available.

The published v1.4.0 Windows executable remains listed in GitHub Releases, but the standalone EXE download is temporarily suspended on the project website. The recommended installation path on Windows is Python source. An Intel macOS `.app` build is available privately through GitHub Actions.

## Credits, license and changelog

**Developer:** Carlos Rincón · [crinconlab](https://github.com/crinconlab)

**Acknowledgment:** Inspired by the original filter digitization script/workflow shared by **Sweetman Astrophotography**. This application is an independently developed implementation. Attribution wording may be refined before public release.

**License:** MIT; see [LICENSE](LICENSE).

### Changelog

- **v1.4.0:** Guided calibration and highlighted live click prompts; optional update notifications and direct downloads; native Apple Silicon build; Linux AppImage.
- **v1.3b:** English-language user interface; seven-step calibration with independent plot boundaries; continuous 3-pixel green verification overlay; Windows EXE icon support.
- **v1.3 (test):** Separate wavelength reference ticks from the visible plot export range, enabling X-axis interpolation/extrapolation over visible data.
- **v1.2:** CSV output for PixInsight FilterManager and JSON output intended for Siril SPCC.

**Publication status:** The repository is public. See GitHub Releases for available downloads; preview packages in Actions are for testing only.
