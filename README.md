# visual-stellar-classification-GUI
Interactive Python tool for visual classification of stellar variability using light curves and Lomb–Scargle periodograms with live sigma clipping option.

# Interactive stellar light curve classification GUI

A Python tool for visual inspection and manual classification of stellar variability using TESS SPOC, TESS QLP, and OGLE light curves. The graphical interface displays light curves and Lomb–Scargle periodograms, supports interactive sigma clipping, and records classifications and notes between sessions.

The GUI works on macOS, linux and (should work on) Windows systems.

The tool reads locally prepared data. It does not download light curves or assign classifications automatically.

Was used for the visual classification of the beta Cep catalog publication (Shitrit et al. 2026). 

## Installation

Install Python 3 and the required packages in your preferred Python environment:

```bash
python -m pip install numpy pandas matplotlib astropy
```

Download `light_curve_classifier.py` from this repository. Run the script from a terminal. A graphical window will open for inspecting and classifying the light curves.

On macOS, the script selects the MacOSX backend. On Linux, it tries TkAgg and then Qt5Agg. On Windows, it retains Matplotlib's backend selection. Clipboard support is implemented for MacOSX, Tk, and Qt backends. Tk support depends on the Python installation; a Qt backend requires an appropriate Qt Python binding. If the GUI cannot open because Tk or Qt is unavailable, install PyQt5:
```bash
python -m pip install PyQt5
```

## Input files

### Metadata CSV

The input metadata file must be comma-separated. Provide one row per star. Column names are case-sensitive.

| Column | Required | Purpose |
| --- | --- | --- |
| `TIC` | Yes | TIC identifier used to find light curves and match saved classifications. Numeric values such as `123456` and `123456.0`, and strings such as `TIC 123456`, are supported. |
| `SIMBAD_ID` | Yes | Identifier displayed in the header and accepted by Go-to. Values can be empty if not used. |
| `ID` | No | Additional identifier accepted by Go-to. |
| `SpType` | No | Spectral type displayed in the header and saved in the output classification table. |
| `teff_esphs_Gaia` | No | Effective temperature displayed as Teff (ESPHS). |
| `teff_gspphot_Gaia` | No | Effective temperature displayed as Teff (GSPPhot). |
| `Identification` | No | Existing classification identification displayed in the header. |

Minimal format example (illustrative identifiers):

```csv
TIC,SIMBAD_ID
123456,Example A
234567,Example B
```

### Light curves

#### Directories

Specify the directories containing the SPOC and QLP files using `--spoc_dir` and `--qlp_dir`. To optionally include OGLE files, also supply `--ogle_dir`.

You may keep each source in a separate directory or store all files in one directory and supply that same path for each source. The program searches for filenames directly inside the specified directories, without searching subdirectories.

Both SPOC and QLP directory arguments are required. If one source is unavailable, supply an existing empty directory for it.

#### Filenames

Each file must be named:

```text
TIC<number>_<source>.dat
```

For example, for TIC 123456:

```text
TIC123456_SPOC.dat
TIC123456_QLP.dat
TIC123456_OGLE.dat
```

Use no spaces in the filename and uppercase source names as shown. The TIC number must match the corresponding entry in the metadata CSV.

If several sources are available for a star, the program selects the first matching file in this order: **OGLE → SPOC → QLP**. OGLE is considered only when `--ogle_dir` is supplied.

#### Light-curve file contents

Files must contain numeric columns separated by tabs or spaces. A column-name header is optional. If included, the header must begin with `#` so the program ignores it.

For **SPOC and QLP**, the first four columns must be:

| Column | Contents |
| --- | --- |
| 1 | Time in days. |
| 2 | Fractional relative flux, multiplied by 1,000 to be displayed in ppt. |
| 3 | Flux uncertainty or another numeric auxiliary value. This column is not used in the periodogram calculation. |
| 4 | Integer TESS sector number. |

Example with an optional commented header:

```text
# time    flux       flux_error    sector
1000.0    0.0012     0.0001        1
1000.1    0.0015     0.0001        1
1000.2   -0.0003     0.0001        1
```

For **OGLE**, only two columns are required: time in days and flux.
An optional third column may contain flux uncertainties or other numeric values. It is not used in the analysis but is preserved when saving the processed light curve.
An optional fourth column assigns observations to groups for per-sector clipping. Use integer group identifiers. If this column is absent, all observations are treated as one group.
Columns beyond the fourth are ignored.

## Launch

Example using locally prepared TESS files:

```bash
python light_curve_classifier.py \
  --meta data/metadata.csv \
  --spoc_dir data/spoc \
  --qlp_dir data/qlp \
  --output_dir results \
  --sigma_type per-sector-median-reduced \
  --pg_scale amp_standard
```

This multiline example uses macOS/Linux shell continuation syntax.

Both `--spoc_dir` and `--qlp_dir` are required and must exist. If one source is unavailable, supply an existing directory path for that source. To include OGLE data, add `--ogle_dir data/ogle`.

Other options:
| Argument | Required | Meaning |
| --- | --- | --- |
| `--meta` | Yes | Metadata CSV path. |
| `--spoc_dir` | Yes | SPOC light-curve directory. |
| `--qlp_dir` | Yes | QLP light-curve directory. |
| `--output_dir` | Yes | Directory for classification records, logs, and saved processed files. Created if needed. |
| `--sigma_type` | Yes | Clipping method used by the main Apply Sigma control; see below. |
| `--ogle_dir` | No | OGLE light-curve directory. |
| `--pg_scale` | No | Periodogram scale: `power` (default), `amp_psd`, or `amp_standard`. |

Display the command-line help with:

```bash
python light_curve_classifier.py --help
```

## Using the GUI

### Classifications and navigation

Click classification buttons to select or deselect labels: `BCEP`, `Candidate`, `EB`, `Weird`, `SPB`, and `Hybrid` Multiple labels can be selected together. A star with no selected labels is saved as `Unclassified`.

| Control | Behavior |
| --- | --- |
| **Next** | Save the current classification, notes, and clipping information, then advance, skipping completed or previously missing stars. |
| **Previous** | Move to the preceding metadata row without saving current edits to the classification table.|
| **Go to star** | Enter a TIC number, `TIC` identifier, `ID`, or `SIMBAD_ID`, then press Enter. Matching ignores whitespace and letter case. Save the current record if changes were detected, then continue to the requested star. |
| **Quit** or window **×** | Save the current record and end the session.|

Restarting with the same metadata and output directory resumes at the first star absent from the output classification table and missing-file log. If all stars are already recorded, the session ends without opening a star. Revisiting a saved star restores its selected labels, notes, and clipping state.

### Sigma clipping

The GUI provides two clipping controls (Global σ or Per sector). You can change and reapply thresholds multiple times; each application recomputes clipping from the original light curve. Click **Save Sigma-Clipping** to save the currently displayed processed light curve. The file is written to `sigma_clipped_files` folder inside the output directory. An existing file with the same name is overwritten.

#### Main control: Global σ

Enter a threshold in the **Global σ** field and click **Apply Sigma**. The same threshold is used for all sectors, but the clipping method depends on the `--sigma_type` option supplied when launching the program:

| `--sigma_type` | Behavior |
| --- | --- |
| `globally` | Calculate clipping limits using the full light curve together. |
| `per-sector` | Calculate clipping limits separately for each sector, using the same threshold. |
| `per-sector-median-reduced` | Subtract each sector's median before calculating its clipping mask. Retain the selected observations with their original flux values. |

#### Individual sectors: Per sector

Enter a sector number and a threshold in the adjacent **σ** field, then click **Apply per sec.** Repeat for additional sectors to assign different thresholds to them.

This control operates independently of `--sigma_type`. Only sectors with assigned thresholds are clipped. It also subtracts the median from every sector and then the combined median.

### Plot controls

Enter frequency limits and press Enter to update the periodogram's horizontal range. Applying or resetting clipping redraws the periodogram and resets that range to 0–20 d⁻¹. Enter both Y limits and press Enter to set the vertical range; this override is retained when the periodogram is redrawn.

The periodogram is an unweighted Astropy Lomb–Scargle calculation using time and flux. Its display modes are:

| `--pg_scale` | Calculation | Axis label |
| --- | --- | --- |
| `power` | Standard-normalized power. | Power |
| `amp_psd` | Square root of PSD-normalized power. | $\sqrt{\mathrm{power}_{\mathrm{PSD}}}$ |
| `amp_standard` | Square root of standard-normalized power. | $\sqrt{\mathrm{power}}$ |

BCEP and SPB guide lines are visual references, not automatic classification criteria.

## Output files

| Output | Contents |
| --- | --- |
| `classification_table.txt` | Tab-separated classification records, updated by TIC. |
| `missing_lightcurves.txt` | TIC identifiers for which no matching light cuvre file was found. |
| `used_lightcurves.txt` | Appended filenames for committed records; revisits can produce repeated entries. |
| `sigma_clipped_files/` | Processed files explicitly written using Save Sigma-Clipping. |

The classification table contains:

| Column | Meaning |
| --- | --- |
| `Filename` | Selected input light-curve basename. |
| `StarName` | Normalized TIC identifier. |
| `SpectralType` | Metadata `SpType` value. |
| `Classification` | Selected labels, separated by commas, or `Unclassified`. |
| `SigmaClipping` | `yes` or `no` for the saved processing state. |
| `SigmaValue` | Numeric main-control threshold or sector overrides such as `S1=3, S2=4`. |
| `Notes` | User-entered notes. |

Processed sigma clipped light curve files are named `sigma_<threshold-or-sector-description>_<original-filename>`.

## Citation

If you use this software, or a modified version, please credit the original code and cite our paper.

