# Jenner compatibility tests

This directory was added by a pull request from the
[Jenner](https://jenneranalytics.com) project. Each `tNNN_*` subdirectory
is a small, self-contained SAS bundle built from code in this repository.
Each one runs on the Jenner API and we captured what it produced, so you
can reproduce the results yourself in a few seconds.

## What's in here

```
jenner-check/
├── README.md            # this file
├── run_jenner.sh        # mac/linux runner (needs only bash + curl)
├── run_jenner.bat       # Windows runner (single-bundle)
├── run_jenner.sas       # run from base SAS via PROC HTTP (SAS 9.4 M5+)
└── t001_…/
    ├── script.sas       # the SAS under test (from this repo)
    ├── autoexec.sas     # options the runner prepends (e.g. obs=100)
    ├── expected.json    # the stable fields a passing run reproduces
    ├── expected/        # human-readable snapshot (log, output, file URLs)
    └── meta.json        # source file + provenance
```

## How to run it

No SAS install required — the mac/linux runner needs only `bash` and
`curl`:

```bash
cd jenner-check
./run_jenner.sh --all          # run every bundle, print a pass/fail summary
./run_jenner.sh t001_gformula_create_sample_binsurv   # run just one
```

Prefer to drive it from your own SAS session instead? `run_jenner.sas`
exposes `%jenner_run` and `%jenner_check_all` via PROC HTTP.

Or paste a `script.sas` straight into the hosted workspace at
[jenneranalytics.com](https://jenneranalytics.com) and run it there.

## Don't want future PRs from us?

Reply to this PR with `no-more-prs` (case-insensitive) anywhere in a
comment, or open an issue titled `jenner-check: opt out`, and we'll stop.

## About this project

Jenner is a SAS-compatible engine. Full context is at
[jenneranalytics.com](https://jenneranalytics.com).
