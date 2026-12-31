# Task 2: Loom Fault Classifier from Vibration Data

This repository contains the data audit, feature pipeline, validation results, and holdout predictions for classifying power-loom faults (`normal`, `bearing_wear`, `belt_slip`, `misalignment`) from raw 2-second vibration WAV files at Tantuvi Textiles (fictional, synthetic dataset).

## Data Cleaning Summary
Out of 224 rows in `loom_recordings_sep2026.csv` and 223 WAV files, **201 usable recordings** remained after applying the six rules in `field-notes.md` in order (details in `cleaning_log.md`):
- **Rule 1 (unlisted WAV):** 1 file ignored (`wav/lv_0225.wav`)
- **Rule 2 (missing file):** 2 rows dropped (`LV-0223`, `LV-0224`)
- **Rule 3 (exact duplicate):** 6 rows dropped (`LV-0217`–`LV-0222`)
- **Rule 4 (unlabelled):** 6 rows held out and predicted in `uninspected_predictions.csv`
- **Rule 5 (flat signal, std < 0.01 g):** 4 rows dropped (`LV-0009`, `LV-0141`, `LV-0166`, `LV-0184`)
- **Rule 6 (saturation ≥ 3 samples):** 5 rows dropped (`LV-0046`, `LV-0076`, `LV-0121`, `LV-0136`, `LV-0176`)

The sample rate was read directly from every WAV header rather than assuming 2000 Hz, because several recordings (e.g., `LV-0001`, `LV-0003`) are sampled at 4000 Hz.

## Validation Results (Random Forest)

| Scheme | Macro-F1 (Mean ± Spread) | Notes |
| --- | ---: | --- |
| Baseline (`most_frequent`) | 0.191 ± 0.002 | Always predicts `normal` |
| Scheme A: `StratifiedKFold` (5 folds, shuffled) | 0.959 ± 0.016 | Optimistic; same loom appears in train & test |
| Scheme B: `GroupKFold` (4 folds, `groups=loom_id`) | 0.837 ± 0.147 | Honest estimate for unseen looms |

On a separate 80/20 holdout split, the model achieved **97.56%** accuracy.

## Key Findings
- **Why Scheme A and Scheme B disagree:** Shuffled splits let recordings from the same loom leak between training and test folds, allowing the model to memorize loom-specific traits. The engineer should trust **Scheme B (0.837 macro-F1)** for estimating performance on new looms.
- **Top 3 features:** `running_speed_hz` (0.238), `spectral_centroid_hz` (0.146), and `band_500_1000` (0.141). Physically, belt slip slows the loom below 10 Hz, while bearing wear adds sharp high-frequency impacts that shift spectral energy upward.
- **Most-confused conditions (Scheme B):** Out of 201 recordings, the model made 17 errors. The largest mix-up is **`bearing_wear` ↔ `normal`** (9 errors: 7 false alarms, 2 missed faults), followed by `belt_slip` ↔ `normal` (7 errors) and 1 missed `misalignment`. Adding envelope-spectrum or higher-resolution harmonic features could help separate mild wear from normal frames.
- **Limitation:** This survey uses synthetic 2-second clips from only 24 looms, so the model should not be used autonomously for real factory safety or shutdown decisions without field validation.
