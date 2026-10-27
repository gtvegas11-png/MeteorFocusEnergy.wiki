# Wiki: Cooling Degree Days (CDD) – Mathematical Specification and Commodity Market Impact

## 1. Definition & Formula
Cooling Degree Days (CDD) is a quantitative metric used by energy analysts to measure the demand for energy needed to cool buildings. It quantifies how much the outdoor temperature deviates from a baseline comfort standard, universally accepted as 65°F (18.3°C).

The daily mathematical formula is structured as follows:

Daily CDD = Max( 0, T_avg - 65 )

Where:
T_avg = ( Daily Maximum Temperature + Daily Minimum Temperature ) / 2

For high-frequency intraday energy load calculations, tracking firms utilize the hourly integral method to prevent smoothing errors caused by rapid afternoon temperature spikes:

Hourly CDD = Σ [ Max( 0, T_hourly - 65 ) ] / 24

## 2. Commodity Trading Transmission Mechanism
Weather acts as the primary exogenous variable for front-month natural gas and electricity futures. The transmission mechanism follows a strict causal chain:

1. **Model Drift:** A global weather model (e.g., ECMWF 12z run) signals an unexpected ridge of high pressure over an economic hub.
2. **CDD Accumulation:** The terminal recalculates the run, flagging a positive CDD anomaly deviation from the 30-year climate norm.
3. **Power Load Surge:** Higher temperatures exponentially increase air conditioning usage, driving a massive spike in megawatt-hour grid demand.
4. **Fuel Consumption:** Power generation utilities burn additional natural gas to meet the electricity load, accelerating storage inventory drawdown.
5. **Price Action:** Algorithmic execution desks ingest the model flip, executing long positions on Henry Hub spot contracts.

---
*Bypass the manual parsing workload entirely.*

🖥️ **Track real-time CDD anomalies and automated model shifts updating live down to the second on the [MeteoFocus Interactive Terminal Dashboard](https://github.io/).**