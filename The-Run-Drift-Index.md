# Wiki: The Run Drift Index – Measuring Model Trajectory Volatility

## 1. Concept & Rationale
The **Run Drift Index** tracks the shifting continuity of global weather models between sequential initializations. Main operational models execute complete data processing pipelines four times per day (00z, 06z, 12z, and 18z runs).

If a model shifts its outlook aggressively between subsequent runs, it exhibits high **Run Drift Volatility**.

The raw index measures the change in total projected Degree Days (HDD or CDD) across a fixed 14-day look-ahead window:

Run Drift (t) = Projected_DD(t) - Projected_DD(t - 6hr)

## 2. Programmatic Calculation Matrix Engine
To track model switches automatically in production, your back-end script checks the latest model run against the cached parameters of the previous run. Here is how that look-back logic is executed in Python:

```python
import pandas as pd
import numpy as np

def calculate_run_drift(current_run_array, previous_run_array):
"""
Evaluates degree day adjustments between consecutive model initialization timesteps.
Inputs are numpy arrays representing a 14-day forecast timeline.
"""
current_total_dd = np.sum(current_run_array)
previous_total_dd = np.sum(previous_run_array)

# Structural Drift Calculation
net_drift = current_total_dd - previous_total_dd

# Calculate volatility velocity (percent deviation shift)
if previous_total_dd > 0:
drift_velocity_pct = (net_drift / previous_total_dd) * 100
else:
drift_velocity_pct = 0.0

# Determine algorithmic desk risk profile classification
if abs(net_drift) >= 12.0:
risk_profile = "CRITICAL_MODEL_FLIP_EXHAUSTION"
elif abs(net_drift) >= 5.0:
risk_profile = "HIGH_TRAJECTORY_DRIFT"
else:
risk_profile = "NORMAL_BASELINE_VOLATILITY"

return {
"net_drift_units": round(net_drift, 2),
"drift_velocity_pct": round(drift_velocity_pct, 1),
"desk_risk_classification": risk_profile
}

# Example Evaluation:
# 06z European model run projected 45.2 aggregate degree days.
# 12z European run comes in hot, dropping arctic trends and projecting 58.7 aggregate units.
# print(calculate_run_drift([58.7], [45.2]))
```

## 3. Systematic Market Vulnerabilities
Algorithmic execution scripts run on automated trading desks suffer heavy losses when models experience intense Run Drift.

* **The Whiplash Effect:** If the 06z model run forecasts an extreme cold front (Bullish Natural Gas Demand) and the subsequent 12z run wipes the freeze away entirely (Bearish Shift), automated trading systems experience heavy drawdown due to rapid stop-loss triggers.
* **Consensus Divergence:** When the Run Drift Index of the American GFS model moves in the opposite direction of the European ECMWF run, overall market pricing volatility expands exponentially as institutional desks clash on direction.

---

🖥 ... **Track live automated Run Drift indicators and spot model flips instantly on our [Interactive Terminal Dashboard Interface](https://github.io/).**