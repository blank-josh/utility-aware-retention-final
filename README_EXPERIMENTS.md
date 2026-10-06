# Experimental protocol

## Dataset

The packaged real dataset contains **405,184 telemetry rows**, **9 columns**, **3 devices**, and no missing values. The stream is ordered by `ts`.

The columns are `ts`, `device`, `co`, `humidity`, `light`, `lpg`, `motion`, `smoke`, and `temp`.

Each row is represented as one multivariate telemetry record. Importance is derived from robust z-scores across the sensor dimensions and normalized to [0, 1]. The default aggregation is `max_z`.

## Policies

- LRU
- FIFO
- LFU
- CLOCK
- GreedyDual
- ARC
- Random
- ImportanceOnly
- UtilityAware

## Controlled access model

The dataset has no access trace. Therefore access counts are generated independently as a controlled factor:

- `independent`
- `positive`
- `negative`
- `bursty`

The resulting importance/access Spearman correlation is recorded in every result file.

## Core runs

Start small and scale after profiling:

```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --n 2000 5000 10000
```

Five-seed stream-length experiment:

```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment length --n 2000 5000 10000 25000 --seeds 1 2 3 4 5
```

Capacity experiment:

```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment capacity --n 10000 --capacities 0.05 0.10 0.20 0.30 0.50
```

Access-correlation experiment:

```bash
python experiments/run_benchmark.py --data data/raw/iot_telemetry_data.csv --experiment correlation --n 10000 --seeds 1 2 3 4 5
```

Synthetic causal controls:

```bash
python experiments/run_benchmark.py --synthetic --experiment correlation --n 10000 --seeds 1 2 3 4 5
```

## Metrics

- **Retention accuracy:** retained importance mass / total stream importance mass.
- **High-utility hit ratio:** retained high-importance records / all high-importance records encountered.
- **Mean decision time:** mean eviction-decision time in milliseconds.
- **P95 decision time:** 95th percentile decision time.
- **Importance/access Spearman:** realized correlation between importance and generated access counts.

## Reproducibility rules

- Use the same stream for all policies within a run.
- Deep-copy the stream before each policy.
- Do not treat insertion as an access event.
- Report the exact N, capacity ratio, access mode, seed, importance mode, and weights.
- Report multiple seeds rather than a single favorable run.

## Scaling warning

`UtilityAwarePolicy` currently scores every record in the active buffer at an eviction decision. Consequently, a 405K-row run with a large capacity can be computationally expensive. The correct research workflow is to measure overhead first, then optimize the implementation if full-scale runs are required. Do not invent full-scale runtime numbers.
