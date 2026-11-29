# 3P EAL Power-Scaling Verification

An interactive Jupyter notebook for assessing **three-photon (3P) fluorescence power scaling** from bead images acquired at different excitation powers. The notebook measures background-corrected bead intensity within a shared region of interest (ROI), converts electro-optic modulator (EOM) settings to calibrated laser powers, and fits a power law to evaluate whether the measurements meet a user-defined saturation criterion.

This tool supports the power-scaling verification step of an effective attenuation length (EAL) measurement protocol. **It does not calculate EAL.**

## Features

- Load multiple 2D grayscale TIFF power scans, a background TIFF, and an EOM-to-power calibration CSV.
- Import scans individually or from a directory containing one subfolder per EOM setting.
- Read EOM settings from supported ScanImage TIFF metadata or, for local Prairie View acquisitions, the associated `PVScan` XML file; manual overrides are available.
- Draw or numerically specify one bead ROI and apply the same coordinates across all scans.
- Measure the mean of the brightest **N pixels** (default: 5) or brightest **X% of ROI pixels** (default: 1%).
- Inspect the selected pixels, background-corrected images, calibration assignments, and log–log fit.
- Select which scans contribute to the fit; export the measurements, figures, settings, and reproducibility data.

## Requirements

- Python 3 with a Jupyter environment (JupyterLab, Jupyter Notebook, or VS Code with the Python and Jupyter extensions).
- A Python kernel with the packages `numpy`, `pandas`, `scipy`, `matplotlib`, `tifffile`, `imagecodecs`, `ipywidgets` (version 8), and `ipympl`.

The notebook's first code cell installs these packages into the active kernel. The next cell enables interactive Matplotlib plots with `%matplotlib widget`. Restart the kernel after installation if requested, then rerun the cells in order. No separate analysis scripts are required.

## Inputs

| Input | Requirements |
| --- | --- |
| Power scans | At least two TIFF images acquired from the same field at different EOM settings; **three or more are recommended** for a meaningful regression assessment. |
| Background | One grayscale TIFF with the same image dimensions as every selected power-scan page. |
| EOM calibration | CSV with numeric `EOM` and `Power_mW` columns; at least two calibration rows with unique EOM values. |

Calibration CSV format:

```csv
EOM,Power_mW
```

Enter measured calibration values below the header, with power in **milliwatts (mW)**. The EOM units must agree with the values detected from metadata or supplied manually. The notebook uses exact EOM matches by default; optional linear interpolation is restricted to the calibrated range. Extrapolation is not supported.

**Image requirements:** Each selected TIFF page must contain one 2D grayscale image. If a TIFF has multiple pages, choose the intended page for each scan and the background; page numbering starts at **0**. All selected pages must have the same dimensions. RGB previews and embedded multidimensional arrays are not analyzed directly.

### Prairie View directory layout

For locally stored Prairie View acquisitions, the notebook can discover one grayscale TIFF per EOM subfolder. A typical structure is:

```text
z=476.20_3Pverification/
├── EOM10/
│   ├── scan_EOM10.xml
│   └── References/
│       └── Ch1-16bit-Reference.tif
├── EOM20/
│   ├── scan_EOM20.xml
│   └── References/
│       └── Ch1-16bit-Reference.tif
└── EOM30/
    ├── scan_EOM30.xml
    └── References/
        └── Ch1-16bit-Reference.tif
```

The names above are illustrative. The **Add folder** control searches subfolders (ordered by EOM when named accordingly), selects the first 2D grayscale TIFF found in each subfolder or its `References/` directory, and skips RGB previews. Inspect the selected filenames before analysis to ensure that they represent the intended scans.

When TIFFs are loaded from **local paths**, the analyzer looks for a corresponding Prairie View `PVScan` XML file in the scan directory or its parent. It reads `laserPower`, selects the requested laser using the one-based **Beam index**, and rounds that value to the nearest integer for calibration matching. For the acquisition convention documented in this notebook, laser 1 corresponds to the 1300 nm beam; confirm the mapping for your microscope. If an XML file is unavailable, the notebook can attempt other supported metadata fields or an `EOM<number>` filename pattern. Files uploaded through the notebook's file picker do not retain directory context for finding a neighboring XML file.

## Usage

1. **Start the notebook.** Open `EAL_Bead_Saturation_Analyzer.ipynb`, select a Python kernel, and run all cells in order. Click **Try demo** to check the interface using synthetic data. The demo should produce a slope near 3; it is not a measurement calibration.
2. **Select the scans.** Use **Add scans** (multiple selections are supported), or paste a local acquisition directory into **Scan folder** and click **Add folder**. For individual large files, use the optional local-path inputs. **Clear scans** resets the scan list.
3. **Provide background and calibration.** Upload one background TIFF and one calibration CSV, or supply their local paths. Click **Load my data**. Local-path fields take precedence over the corresponding uploads when populated.
4. **Confirm acquisition information.** Check the selected TIFF pages, detected EOM values, beam index, calibration mapping, and metadata. Enter a **Manual EOM** value if automatic detection is missing or incorrect.
5. **Select a bead.** In **Display scan**, choose a suitable image. Disable the plot toolbar's pan/zoom tool and drag a rectangle around a single bead; dragging again replaces the ROI. Alternatively enter the `x start`, `x end`, `y start`, and `y end` pixel coordinates and click **Apply coordinates**. End coordinates are **exclusive**.
6. **Set the intensity method.** Choose **Top N pixels** or **Top X %**. Optionally reuse the display scan's selected bright-pixel mask for every scan, or enable clipping of negative background-corrected values. The default is an independently selected mask for each scan, without clipping.
7. **Review the power-scaling fit.** Use each scan's **Fit** checkbox to include or exclude points. Inspect the measurement table, log–log plot, slope, log-space R², 95% slope interval (when available), and the ROI/pixel-selection audit panel.
8. **Save the analysis.** Set the **Bead ID** and **Save folder**, then click **Export results**. Files are saved on the computer running the Jupyter kernel; a ZIP link is displayed in the notebook.

## Method and interpretation

For scan `i`, the notebook subtracts the background image pixel by pixel, applies the same spatial ROI to every scan, and calculates the mean intensity `I_i` of the selected brightest pixels. EOM settings are mapped to measured excitation powers `P_i` in mW.

The selected measurements are fit by ordinary least squares in logarithmic space:

$$\log_{10}(I) = m\log_{10}(P) + b$$

where `m` is the fitted power-scaling exponent and `b` is the intercept. Both calibrated power and measured intensity must be positive for each point included in the fit. At least two points with distinct powers are required; **three or more are preferred**. The displayed R² is evaluated in log space. A 95% regression-based interval for `m` is reported only for fits with at least three points and does not incorporate calibration uncertainty.

The notebook's **default protocol threshold is `m = 2`**:

| Fitted exponent | Notebook classification |
| --- | --- |
| `m > 2` | Not saturated by criterion |
| `m < 2` | Saturated by criterion |
| `m = 2` | At threshold |

Ideal unsaturated three-photon fluorescence is expected to scale approximately as `I ∝ P³` (`m ≈ 3`). The **slope-2 threshold is a configurable protocol decision**, not a universal saturation boundary. Classification describes the **selected power range**, not an exact saturation-onset power or a definitive physical mechanism. Where the 95% interval crosses the threshold, the notebook warns that the classification is uncertain.

## Exported files

Each export creates a timestamped subfolder beneath the specified output directory and a corresponding ZIP archive.

| File | Contents |
| --- | --- |
| `measurements.csv` | Scan/page, EOM and detection source, calibrated power, fit inclusion, background-corrected intensity, selected-pixel counts, and diagnostic values. |
| `calibration.csv` | Calibration table used for the analysis. |
| `settings.json` | ROI, selected pages, measurement settings, fit results (when available), acquisition-file names, and package versions. |
| `metadata.txt` | Selected-page metadata and detected EOM information. |
| `power_scaling.png` | Power-scaling scatter plot, fitted curve (when valid), and threshold-slope guide. |
| `roi_and_pixels.png` | Visual audit of the shared ROI, corrected crops, selected pixels, and background. |
| `roi_arrays.npz` | Background-corrected ROI arrays and exact pixel-selection masks. |

The original TIFF files are **not** included in the export. To reproduce an analysis, load the original scan files **in the same order**, the original background and calibration, select the exported `settings.json`, and click **Restore saved ROI/settings**.

## Limitations and quality checks

- The notebook evaluates **power-scaling behavior**, not EAL or attenuation as a function of depth.
- It does not automatically align images, correct sample drift, average TIFF stacks, or select channels within embedded multidimensional TIFF arrays.
- The shared ROI assumes the same bead remains at the same pixel location in all scans; a fixed bright-pixel mask additionally assumes the selected bright pixels remain spatially meaningful.
- Independent brightest-pixel selection may preferentially select positive noise at low signal. Clipping negative corrected intensities to zero can also bias dim measurements upward.
- Keep imaging depth, detector gain, dwell time, averaging, and relevant laser/pulse conditions consistent across power scans. Photobleaching, drift, power-calibration errors, and detector saturation/clipping can also reduce the measured slope.
- A TIFF pixel at the integer data-type maximum triggers a warning, but a detector or ADC may clip **below** that maximum. Such clipping must be checked separately.
- A single background image is assumed to represent the additive background for all scans. Check this assumption for the acquisition being analyzed.
- Prairie View XML and ScanImage metadata conventions may vary by microscope configuration. **Always verify detected EOM settings against the acquisition records and power calibration.**

## Troubleshooting

- **ROI cannot be drawn / plots do not respond:** turn off toolbar pan/zoom; confirm `ipympl` is installed in the active kernel and rerun `%matplotlib widget` (restart the kernel after installing packages if needed). Numeric ROI entry remains available.
- **EOM missing or incorrect:** inspect the metadata panel, verify the beam index, use local paths if Prairie View XML is needed, or enter the EOM manually.
- **Calibration lookup fails:** ensure the CSV contains `EOM,Power_mW`, that EOM units agree, and that values are inside the calibrated range; enable bounded interpolation only when appropriate.
- **Image shape or channel error:** select matching 2D grayscale TIFF pages for all scans and the background; do not use RGB preview files.
- **No valid fit:** include at least two scans with distinct positive calibrated powers and positive corrected intensities.
- **Output not found:** check the **Save folder** relative to the Python kernel's working directory, not necessarily the notebook file's location.
