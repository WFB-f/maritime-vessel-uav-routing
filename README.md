# Maritime vessel-UAV collaborative routing

Supporting data and parameter settings for *Collaborative Routing of Coastal Patrol Vessels and UAVs for Maritime Patrol and Law Enforcement*, manuscript TRE-D-26-03946.

The files correspond to the revised manuscript dated 9 December 2026. This release provides the 20 synthetic instances used in the metaheuristic comparison, including the 36-target benchmark, together with the adopted algorithm settings and the tested parameter ranges.

## Repository contents

- data/instances/ contains target coordinates and monitoring durations.
- data/instance_catalog.csv gives instance sizes, port coordinates, physical parameters, budgets, run counts, and coordinate-file checksums.
- data/algorithm_parameters.csv gives the adopted settings, units, definitions, and manuscript locations.
- data/selected_parameters.json records the selected numerical settings using the experiment implementation's parameter names.
- data/parameter_ranges.csv gives the 14 tested parameter ranges and adopted values in Table B.1.
- data/experiment_settings.csv gives the time budgets and run counts for comparison and calibration.
- docs/data_description.md explains data fields and model conventions.
- docs/algorithm_outline.md describes the solution procedure.
- examples/read_instance.py reads and checks a dataset with the Python standard library.

## Instances

An instance label n_m_f gives the number of targets, available vessel-UAV pairs, and prescribed task groups. Target membership and vessel activation are optimized. The instance 36_4_16 is also the benchmark used in Sections 5.1 and 5.2.

| Instance | Targets | Available vessels | Task groups | Time budget (s) |
|---|---:|---:|---:|---:|
| 10_2_3 | 10 | 2 | 3 | 300 |
| 10_2_4 | 10 | 2 | 4 | 300 |
| 15_2_4 | 15 | 2 | 4 | 300 |
| 15_3_5 | 15 | 3 | 5 | 300 |
| 20_3_5 | 20 | 3 | 5 | 300 |
| 20_3_6 | 20 | 3 | 6 | 300 |
| 25_3_7 | 25 | 3 | 7 | 600 |
| 25_4_9 | 25 | 4 | 9 | 600 |
| 30_3_8 | 30 | 3 | 8 | 600 |
| 30_4_9 | 30 | 4 | 9 | 600 |
| 36_4_10 | 36 | 4 | 10 | 600 |
| 36_4_12 | 36 | 4 | 12 | 600 |
| 36_4_16 | 36 | 4 | 16 | 600 |
| 40_4_12 | 40 | 4 | 12 | 900 |
| 40_5_14 | 40 | 5 | 14 | 900 |
| 50_5_15 | 50 | 5 | 15 | 900 |
| 45_5_14 | 45 | 5 | 14 | 900 |
| 45_6_16 | 45 | 6 | 16 | 900 |
| 50_6_17 | 50 | 6 | 17 | 900 |
| 50_7_18 | 50 | 7 | 18 | 900 |

Budgets cover initialization, preprocessing, and search, measured as elapsed wall-clock time. The comparison reports five independent runs per instance and method. Available vessels specify a fleet upper bound.

## Physical parameters

The departure and return port is (0, 0) km. Every target requires 4 minutes of monitoring. Vessel and UAV speeds are 20 and 90 km/h, respectively. UAV endurance is 1 h and the patrol-cycle limit is 20 h. The cost coefficients are 50,000 CNY per activated vessel, 85 CNY/km for vessel sailing, and 5 CNY/km for UAV flight.

## Read a dataset

From the repository folder:

    python examples/read_instance.py 36_4_16

Any of the 20 instance labels may be supplied. The example verifies the coordinates, target count, and file checksum before printing the metadata.
