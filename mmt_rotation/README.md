# MMT rotation data

Scripts that get rotation rates for the HARMONIA objects from Mini-MegaTORTORA (MMT) light curves,
plot the curves for the factor-of-2 check, and copy the results into the workbook.

## Data

- MMT snapshot on Hugging Face: https://huggingface.co/datasets/kyselica/MMT_snapshot (MIT license)
- MMT: Karpov et al. (2016). Snapshot: Kyselica, Hrobár, Šilha, Ďurikovič and Šuppa (2025),
  "LCDC: Bridging Science and Machine Learning for Light Curve Analysis", arXiv:2504.10550
- The snapshot gets updated and MMT keeps adding tracks, so every pull saves the pull date and the
  snapshot version (`mmt_pull_info.txt`, and on every CSV row).

The pull used for the dataset is `data/pull_2026-10-24` (pulled 24 Oct 2026, snapshot last modified
2 Sep 2025).

## Setup

Python 3, then:

```
py -m pip install -r requirements.txt
```

## Scripts

| Script | What it does |
|---|---|
| `mmt_check.py` | Pulls every track for the given NORAD IDs and writes `mmt_summary.csv`, `mmt_tracks.csv` and `mmt_pull_info.txt` |
| `mmt_plot.py` | Plots the latest-year light curves: raw, and folded at P/2, P and 2P |
| `mmt_years.py` | Pulls and plots chosen NORAD IDs for a range of years into a separate pull folder |
| `fill_lightcurve.py` | Copies `mmt_summary.csv` into the Light curve tab of the workbook (makes a backup first) |
| `left_out_folds.csv` | The folds every figure leaves out, with the reason (see Method below and `figures/README.md`) |
| `archive/` | Older script versions, used for the first three pulls (17 and 18 Oct 2026) |

## Running a pull

From the `mmt_rotation` folder in PowerShell:

```powershell
$ids = "47858 7924 ...".Split(" ")   # NORAD IDs from the Master tab (full list in data/pull_2026-10-24/mmt_pull_info.txt)
py mmt_check.py @ids --out data/pull_YYYY-MM-DD
py mmt_plot.py @ids --summary data/pull_YYYY-MM-DD/mmt_summary.csv --out data/pull_YYYY-MM-DD/plots
py fill_lightcurve.py ..\HARMONIA_data_v1.xlsx data\pull_YYYY-MM-DD\mmt_summary.csv
```

Close the workbook in Excel before the last step. Use a new `data/pull_YYYY-MM-DD` folder for each
pull so older ones aren't overwritten. `mmt_plot.py --max N` changes how many tracks are plotted
per object (default 5).

To look at other years for any objects without touching the main pull, use `mmt_years.py`. It runs
`mmt_check.py` and then `mmt_plot.py --years` for every year in the range, and saves everything in a
new folder `data/pull_YYYY-MM-DD_<ids>_<from>-<to>/` (CSVs, pull info and `plots/`):

```powershell
py mmt_years.py 23940 --from 2023 --to 2024
py mmt_years.py 23940 11080 --from 2018 --to 2020 --max 5 --tag toms_nimbus7
```

`--max` is tracks per object per year (default 10), `--tag` names the folder instead of the IDs, and
`--dry-run` prints the commands without running them. `mmt_plot.py --years` can also be used on its
own; it overrides `--summary`.

## Method

- Rate (deg/s) = 360 / period (s). A track has a period if MMT gives one above 0.
- The rate for each object is the median period of all its tracks with a period in the latest
  year that has one. That year is the epoch. Some objects slow down over the years, so a median
  over all years would mix old and new rates. The all-years numbers are still in the summary.
- Exception: if the latest-year folds turn out to be harmonics, an earlier window is used instead and
  the row is marked "Yes" in the workbook's "Latest-year values set by hand" column (Light curve tab).
  `fill_lightcurve.py` then leaves that row's latest-year columns alone. TOMS-EP (23940) uses
  2018-2023 for this reason; see its notes and `data/pull_2026-10-30_23940_2023-2024`.
- The plots use the same year and show the latest 5 tracks from it. With `--summary` the year comes
  from the saved summary, and the script warns if the snapshot now has a different number of tracks.
- Folding a light curve at a period P overlays each cycle on the next. At the right period the cycles line up, but half
  the period can line up too when both halves of a rotation look alike, which is what the factor-of-2 check catches.
- Factor-of-2 check: in the panel folded at P, two unequal peaks per cycle means P is the full
  rotation. One clean peak means the real period could be 2P (compare with the 2P panel).
- Every big jump between years was also fold-checked with `mmt_years.py` (the `pull_2026-10-31_*`
  folders). Only two were fold errors: DMSP F12 Dec 2016 to Jan 2017 (too long) and TOMS-EP Aug 2016
  (half the real period). The rest are real spin-ups or slow-downs. The call for each one is in
  the Factor-of-2 comments column of the Light curve tab. Where the fold check can't tell, the
  candidate periods are listed there instead of one.
- Left-out folds: the two fold errors above, the Nimbus 7 Jul 2018 track (doesn't fold cleanly) and
  the TOMS-EP 2024-2025 harmonics are listed in `left_out_folds.csv`. Every figure reads that one
  list, so they all leave out the same tracks. It doesn't change the workbook values.
- Track length = last sample time minus first, in seconds.
- Below detection limit: the object has tracks but none of them gives a period. That means it's
  either slower than the limit or not rotating periodically at all (attitude-stable, tumbling with no
  clean period, or too faint).
- Detection limit: a period only shows when enough of a rotation fits in a track. In this pull the
  fewest cycles behind any period is 1.21, and 95% of periods have at least 1.9, so the limit is
  1.2 x 360 / track length. The workbook has two:
  - from the longest track: 1.4 to 5.5 deg/s. This is the real upper limit and the one the figures use.
  - from the median track: about 5.1 to 14.2 deg/s (looser).

  With the typical 1.9 cycles instead of 1.2, the longest-track limits are 2.2 to 8.7 deg/s.

## Output files

`mmt_tracks.csv` (one row per track): `norad_id`, `name`, `date`, `year`, `period_s`, `deg_per_s`,
`has_period`, `track_length_s`, `n_points`, `pulled_utc`, `snapshot_revision`, `snapshot_last_modified`.
In every pull the snapshot left `name` blank for tracks from 2024 and 2025 (169 in the 24 Oct pull and 28
in the other pulls). The CSVs are kept as pulled, and `read_tracks` in `figures/common.py` fills these
names from each object's other tracks when it loads them. Every script matches tracks on `norad_id`, not
`name`.

`mmt_summary.csv` (one row per object): track counts (total, with and without a period), first and
last track date, `last_track_year`, track length median/min/max, `latest_year`,
`latest_year_n_tracks`, `latest_year_n_tracks_total`, `latest_year_median_period_s`,
`latest_year_median_deg_per_s`, the all-years period and rate stats, and the pull and snapshot fields.

## Folders

```
mmt_rotation/
├── mmt_check.py
├── mmt_plot.py
├── mmt_years.py
├── fill_lightcurve.py
├── left_out_folds.csv            folds the figures leave out
├── requirements.txt
├── archive/                      old script versions
└── data/
    ├── pull_2026-10-24/          pull used for the dataset (CSVs, pull info, plots/)
    ├── pull_2026-10-30_23940_*   TOMS-EP 2023-2024 check
    ├── pull_2026-10-31_*         fold checks for the spin-ups and x2 jumps (one folder per object)
    └── archive/                  the first three pulls (17 and 18 Oct 2026)
```
