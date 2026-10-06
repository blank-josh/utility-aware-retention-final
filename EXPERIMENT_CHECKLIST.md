# Final experiment checklist

- [x] Real 405,184-row telemetry dataset packaged
- [x] Dataset schema and missing-value validation
- [x] Multivariate importance calculation
- [x] LRU/FIFO/LFU/CLOCK/GreedyDual/ARC baselines
- [x] Random and ImportanceOnly controls
- [x] UtilityAware with configurable weights
- [x] Independent access-event generation
- [x] Positive/negative/bursty access controls
- [x] Spearman importance/access reporting
- [x] Corrected simulator with no automatic insertion access
- [x] Deep-copy isolation between policies
- [x] Retention, high-utility and timing metrics
- [x] Capacity and length sweeps
- [x] Plotting script

## Still required before claiming final paper results

- [ ] Run multi-seed real-data experiments
- [ ] Report mean ± standard deviation or confidence intervals
- [ ] Complete ablation on the real dataset
- [ ] Complete weight sensitivity on the real dataset
- [ ] Profile mean/p95 decision time on the target hardware or a clearly specified host
- [ ] Add at least one additional real telemetry dataset if available
- [ ] Compare against an appropriate anomaly/data-reduction baseline if implemented
- [ ] Optimize UtilityAware before attempting very large capacity settings
- [ ] Replace pilot numbers in the manuscript only with generated results
