<div align="center">

# Utility-Aware Retention Policy for Time-Series Telemetry

### Preserving high-value telemetry under constrained storage.

An experimental study of utility-aware record retention for bounded telemetry buffers, comparing conventional eviction policies and measuring how retained data supports downstream monitoring.

[Experimental Protocol](README_EXPERIMENTS.md) · [Experiment Checklist](EXPERIMENT_CHECKLIST.md)

</div>

---

## Overview

IoT and monitoring systems continuously generate time-series measurements. When storage or memory is limited, a system must decide which records to retain and which to evict.

Traditional policies such as FIFO, LRU, LFU, CLOCK, GreedyDual, and ARC use arrival order, recency, or access frequency. These signals may not reflect the analytical importance of a telemetry record.

This project studies a **utility-aware retention policy** that uses record importance and configurable utility weights to make retention decisions in a bounded buffer.

## Research Objectives

- Compare utility-aware retention with established buffer-eviction baselines.
- Measure how much high-importance telemetry remains available under capacity constraints.
- Study the effect of different access patterns on retention behaviour.
- Evaluate decision-time overhead alongside retention quality.
- Examine sensitivity to utility weights and buffer capacity.

## Policies in Scope

| Policy | Selection signal |
|---|---|
| FIFO | Arrival order |
| LRU | Most recent access |
| LFU | Access frequency |
| CLOCK | Approximate recency |
| GreedyDual | Cost and recency-inspired priority |
| ARC | Adaptive recency/frequency |
| Random | Random selection |
| ImportanceOnly | Record importance |
| UtilityAware | Configurable utility score |

## Dataset and Experimental Design

The experimental protocol describes a real environmental telemetry dataset with 405,184 rows, 9 columns, and 3 devices. The recorded fields are:

`ts`, `device`, `co`, `humidity`, `light`, `lpg`, `motion`, `smoke`, and `temp`.

The protocol treats each row as a multivariate telemetry record and derives an importance score from robust z-scores across sensor dimensions.

**Access-trace limitation:** the dataset does not contain a cache-access trace. Access counts are therefore generated as a controlled experimental factor, using independent, positive, negative, and bursty modes. These generated accesses must not be presented as observed production behaviour.

## Evaluation Metrics

- **Retention accuracy** — retained importance mass divided by total stream importance mass.
- **High-utility hit ratio** — fraction of encountered high-importance records retained.
- **Mean decision time** — average time taken for an eviction decision.
- **P95 decision time** — 95th percentile eviction-decision time.
- **Importance/access Spearman correlation** — checks the realized relationship between record importance and generated access counts.

The full metric definitions and experimental controls are documented in [README_EXPERIMENTS.md](README_EXPERIMENTS.md).

## Experimental Protocol

The documented protocol emphasizes controlled and reproducible comparisons:

1. Use the same input stream for each policy within a run.
2. Isolate policy state by deep-copying records before each policy run.
3. Do not count insertion as an access event.
4. Record the stream size, capacity, access mode, seed, importance mode, and utility weights.
5. Use multiple seeds and report mean and variability.
6. Profile decision-time overhead before attempting large-capacity experiments.

## Repository Contents

```text
.
├── README.md
├── README_EXPERIMENTS.md
├── EXPERIMENT_CHECKLIST.md
└── requirements.txt
```

The repository currently contains the project documentation, experiment checklist, and dependency specification. The experiment checklist identifies implementation and validation tasks that still need to be completed before final paper claims can be made.

## Getting Started

### Requirements

- Python 3.10+
- pip

### Install Dependencies

```bash
git clone https://github.com/blank-josh/utility-aware-retention-final.git
cd utility-aware-retention-final

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the listed dependencies:

```bash
pip install -r requirements.txt
```

The current repository snapshot does not include an experiment runner or dataset file, so installing the requirements alone does not execute the benchmark. Refer to the experiment checklist for the remaining implementation and validation work.

## Current Validation Status

The experiment checklist records completed design and implementation milestones, including dataset validation, baseline policy coverage, controlled access-event generation, simulator isolation, and metric definitions.

It also lists work still required before reporting final research results:

- Multi-seed real-data experiments
- Mean and variability reporting
- Real-data ablation and weight-sensitivity experiments
- Decision-time profiling on a specified host or target hardware
- Additional telemetry dataset evaluation, if available
- Policy optimization before large-capacity experiments

Do not treat pilot figures as final paper results unless they are reproduced by the documented experimental pipeline.

## Limitations

- Generated access events are controlled experimental inputs, not production traces.
- Large buffers may be expensive because the utility-aware policy scans the active buffer when making an eviction decision.
- Runtime claims require measurements on a clearly specified machine.
- Benchmark performance does not by itself establish edge-device deployment feasibility.

## License

No license is currently specified in this repository. Unless a license is added, standard copyright restrictions apply.
