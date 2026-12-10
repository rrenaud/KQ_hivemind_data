# quality_filtered/

Games filtered by a learned quality classifier. Source: all 1,113 shards in `unfiltered_partitioned/`
(HiveMind events 2022-09 through 2026-12-09; ~1.11M games with events).

## How it was created (rebuilt 2026-12-09 after merging `raw_exports/export_20261209_081718`)

1. **Feature extraction**: 69 per-game features (duration, kill/carry/bless rates, temporal milestones, per-cabinet activity, etc.),
   `kq quality-features` / `game_quality_classifier/game_quality_features.py` (bit-identical).

2. **Model**: the 5-bag LightGBM ensemble from `kq train-quality --bags 5` (AUC 0.924), trained on the pre-merge data
   (logged-in positives vs unfiltered negatives, tournament games excluded). Lives in KQuity `temporal_quality/cache/quality_model_bag{0..4}.mdl`.
   The original single model (threshold 0.3643) that built the previous version of this dataset is no longer available.

3. **Scoring**: every game in `unfiltered_partitioned/` is scored with the averaged ensemble (`kq quality-score`),
   cached in KQuity `quality_cache/game_scores.csv` / `.parquet`.

4. **Thresholding**: keep games with `quality_score >= threshold_99` (**0.4557**), calibrated so 99% of tournament games pass
   (`quality_cache/threshold.json`).

5. **Resharding**: passing games sorted by `quality_score DESC`, 1000 per partition (`apply_quality_filter.phase_reshard`).

Script: KQuity `refresh_derived_datasets.sh` (also rebuilds `logged_in_games/`).

## Sorting

Sorted by quality score descending. Partition 000 contains the highest-scored games.

## Encoding

`kq encode` converts all partitions into `encoded/all_games.kqg`, the packed games v2 format (columnar, zstd; ~1.8 bytes/event; see KQuity `packed_games.py`). `encoded/all_games.bin` holds the same games in the legacy v1 format (~2.9 bytes/event) and is kept for older code. Games with >60s event gaps or missing
gamestart/mapstart are rejected during encoding.

## Size

275,382 games pass (25.2% of 1.09M scored); 275,168 encoded (214 rejected), 276 partitions.
Previous version (old model, pre-merge data): ~183K games.
