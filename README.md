# HP Pump Unit Availability Tool (IE 490 Lab Work)

A small web tool that estimates the availability of the high-pressure (HP) pump unit of a seawater reverse osmosis (SWRO) desalination train.

**Live tool:** https://mohammed-dakheel.github.io/ie490-hp-pump-availability/

IE 490 Maintenance Engineering, Industrial Engineering Department, King Saud University, December 2026.

## What it does

- Takes MTBF (or failure rate λ), active repair time (MTTR) and waiting time per failure for each part of the pump unit, plus the preventive maintenance (PM) plan.
- Computes three standard availability measures:
  - Inherent: `Ai = MTBF / (MTBF + MTTR)`
  - Achieved: `Aa = MTBM / (MTBM + M̄)` (adds planned PM)
  - Operational: `Ao = MTBM / (MTBM + MDT)` (adds waiting for spares, permits and people)
- Splits a year into running, repair, PM and waiting hours, checks the result against a target, ranks every part in a priority list (tagged Waiting, Long repair or Frequent failure), and compares current practice with the RCM tasks from our major assignment.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole tool (HTML, CSS and JavaScript in one file). Opens offline in any browser. |
| `IE490_Lab_Availability_Check.xlsx` | Excel workbook that recomputes the results with formulas, used to verify the tool. |

## How to run

Open the live link above, or download `index.html` and double-click it. Nothing to install.
