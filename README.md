# Hand-Drawn Circuit to LTspice

A curated recovery of a team prototype that connects hand-drawn circuit recognition with simulation-oriented circuit representations.

<p align="center">
  <img src="samples/input/sample_circuit.png" width="42%" alt="Input circuit image">
  <img src="samples/output/yolo_detection.png" width="52%" alt="Component detection result">
</p>

## Pipeline

```text
Hand-drawn circuit image
        ↓
YOLO-based component detection
        ↓
Junction extraction
        ↓
LTspice schematic generation (.asc)
        ↓
LLM-assisted SPICE netlist generation
        ↓
Rule-based semantic validation interface
```

## Representative Demo Assets

> The sample assets in this repository were selected from representative examples associated with the upstream `mputak/circuitrecognition` baseline and used to illustrate the integrated recognition-to-schematic workflow.  
> The broader project also included detector-comparison and dataset-based experiments. Curated experiment figures, configurations, and evaluation summaries will be added in a future update.

## Included Example Artifacts

| Artifact | Description |
|---|---|
| `samples/input/sample_circuit.png` | Representative circuit-image input |
| `samples/output/yolo_detection.png` | Component detection visualization |
| `samples/output/detected_components.png` | Component-level intermediate output |
| `samples/output/junctions.json` | Extracted junction coordinates |
| `samples/output/ltspice_final.asc` | LTspice-compatible schematic output |
| `samples/output/spice.txt` | LLM-assisted SPICE netlist output |
| `samples/output/sample_statistics.json` | Per-run summary statistics |

## My Contributions

Within the team project, my work focused on system integration and reproducibility.

- Integrated component detection, junction processing, LTspice schematic generation, and LLM-assisted SPICE netlist generation into a unified Python workflow.
- Refactored a GUI-coupled circuit-recognition baseline into a callable module for non-interactive schematic generation.
- Organized timestamped PNG, JSON, `.asc`, and SPICE artifacts to support stage-by-stage debugging.
- Participated in detector experiments comparing YOLOv5- and YOLOv8-based workflows for hand-drawn circuit recognition.

## Experimental Work

The original project included experiments involving:

- detector comparison between YOLOv5m and YOLOv8m,
- CGHD v1, Digitize-HCD, and CGHD v15-based evaluations,
- two-stage training using CGHD pre-training followed by Digitize-HCD fine-tuning,
- qualitative end-to-end tests from circuit-image input to schematic and netlist outputs.

The current repository prioritizes a transparent integration snapshot. Experimental plots, dataset setup details, and reproducible evaluation summaries are planned as a separate update. See `docs/experiments.md`.

## Current Repository Scope

This recovered snapshot includes orchestration code and representative artifacts for:

- component detection,
- junction extraction,
- LTspice `.asc` generation,
- LLM-assisted SPICE netlist generation.

The original project also included a semantic classifier and a real-time client-server GUI. Their source files were not present in the recovered snapshot, so those stages are documented but not independently reproducible here.

## Reproducibility Notes

This repository intentionally does **not** redistribute:

- trained model weights,
- datasets,
- third-party source trees,
- API keys or runtime credentials.

See `docs/third_party_attribution.md`, `docs/recovery_scope.md`, and `docs/experiments.md` for details.
