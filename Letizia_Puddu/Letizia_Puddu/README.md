# Υ(nS) production in Pb–Pb collisions at √s_NN = 5.36 TeV with LHCb

This project analyzes 2025 LHCb Pb–Pb collision data in the μ+μ− channel to study the Υ(1S), Υ(2S), and Υ(3S) states. It compares data with simulation, studies the event selection, fits the invariant-mass spectrum, and determines the signal yields and the ratios N(2S)/N(1S) and N(3S)/N(1S).

## 1. Set up the environment

Open a terminal in the `Letizia_Puddu` folder, where this README is located. You need Conda. If you are starting from scratch, you can install it with [Miniforge](https://github.com/conda-forge/miniforge#install).

Run this command once to create `cern_env`. It installs Python, ROOT (including PyROOT and RooFit), and the Google Drive downloader.

```bash
conda env create -f environment.yml
```

If you **already have** `cern_env`, use `conda env update -n cern_env -f environment.yml` to add any missing dependencies.

If you use VS Code, open the `Letizia_Puddu` folder, run **Python: Select Interpreter** from the Command Palette, and choose `cern_env`.

## 2. Run the analysis

```bash
conda activate cern_env
python src/download_data.py
python src/fitmass.py
```

The first script downloads the data and simulation samples (about 597 MB) into `data/`. It verifies their checksums and reuses valid local copies. The fit reads the data sample. [Samples on Google Drive](https://drive.google.com/drive/folders/1K9I33wll4jbsyhfssnait1_3vphh-Wx1)

## 3. View the results

Open `results/fitmass.pdf` for the mass spectrum and pulls. The nominal fit uses a Crystal Ball function plus a Gaussian for each peak and an exponential background. The reference yield in `results/result.txt` is **453 ± 46** Υ(1S) candidates.

The repository includes four reference fits and `results/systematics.txt`. Rerunning a script replaces its own outputs. Copy them first if you need to keep the original files.

## Other fits

Run these commands from the same folder with `cern_env` active. Each variant has its own files in `results/`.

| Command | Model or selection | Output files |
| --- | --- | --- |
| `python src/fitmass_2CB.py` | Two Crystal Ball functions per peak | `result_2CB.txt`, `fitmass_2CB.pdf` |
| `python src/fitmass_CB.py` | One Crystal Ball function per peak | `result_CB.txt`, `fitmass_CB.pdf` |
| `python src/fitmass_chebychev.py` | Chebyshev background, **420 ± 28** Υ(1S) candidates | `result_chebychev.txt`, `fitmass_chebychev.pdf` |
| `python src/fitmass_camilla.py` | Alternative selection with a 700 MeV/c muon transverse momentum threshold | `result_camilla.txt`, `fitmass_camilla.pdf` |
| `root -l -b -q src/fitmass.C` | C++ fit with its own selection | `nominal_results_cbg.txt`, `fitmass_upscbg_all.pdf` |

## Ratios, distributions and selection scans

- `python src/ratio_systematics.py` writes `results/UpsilonRatios.pdf` and `results/systematics.txt`. The original command `python src/ratio_plot.py` runs the same analysis. The script uses fixed yields and uncertainties from the nominal, 2CB and Chebyshev fits. If you change the fits, update those values in `src/ratio_systematics.py`.
- `python src/variables.py` compares data and simulation in `results/`. Run `python src/variables_cut.py` for six plots with dashed thresholds in `results/variables_cut/`. These lines illustrate the thresholds without applying the other cuts. Press Enter to close the plots in an interactive terminal.
- `python src/scan_with_cut.py` and `python src/scan_without_cut.py` use tabulated values with and without the `nFTClusters < 30000` cut. Each writes its table and plots to a dedicated folder in `results/scan_with_cut/` or `results/scan_without_cut/`.
- `python src/scan_with_cut_probnn.py` and `python src/scan_with_cut_probnn_log.py` plot the tabulated muon identification scans in `results/scan_with_cut_probnn/` and `results/scan_with_cut_probnn_log/`.

**If ROOT reports that the C++ header `new` is missing**, open a fresh terminal in this folder and run `conda activate cern_env`. Check the interpreter with `python -c "import sys; print(sys.executable)"`. Its path should contain `cern_env`.

