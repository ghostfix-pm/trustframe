# Changelog

## Unreleased

### New
- `trustframe scan` takes `--checks` (a comma-separated subset of the checks) and `--id-columns` (columns that
  identify rows, instead of detecting them). A missing or unreadable file now prints a message and exits 2
  instead of a traceback.

### Fixes
- `scan` no longer raises `TypeError: unhashable type` on a column of lists or dicts, and reports duplicate column
  names as a `duplicate_columns` issue instead of raising `AttributeError` while checking the frame.
- `explain_change` / `explain_series` keep a real category named `(missing)` separate from the group of null values;
  the two used to merge into one segment with a total that matched neither.
- `verify_text` no longer counts the parts of dates and times (`2024-11-15`, `15/11/2024`, `10:30`) as unsupported
  numbers.
- `cohen_kappa` and `labeler_report` drop items that lack a label from both sides instead of scoring them as
  disagreements; `labeler_report` reports `n_compared` and `n_unlabelled`.
- Clear errors for invalid `proportion_ci` success counts, non-positive margins in the sample-size helpers,
  `bootstrap_ci(n_resamples=0)`, and a tuple of observations passed to `bootstrap_ci`.
- A single bare column name (`by="region"`, `confounders="age"`, `checks="missing"`, `id_columns="id"`) is accepted
  wherever a list of names is expected.

## 0.2.1 (2026-12-14)

### New
- **Part vs. whole check** in `scan` (`part_exceeds_whole`): flags rows where a completed, cancelled, refunded, net or
  other subset amount is larger than the total it belongs to. Columns are paired by name (`Cancelled_Units` with
  `Total_Preorder_Units`, `net_revenue` with `gross_revenue`); rates, averages, targets and limits are never paired.
- **Proportional drivers** in `explain_change` and `explain_series`: each segment's share of the change is compared with
  its share of the volume.
  - When every segment moved in proportion to its size, the summary says the change is broad-based instead of naming
    the biggest segment as the driver.
  - Drill-downs skip dimensions that moved evenly.
  - New `ChangeExplanation.broad_based` and `.standout()`; segment tables gain `share_of_volume` and `excess`; events
    gain `broad_based`.
- **`conformal_regression`** warns (`TrustWarning`) when its coverage guarantee is unlikely to hold: test predictions
  outside the calibration range, or calibration errors drifting across the set. New `relative=True` scales intervals
  with the prediction, for errors that grow with the level.

### Fixes
- `fractional_scale` / `synthetic_rows` no longer fire on multipliers (1 and 1.12), percentages that happen to hit
  whole numbers, coded midpoints or 0/1 flags. A scale now needs at least three consecutive whole-number levels with
  nearly every value inside them. On 56 public datasets this removed 19 false alarms and kept every real one.
- `placeholder` no longer flags a code such as 99 that sits right next to the real values (a 20-98 range). It must be
  clearly apart from them, or negative in a column that is otherwise never negative.

## 0.2.0 (2026-12-07)

### New
- **`explain_series`** finds the unusual changes in a metric over time on its own and explains each one by segment:
  - Spikes and dips: one period, then back to normal.
  - Jumps and drops: lasting step changes.
  - Rises and declines: gradual changes over several periods.
- Seasonality: with dated data and two full cycles of history, each change is compared with the same change a season earlier, scaled for growth. The segment breakdown explains only the unusual part.
- Partial periods: a first or last period that the data covers only partly is marked and never reported as a drop.
- `SeriesExplanation`:
  - `.event(period)` gives the full breakdown of one change.
  - `.plot()` draws the series with expected values and flagged changes.
  - `.values` has per-period scores.
- The default `threshold=3.5` was chosen by simulation. On three years of monthly data with no real change, about 1 run in 20 reports anything. A planted 8% drop in one segment is found about 94% of the time.

### Fixes
- `explain_change` summaries printed the "other segments moved the opposite way" amount with the wrong sign.

### Website
- The website moved to https://trustframelib.site.

## 0.1.1 (2026-12-05)

### Fixes
- `proportion_ci` returns exact 0 and 1 bounds when no trials or all trials succeed.

### Packaging
- PyPI links to the repository and issue tracker.
- The source distribution is trimmed.
- Releases are published through trusted publishing.

## 0.1.0 (2026-12-05)

First release with seven modules: `trace` (`audit`), `quality` (`scan`), `explain`, `causal`, `parity`, `uncertainty` and `report`.
