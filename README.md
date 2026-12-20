# Adaptive sampling for low-overhead Linux system monitoring on edge devices

Code and data for the thesis *Adaptive Sampling for Low-Overhead Linux System Monitoring on Edge Devices: Design and Empirical Evaluation* by Eugene B. Monteverde (MSIT 101, 2026).

The study compares four ways of sampling Linux metrics (CPU, memory, disk and network) inside Docker containers set up to resemble the Raspberry Pi 3, 4 and 5:

| Rule | What it does |
|---|---|
| P1 Fixed 1 s | Reads every metric every second |
| P2 Fixed 10 s | Reads every metric every 10 seconds |
| P3 Threshold | Reads every 10 s, switches to 1 s while a metric is above its trigger level |
| P4 Adaptive | Each metric has its own interval of 1 to 30 s, set by how well the agent predicts it |

A reference logger outside the container records the true values every 250 ms, and every rule is scored against it.

## What is in this repository

```
agent/              the monitoring agent (P1 to P4), runs inside each container
host/               settings (config.py), workloads, reference logger, experiment runner
analysis/           compute_metrics.py scores each run; analyze.py is the original per-profile analysis
tools/              daily batch scripts, status and report tools
tests/              smoke test (no Docker needed)
data/
  plan.csv          the randomised run schedule (600 runs, seed 20261117)
  host.json         host hardware and software versions
  raw/
    daily_archives/ the 11 daily archives exactly as the runner packed them (raw logs of every run)
    daily_reports/  the runner's daily report for each batch
  processed/
    metrics_all_144.csv   one scored row per collected run
    excluded_runs.csv     the 22 removed runs and why
    metrics_clean_122.csv the 122 analysed runs
    clean_with_drr.csv    analysed runs plus the Data Reduction Ratio
thesis_analysis/    scripts that produce every table and figure in Chapter 3 of the thesis
results/
  tables/           all result tables as CSV, plus all_tables.xlsx
  figures/          Figures 1 to 3
KIT_SETUP.md        full setup guide for running the experiment yourself
```

## Reproducing the thesis results

Needs Python 3.10 or later.

```bash
pip install -r requirements.txt openpyxl
python3 thesis_analysis/make_clean.py        # 144 runs -> 22 removed -> 122 analysed
python3 thesis_analysis/analyze_revised.py   # all tables -> results/tables/
python3 thesis_analysis/make_figures.py      # Figures 1 to 3 -> results/figures/
```

These three steps rebuild every number, table and figure in Chapter 3 from `data/processed/metrics_all_144.csv`.

To go back one step further, each daily archive in `data/raw/daily_archives/` holds the raw files of its runs (`samples.csv` from the agent, `golden.csv` from the reference logger, `events.csv`, `schedule.json` and `run.json`). `analysis/compute_metrics.py` turns these into the scored metrics.

## How the data were collected

- **Host.** One laptop running an Ubuntu 22.04 LTS virtual machine under VMware Workstation, with 4 logical CPUs and 4.3 GB of RAM (`data/host.json`). Because of the small host, the experiment ran in lite mode (`MODE = "lite"` in `host/config.py`): CPU allowances halved and memory loads lowered. See `KIT_SETUP.md` for details.
- **Schedule.** `data/plan.csv` lists all 60 conditions (3 profiles × 4 rules × 5 workloads) ten times each, shuffled once with the fixed seed `PLAN_SEED = 20261117`. Running `python3 host/run_experiment.py plan` with that seed rebuilds the same order.
- **Two computers.** To save time the schedule was split between two computers by position (orders 0 to 299 and 300 to 599, see `host/parts.py`). This repository holds the data of one computer only.
- **Collection window.** 14 daily batches from November 25 to December 15, 2026, about 148 hours. 144 runs were completed and archived: 136 from this computer's part of the schedule and 8 (orders 000 to 007) from the other part, run in the first batch before the part was set. Eight more runs finished after the last daily archive was saved and are not included.

## Removal rule

A run is removed when its recorded duration is more than 1 second longer than the scheduled 1,800 seconds. The rule uses run duration only and does not look at any outcome measure. The removed runs were 14 seconds to 8.2 hours too long, a sign that the virtual machine was paused or the laptop slept during the run, which stretches every per-hour measure. 22 runs were removed (`data/processed/excluded_runs.csv`) and 122 were analysed. The raw data of the removed runs are kept in the archives so the rule can be checked or changed.

## Note on the analysis

The original plan was a two-way ANOVA (rule × workload) within each profile (`analysis/analyze.py`). With 122 runs some profile × rule × workload combinations have no runs, so the thesis uses `thesis_analysis/analyze_revised.py` instead: Welch's ANOVA with Games–Howell tests and a Kruskal–Wallis check within each profile, a two-way ANOVA across all profiles with profile included, and a within-workload comparison of event preservation between P4 and P2.

## License

Code (everything except `data/` and `results/`): MIT License, see `LICENSE`.
Data and results (`data/` and `results/`): Creative Commons Attribution 4.0 International (CC BY 4.0).

## How to cite

See `CITATION.cff`, or use GitHub's "Cite this repository" button.
