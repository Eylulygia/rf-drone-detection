# rf-drone-detection

**Passive RF detection, classification and direction finding of small drones with a custom 4-channel receiver.**

> Status: 🚧 **In progress.** The software pipeline is being developed on a public drone RF dataset while the receiver hardware is designed.

---

## Why

Small consumer drones are hard to see on radar and cameras: they are small, fly low and have a tiny radar cross-section. Their **remote-control and video links**, however, transmit RF signals in the 2.4 GHz and 5.8 GHz ISM bands. Listening to those signals **passively** gives a detector that transmits nothing itself and costs relatively little.

This project builds a **custom 4-channel RF receiver front end** and a **real-time software pipeline** that:

1. **Detects** RF activity (energy-based detection)
2. **Classifies** it as *drone* versus Wi-Fi, Bluetooth or background with a lightweight ML model
3. **Estimates direction of arrival** from inter-channel phase differences

The project is strictly **passive listening only**. No jamming, no interference, no transmission.

## Targets

| Metric | Target |
|---|---|
| Classification accuracy (controlled conditions) | ≥ 90 % |
| Detection latency | < 1 s |
| False alarm rate | < 5 % |
| Direction-of-arrival error (90° sector, ≤ 100 m) | < 20° RMS |
| Residual inter-channel phase error after calibration | < 5° |
| False alarm reduction, 4-channel vs 1-channel reference | ≥ 30 % |

## Pipeline

```
 4× antenna ─► BPF ─► LNA ─► mixer (shared LO) ─► ADC (shared clock)
                                                    │
                                                    ▼
                         ┌───────────────── software (this repo) ─────────────────┐
  IQ samples ─► channel  ─► energy      ─► feature     ─► classifier ─► DoA       ─► events
               calibration  detection      extraction     (drone /      (phase
               (phase/gain)  (adaptive     (PSD, band     WiFi / BT /   difference)
                             threshold)    energy, …)     background)
                         └────────────────────────────────────────────────────────┘
```

## Repository layout

```
docs/plan/           ROADMAP.md: phases, weekly plan, risks
docs/specs/          01-requirements, 02-design, 03-test-plan
docs/decisions/      architecture decision records (ADR)
data/                datasets (not committed; see data/README.md)
evidence/            measurement runs: manifests, results, figures
```

Planned as the work progresses: `rf_drone/` (signal-processing and ML pipeline), `tests/` (hardware-free unit tests), `notebooks/` (dataset exploration), `firmware/` (embedded real-time pipeline) and `host/` (recording and measurement tools).

👉 **Start here:** [docs/plan/ROADMAP.md](docs/plan/ROADMAP.md)

## Roadmap

| Phase | Work package | Software deliverable | Status |
|---|---|---|---|
| 1 | Requirements & architecture | Requirements, interfaces, data formats | 🟡 |
| 2 | Pipeline on public dataset | Detection + features + classifier, accuracy and latency report | ⚪ |
| 3 | Embedded acquisition | Multi-channel capture, buffering, real-time processing | ⚪ |
| 4 | Calibration & DoA | Phase/gain calibration, DoA estimator, error before/after calibration | ⚪ |
| 5 | Field measurements | Measurement runner, dataset, statistics (mean, std, 95 % CI, Wilcoxon) | ⚪ |
| 6 | Evaluation & release | Final report, open dataset and documentation | ⚪ |

## Evaluation method

Each condition is repeated ≥ 10 times. Results are reported as mean, standard deviation and 95 % CI. Classification is evaluated with confusion matrices, F1 and ROC curves using k-fold cross-validation with separate train and test sets. The 4-channel vs 1-channel comparison uses the paired Wilcoxon signed-rank test.

## Team

Computer and electrical-electronics engineering students, with an academic advisor. Hardware, embedded software and signal processing each have a named owner.
