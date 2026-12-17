# Mobile Robot Path Planning Using Q-Learning with Directional Priors

Version 1.0.0, released on 17 December 2026.

This repository provides the experimental data and implementation supporting the manuscript by Xiongbin Peng and Daoan Lei. The versioned archive contains maps, task coordinates, hyperparameters, seed identifiers, complete training histories, final Q tables, final paths, analysis tables and figure source data.

Download **paper-data-v1.0.0.zip** from the [v1.0.0 release](https://github.com/LeiDaoan-c/q-learning-directional-priors/releases/tag/v1.0.0). Extract the archive and run the commands from its paper-data directory.

## Experiment inventory

| Dataset | Tasks | Methods | Seeds | Archived training runs |
|---|---|---|---|---|
| Fixed grids | One start–goal pair on each of the 10 × 10, 20 × 20 and 40 × 40 maps | Standard Q-learning, proposed method, direction only, reward only | 63000–63019 | 240 |
| MovingAI | 20 distinct start–goal pairs on each of three public maps | Standard Q-learning and proposed method | 71000–71019, one seed per task | 120 |

The MovingAI reference searches also contain 60 one-shot Dijkstra results. The public maps are maze-32-32-2, room-64-64-8 and den312d.

## Reproducing the reported results

Python 3.10 or newer can validate all archived files, regenerate final greedy paths from the saved Q tables and reproduce the six principal statistical comparisons using the standard library.

    python reproduce_analysis.py

To independently repeat a training run from zero Q values, use Node.js.

    node replay_run.cjs fixed map_1 Q_DISTANCE 63000
    node replay_run.cjs public dragonage_task01 PROPOSED 71000

The replay checks the final Q-table hash, final path and total number of training actions. Each record stores the exact parameters and random-stream label components. Seed numbers are used together with the archived phase, map and algorithm stream labels.

The revised figure source files are in the analysis directory. With NumPy and Matplotlib installed, regenerate the updated Figure 8 and the upper panels of Figure 15 by running the following command from that directory.

    python plot_updated_figures.py

## Metric definitions

Length is expressed in grid units, using costs 1 and √2 for axial and diagonal moves. A turn is a change between consecutive movement directions. The initial move has no turn cost.

For the fixed grids, the operational path-convergence episode is the first successful sampled ε-greedy training trajectory with absolute length error below 10⁻⁸ relative to the Dijkstra reference. One qualifying episode triggers the event. Historical-best curves are arithmetic means of 20 per-run successful-path envelopes, displayed once all 20 runs have a successful path.

For MovingAI, the event is evaluated on the end-of-episode greedy policy. Cumulative attainment counts a task after its first qualifying greedy path. Current planning success evaluates the policy at the indicated episode.

Fixed-map diagonal actions require a free destination and at least one free adjacent orthogonal cell. MovingAI actions require both adjacent orthogonal cells to be free. The shortest-length/minimum-turn targets on the fixed maps are (13.899, 6), (28.042, 2) and (58.083, 3), with unrounded lengths used for evaluation.

## Statistics and result provenance

The principal proposed-versus-Q-learning comparison matches the 20 fixed-map runs by seed identifier. Two-sided Wilcoxon signed-rank tests use average ranks for tied absolute differences and exclude zero differences. Exact p values are computed from the conditional sign-permutation distribution. Holm correction covers six comparisons, three maps by two outcomes, including the identical-turn comparison assigned p = 1 for correction.

The primary statistical table is analysis/wilcoxon_six_tests.csv. The individual pairs are in analysis/seed_matched_pairs.csv. The five non-identical comparisons have Holm-adjusted p = 1.1444091796875 × 10⁻⁵. All paired 10 × 10 turn counts are identical.

The 20 × 20 direction-only configuration encountered the joint target during one training run, while its final greedy-policy attainment is 0/20. The per-run table analysis/joint_target_runs.csv separates the first sampled joint event from final attainment.

Figure 8 was regenerated from the same standard-Q-learning records used in the main table and tests. The file analysis/figure8_source_audit.csv records the identification of the earlier Q_NO_TURN curve source.

## File organization

- record_manifest.json maps all 360 runs to their files.
- fixed contains fixed-grid maps, records, reference-search paths and frozen implementation snapshots.
- public contains public tasks, MovingAI inputs, records and Dijkstra results.
- analysis contains revised statistics, independent geometry checks, per-run attainment results and figure data.
- MANIFEST_SHA256.json lists file checksums.

In CSV files, blank first-event fields indicate that no event occurred within the training budget. The 10 × 10 all-identical turn comparison has no reported W statistic. Q tables are gzip-compressed little-endian float64 arrays. Raw histories are gzip-compressed JSON. Record JSON files specify array shape, filenames and hashes.

## Attribution

MovingAI maps and scenarios come from [MovingAI Benchmarks](https://movingai.com/benchmarks/mapf/index.html). Their original terms and attribution requirements apply. Cite Nathan R. Sturtevant, “Benchmarks for Grid-Based Pathfinding,” IEEE Transactions on Computational Intelligence and AI in Games, 4(2), 144–148, 2012.

The dataset creators are Xiongbin Peng and Daoan Lei. Cite this repository's versioned release when using these experiment records. The manuscript's publication identifier can be added to this page when available.
