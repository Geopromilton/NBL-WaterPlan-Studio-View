# NBL-WaterPlan Studio (view-only)

A browser copy of NBL-WaterPlan, the water-planning studio of Nature Based Living (Vijayanagar Eco-Village Pvt Ltd), for the Siddanahalli site (Malur Taluk, Kolar District, Karnataka). It shows the studio as it appears on the PC, with results recorded from the real engine on 18 November 2026.

Open the site: https://geopromilton.github.io/NBL-WaterPlan-Studio-View/

User guide (PDF): https://geopromilton.github.io/NBL-WaterPlan-Studio-View/NBL-WaterPlan_User_Guide.pdf

## What works

- All six pages: Dashboard, Models, Scenario Studio, Runs, ML Lab and AI Assistant, in the three themes (Landscape, Mission, Editorial).
- The Dashboard: the concept render with building and catchment figures, the live model replay of 2026 to 2035 with its speed controls, the NBL Water Score, the water journey, dry-decade risk, borewell pumping, the water balance and stored water.
- Scenario Studio: the design, dry and wet decades side by side, the reservoir-size chart, and all eight presets (press Run scenario to see each recorded result).
- Runs: the eight preset runs, with print briefing and CSV download.
- ML Lab: every forecast series and horizon, and the scenario emulator with its default settings.
- AI Assistant: the executive summary, and prompts for each recorded run and for the model review.

## What does not work

Nothing is calculated in the browser. Number inputs are read-only, and a request that was not recorded shows a message instead of a result. To change an input or run a new calculation, use NBL-WaterPlan on the PC.

## Status of the numbers

The site is not built yet, so every run looks forward from 2026, with rain drawn from the 1901 to 2025 IMD daily record. Seven inputs are still assumptions until field data replace them, among them borewell yield (no borewell has been test-pumped), the runoff curve number, occupancy and water use, RO recovery and the tanker plan. Site decisions of 18 November 2026 are included: 4 persons a flat, a closed reservoir (no evaporation), road runoff not collected (road 315 m x 9 m), and pure water only, with no flush chamber (RO concentrate and sludge leave by tanker). The concept render is illustrative and not to scale.

## How it was made

The studio's own pages run unchanged, built in view-only mode. Each request the page would send to the engine is answered from `data/<key>.json`, a recording of the real engine's answer; `data/_index.json` lists what each file holds. The pages, recordings, fonts and guide are static files, so the site needs no server.

Prepared by Dr. A. Antony Alosanai Promilton, Hydrogeologist, Vijayanagar Eco-Village Pvt Ltd (Nature Based Living).
