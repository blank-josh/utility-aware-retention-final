<div align="center">

# Utility-Aware Telemetry Retention: Experimental Protocol

### A project exploring practical engineering and software solutions.

> Research protocol and reproducibility checklist for evaluating retention policies in bounded telemetry buffers.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Research](https://img.shields.io/badge/Type-Experimental%20Research-6A5ACD)](#experimental-protocol) [![IoT](https://img.shields.io/badge/Domain-IoT%20Telemetry-0F9D58)](#dataset-and-experimental-design)

[Overview](#overview) • [Methodology](README_EXPERIMENTS.md) • [Experiment Checklist](EXPERIMENT_CHECKLIST.md) • [Setup](#getting-started)

</div>
lity-Aware Telemetry Retention: Experimental Protocol

> Research protocol and reproducibility checklist for evaluating retention policies in bounded telemetry buffers.

This repository documents an experimental study of which telemetry records should be retained when a data stream exceeds available buffer capacity. The planned comparison includes conventional cache-style policies and a utility-aware policy that considers record importance and controlled access behavior.

## Planned comparison

- LRU, FIFO, LFU, CLOCK, GreedyDual, and ARC baselines
- Random and ImportanceOnly control policies
- UtilityAware policy with configurable weights
- Independent, positive, negative, and bursty access-event workloads
- Stream-length and buffer-capacity experiments

## Evaluation metrics

- **Retention accuracy:** retained importance mass relative to total stream importance mass.
- **High-utility hit ratio:** high-importance records retained relative to high-importance records encountered.
- **Mean decision time:** average time spent making an eviction decision.
- **P95 decision time:** 95th percentile eviction-decision time.
- **Importance/access correlation:** Spearman correlation between record importance and generated access counts.

## Experimental boundary

The experiment documentation describes a telemetry dataset with measurements and timestamps but no observed cache-access trace. Access events are therefore a controlled experimental factor, not measured production access behavior.

The documented simulator design distinguishes record insertion from later access events. This is important: insertion should not automatically count as a meaningful read.

## Requirements

- Python 3.10+
- pandas
- NumPy
- Matplotlib
- SciPy

Install the listed dependencies:

```bash
git clone https://github.com/blank-josh/utility-aware-retention-final.git
cd utility-aware-retention-final
pip install -r requirements.txt
```

## Repository status and reproducibility

**The current tracked branch contains the experiment protocol, requirements, and checklist, but does not contain the implementation directory, dataset, or runner scripts referenced by the protocol.** The benchmark commands described in `README_EXPERIMENTS.md` are therefore design documentation and are not executable from this repository snapshot alone.

Before reporting final paper results, the checklist calls for multi-seed real-data runs, ablations, weight sensitivity, decision-time profiling, and validation on additional telemetry data. Do not treat pilot values as final results.

## Additional documentation

- `README_EXPERIMENTS.md` — detailed protocol, experimental commands, and metric definitions
- `EXPERIMENT_CHECKLIST.md` — remaining work before claiming final results

## License

No license file is currently listed. Add an explicit license before granting reuse or redistribution rights.
