# City of Edmonton river valley monitoring networks: overview

This repository describes the monitoring work of the City of Edmonton in the North Saskatchewan River Valley and ravine system. The code is kept in a private repository of this organization. This page says what that repository holds and how to ask for access.

## The two networks

- Wildlife monitoring (mobile network): wildlife cameras for large and medium mammals, small-mammal cameras, acoustic recorders (ARUs) for birds and bat recorders. Stations are placed along two gradients, urbanisation and habitat amount, so the data can show how species respond to urbanisation and how habitat changes that response.
- Wildfire detection (fixed network): 125 gas sensors, 20 of them with air-quality units, and 3 smoke-detection cameras, for early wildfire detection and the Air Quality Health Index.

## What the private repository holds

| Part | What it does |
|---|---|
| Layer code (R) | Builds 5 m landscape layers and multiscale surfaces from the City geodatabase |
| Historical analysis (Python, R) | Occupancy models of the City's camera data (2018 to 2026) and recorder data (2023 to 2026) |
| Survey design (Python) | Searches station layouts for a given number of devices under the site rules, and scores each layout by its minimum detectable effect |
| Design tool (Streamlit) | Shows the kept designs for each number of devices, their scores, rule checks and maps, and queues new calculations |
| Tables and summaries | Scores and rule checks of the kept designs, variable lists, method notes |

Data are not in either repository. Station locations, site lists, land ownership data and records of sensitive species stay on City storage.

## Guidelines

Nine guidelines describe how each part was done and how to run or update it: layers and variables, the historical analysis, the survey design and its tool, site rules and permits, Survey123 field forms, data upload and quality control, the yearly workflow, the ArcGIS groups, and the fixed wildfire sensor network. They are shared with members on the project's shared drive.

## Asking for access

See [DATA_ACCESS.md](DATA_ACCESS.md). In short: open an issue with the "Access request" form, the project owner decides, and if approved you accept the [terms of use](TERMS_OF_USE.md) and are added to the organization.

## Contact

City of Edmonton, Parks and Roads Services (PARS). Use the issues of this repository.
