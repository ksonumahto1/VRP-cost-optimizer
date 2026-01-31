# VRP Cost Optimizer (Fuel + Driver) — Multi-Trip, OSRM + OR-Tools

Minimize **total delivery cost** (fuel + driver wages) over a real road network.  
Uses **Google OR-Tools** for routing and **OSRM** for road distance/time.  
Supports **vehicle capacities (grams)**, **multi-trip vehicles** via cloning, optional **service times**, and outputs an interactive **Folium** map + a concise **dispatch brief**.

---

## Features

- **Objective:** Minimize Σ( fuel $ + driver $ ) across all legs  
  - Fuel: `(miles / MPG) * fuel_price`  
  - Driver: `(drive_hours [+ service_hours]) * driver_wage`
- **Capacities in grams** per vehicle; each customer served exactly once.
- **Multi-trip vehicles:** clone each physical vehicle up to N trips; optional per-trip fixed cost.
- **Road network costs:** OSRM `/table` for matrices, `/route` for map polylines; robust Haversine fallback.
- **Outputs:** CSV summaries, leg-level cost breakdown, **dispatch brief** (.csv/.txt), and a Folium map.

---

## Input Workbook

Two sheets (headers are case/space-insensitive):

### `vehicles`
| vehicle_id | type  | capacity_Grams | mpg  | driver_cost_per_hour (In Dollar) |
|------------|-------|-----------------|------|----------------------------------|
| V1         | Large | 300000          | 12.0 | 18.0                             |
| V2         | Medium| 200000          | 14.0 | 16.0                             |

Required columns: `vehicle_id`, `capacity_Grams`, `mpg`, `driver_cost_per_hour`.

### `customers`
| Customer_Name | lat      | lon       | Total_Order (In Grams) | Service (min) |
|---------------|----------|-----------|-------------------------|---------------|
| A Store       | 41.50…   | -81.60…   | 20000                   | 5             |
| B Mart        | 41.49…   | -81.63…   | 35000                   | 10            |

Required columns: `Customer_Name`, `lat`, `lon`, `Total_Order (In Grams)`  
Optional: `Service (min)` (defaults to 0)

---

## Quickstart (Local)

```bash
# 1) Python 3.10+ recommended
python -m venv .venv && source .venv/bin/activate  # on Windows: .venv\Scripts\activate
pip install ortools folium requests pandas numpy openpyxl branca

# 2) Put your workbook in the same folder, e.g. vrp_templates.xlsx
# 3) Run your script cell or the repo script:
python src/vrp_cost_minimizer.py \
  --excel vrp_templates.xlsx \
  --depot-lat 41.50594248086303 \
  --depot-lon -81.59901393581714 \
  --fuel 3.75 \
  --max-trips 10 \
  --vehicle-fixed 5 \
  --time-limit 60
