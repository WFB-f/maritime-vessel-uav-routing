# Data description

## Origin and coordinates

The instances are synthetically constructed for computational experiments motivated by maritime patrol operations in the Bohai Sea region of China. Coordinates use a local Cartesian system in kilometres. The departure and return port is (0, 0). The released benchmark coordinates match Table 5 of the revised manuscript.

## Target files

| Field | Meaning | Unit |
|---|---|---|
| target_id | Target identifier from 1 to n | None |
| x_km | Target x coordinate | km |
| y_km | Target y coordinate | km |
| monitoring_minutes | Monitoring duration, 4 for every target | min |

Divide monitoring durations by 60 when combining them with speeds in km/h and endurance in hours.

## Instance catalogue

The catalogue records the target count, available vessel count, prescribed group count, port coordinates, physical parameters, budget, and run count for each instance. Each available vessel carries one dedicated UAV. Group membership is adjustable, while the prescribed number of nonempty groups is retained.

The sha256 field is the SHA-256 hash of the complete coordinate CSV file, including its encoding and line endings. The coordinates are copied from the experiment input files without numerical changes.

## Time and cost conventions

The complete UAV launch-to-recovery interval includes flight, monitoring, and any airborne waiting. A vessel's complete route duration includes departure from the port, inter-group transfers, synchronized sorties, and the final return to port. Vessel sailing and UAV activity during the same sortie occur concurrently. Distances are Euclidean.

Patrol cost sums vessel activation, vessel sailing, and UAV flight costs. Monetary coefficients are expressed in CNY. A vessel is activated by the optimization, so the number of available vessels can exceed the number deployed.

The main comparison budgets are 300, 600, and 900 s for the size classes stated in the catalogue. These are elapsed wall-clock limits. Appendix B uses a separate 18-target, three-vessel, six-group calibration instance with a 180 s limit and five runs per configuration. Its 14 tested parameter ranges are listed in data/parameter_ranges.csv.

## Calibration table

The held_fixed_value column identifies the asterisked value used when that parameter is held fixed during another one-factor or two-parameter test. The adopted_value column is the final setting in Table B.1. Probabilities and fractions use decimal values, so 0.015 means 1.5% and 0.0001 means 0.01%.
