# HARMONIA code

HARMONIA is a dataset of defunct satellites in low Earth orbit that a servicing spacecraft could capture, built in the UF Space Systems Group. For each object it gives the rotation rate measured from Mini-MegaTORTORA (MMT) light curves, the dry mass, and the grab-point geometry (r_P, how far the launch adapter ring sits from the center of mass and from the spin axis). The point of the dataset is to set the ranges of rotation rate, grab-point distance and grab-point acceleration that a capture controller has to handle.

This repository holds the dataset and the code that builds it and makes its figures.

The dataset is the `HARMONIA_data_v1.xlsx` workbook in this folder. It has three tabs: Master (one row per object, with its orbit, mass, group, rotation rate and detection limit), Light curve (the MMT results for each object) and r_P (the ring and center-of-mass geometry). Each object has a group. "In scope" means it falls in the target range: dry mass 200 to 1,000 kg, perigee 400 km or higher and apogee 1,200 km or lower. The other groups are near scope, orbit out, rocket body, reference (out of scope) and not intact.

| Folder | What's in it | Language |
|---|---|---|
| [`orbit_transfers`](orbit_transfers/README.md) | Hohmann transfer ΔV and HCW relative motion plots for the servicer's approach | MATLAB R2020a+ |
| [`mmt_rotation`](mmt_rotation/README.md) | Gets rotation rates from MMT light curves, plots the light curves to check for factor-of-2 period errors, and copies the results into the workbook | Python 3 |
| [`figures`](figures/README.md) | Makes the dataset figures 1 to 7 | Python 3 |

```
HARMONIA-Code/
├── HARMONIA_data_v1.xlsx      the dataset
├── LICENSE, LICENSE-DATA, CITATION.cff
├── orbit_transfers/
│   ├── hohmann.m, hcw.m
│   ├── figures/
│   └── archive/
├── mmt_rotation/
│   ├── mmt_check.py           pull tracks for NORAD IDs
│   ├── mmt_plot.py            plot and fold light curves
│   ├── mmt_years.py           pull and plot a range of years
│   ├── fill_lightcurve.py     copy a pull into the workbook
│   ├── left_out_folds.csv     folds every figure leaves out
│   ├── requirements.txt
│   ├── archive/               old script versions
│   └── data/                  one folder per pull
└── figures/
    ├── fig1_rp.py ... fig7_accel_cdf.py
    ├── table1_rp_width.py     Table 1 (saved to tables/)
    ├── explore_trends.py      exploratory plots, and the trend, sampling bias and design band numbers
    ├── style.py, common.py, left_out.py
    └── plots/                 the PNGs
        └── explore/           exploratory PNGs
```

## Quick start

Install the Python packages once (both Python folders use the same list):

```
py -m pip install -r mmt_rotation\requirements.txt
```

**Orbit transfers:** open `hohmann.m` or `hcw.m` in MATLAB and press Run. Figures go to `orbit_transfers/figures/`.

**Rotation data:** a new pull goes in its own `data/pull_YYYY-MM-DD` folder.

```
cd mmt_rotation
py mmt_check.py 47858 7924 --out data/pull_YYYY-MM-DD
```

The full steps (plots, years, copying into the workbook) are in [`mmt_rotation/README.md`](mmt_rotation/README.md).

**Figures:** open the workbook in Excel and save it first, because fig1 and fig4 need the calculated r_P values. Then:

```
cd figures
py fig1_rp.py ..\HARMONIA_data_v1.xlsx
py fig2_rate.py ..\HARMONIA_data_v1.xlsx ..\mmt_rotation\data\pull_2026-10-24\mmt_tracks.csv
```

PNGs go to `figures/plots/`. The commands for all seven figures are in [`figures/README.md`](figures/README.md).

## License and citation

The code is under the MIT License (`LICENSE`). The workbook and the tables made from it are under CC BY 4.0
(`LICENSE-DATA`). The MMT tracks in `mmt_rotation/data` come from the MMT snapshot, which has its own
MIT license and sources, listed in [`mmt_rotation/README.md`](mmt_rotation/README.md).

To cite the dataset, use the DOI on the Zenodo record for the release, or the details in `CITATION.cff`.
