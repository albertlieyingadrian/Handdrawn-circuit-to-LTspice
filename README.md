# Hand-Drawn Circuit to LTspice

Portfolio snapshot of a team project that explored converting hand-drawn circuit diagrams into simulation-oriented circuit representations.

## Project Overview

The original workflow connected the following stages:

Hand-drawn circuit image  
→ component detection  
→ junction extraction  
→ LTspice schematic generation  
→ LLM-assisted SPICE netlist generation  
→ semantic circuit analysis

The project aimed to reduce the manual effort required to move from an initial circuit sketch to a simulation-ready representation.

## My Contributions

My work focused on system integration, experiment organization, and reproducibility.

- Connected detection, junction extraction, schematic generation, and netlist-generation stages into one pipeline.
- Refactored the schematic-generation interface so it could be invoked from the integrated pipeline.
- Standardized timestamp-based result directories for inspecting intermediate outputs.
- Participated in detector and dataset experiments involving YOLOv5, YOLOv8, CGHD, Digitize-HCD, and expanded-class circuit data.
- Investigated integration failures across heterogeneous modules and documented practical recovery scope.

## Included in This Repository

- `src/final_pipeline.py`  
  Portfolio-oriented orchestration code for the recovered pipeline structure.

- `docs/`  
  Recovery scope, experiment notes, and third-party attribution.

- `requirements.txt`  
  Reference dependency list for the original development environment.

## Important Scope Note

This is a curated portfolio snapshot, not a standalone one-command release.

The original project depended on external modules, trained weights, datasets, API-backed services, and GUI components. Those resources are intentionally not included here.

In particular, the recovered snapshot does not include:

- Trained detector weights and datasets
- Upstream source trees and third-party modules
- API credentials or server-specific settings
- The original semantic-classifier implementation
- The original Tkinter client-server GUI source
- Representative sample assets whose redistribution status has not been confirmed

## Experimental Work

The broader project included:

- YOLOv5m and YOLOv8m detector comparisons
- CGHD v1-based component-detection experiments
- Two-stage training using CGHD v1 and Digitize-HCD
- Expanded-class experiments using a CGHD v15 subset
- Qualitative end-to-end tests from circuit images to LTspice and SPICE artifacts

Experiment figures, sanitized logs, and self-created demonstration inputs may be added in a future update.

## Repository Layout

- `src/` — recovered pipeline orchestration code
- `docs/` — project scope, attribution, and experiment notes
- `requirements.txt` — reference dependency list

## Third-Party Components

The original team project used external open-source tools and research code, including YOLO-based detectors, mputak/circuitrecognition-style schematic generation logic, and Masala-CHAI-related netlist-generation components.

This repository does not redistribute those upstream codebases, model weights, or datasets. See `docs/third_party_attribution.md` for attribution details.
