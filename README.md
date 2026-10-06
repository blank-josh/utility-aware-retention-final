# Utility-Aware Retention Policy

Implementation and experiment suite for **A Loss-Tolerant, Utility-Aware Retention Policy for Time-Series Telemetry in Resource-Constrained Systems**.

## Included
- Real environmental IoT telemetry dataset (`data/raw/iot_telemetry_data.csv`)
- LRU, FIFO, LFU, CLOCK, GreedyDual and ARC baselines
- Random and ImportanceOnly controls
- UtilityAware policy with configurable weights
- Controlled access workloads: independent, positive, negative and bursty
- Capacity and stream-length experiments
- Retention accuracy, high-utility hit ratio and decision-time measurements
- Corrected simulator: insertion is **not** automatically an access event

## Install
```bash
pip install -r requirements.txt
```

## Real-data quick test
```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --n 2000
```

## Real-data length sweep
```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment length --n 2000 5000 10000 25000 --seeds 1 2 3 4 5
```

## Capacity sweep
```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment capacity --n 10000 --capacities 0.05 0.10 0.20 0.30 0.50
```

## Access-correlation robustness
```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment correlation --n 10000 --seeds 1 2 3 4 5
```

Synthetic controls are available with `--synthetic`.

## Methodological boundary
The supplied telemetry dataset contains measurements and timestamps, but no cache-access trace. Access events are therefore generated as a **controlled experimental factor**. They must not be described in the paper as observed production access behavior.

The simulator deep-copies records for every policy and updates access metadata only during scheduled access events. This prevents the earlier implementation artifact where every newly inserted record was effectively accessed.

## Scaling warning
The current UtilityAware policy performs a scan over the active buffer for each eviction decision. Do not claim 405K-row edge feasibility from the current implementation. First benchmark smaller real-data slices, report decision time, and optimize the policy if full-scale capacity experiments are required.
