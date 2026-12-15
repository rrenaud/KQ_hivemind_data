# selection_benchmark/

Benchmark for the KQuity state-selection experiment (`model_experiments/state_selection/` in KQuity),
built by `build_benchmark.py` there. 5,651 games:

| Component | Games | Source |
|---|---|---|
| tourn_old | 693 | `late_tournament_games/encoded/all_games.kqg` |
| tourn_2026 | 1,238 | `late_tournament_games_2026/encoded/wide_gt7teams_last10.kqg` |
| high_login | 3,720 | Random half (seed 0) of games with >= 9 logged-in players, from `logged_in_games/encoded/all_games.kqg` |

`encoded/components.csv` maps game_id to component and login count. Every benchmark game must be
excluded from training; most tourn_2026 and high_login games are also in `quality_filtered/`.
