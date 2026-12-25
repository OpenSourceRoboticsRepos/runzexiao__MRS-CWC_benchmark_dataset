# CLAUDE.md

Simulation benchmark and recorded results of the paper "MRS-CWC" (IROS 2025, arXiv 2503.11461).

## Contents
- `coppeliasim_based_benchmark/*.ttt`: 8 CoppeliaSim scenes, one per method. Binary and packed; the controllers are inside them.
- `simlulation_controller.py` (file name spelt like this): starts one trial through the CoppeliaSim remote API. Needs the simulator.
- `environment_dataset/*.csv`: wave parameters of the terrains, not height maps (80 rows for `lessthan30`, of which 50 are used; 50 for `morethan30`).
- `planned_path/*.csv`: A* way points for 50 + 50 terrains.
- `example_simulation_result (paper_data)/<group>/<method>/`: 50 recordings `success_N.csv` / `fail_N.csv` and one `*_final_data.csv` summary.

## Frame and columns
The goal is (9, -9) in the recordings. `journey_3` starts at |Z(0)|, not at 0. `power_sekibun` is the energy integral;
single torques and wheel speeds are not recorded. The runs with TDT stop at 0.25 m from the goal, those with A* at 0.5 m.

## Docker
`docker build -t mrs-cwc-eval docker`; see the header of `docker/Dockerfile`. `docker/demo.py` recomputes Tables II and III from the recordings, without the simulator:
`literal` = definitions as written; `paper_recipe` = inferred recipe that gives the printed numbers (terrain 1 left out);
`common_radius` = 50 terrains, all trials cut at 0.5 m. `docker/extract_trials.py` reads the recordings,
`docker/paper_tables.py` holds the printed numbers.
