# Hand-Drawn Circuit to LTspice

A curated recovery of an end-to-end prototype that converts a hand-drawn circuit image into structured circuit representations for simulation-oriented workflows.

<p align="center">
  <img src="samples/input/sample_circuit.png" width="42%" alt="Input hand-drawn circuit">
  <img src="samples/output/yolo_detection.png" width="52%" alt="YOLO component detection result">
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

## Included Example Artifacts

| Artifact | Description |
|---|---|
| `samples/input/sample_circuit.png` | Input hand-drawn circuit image |
| `samples/output/yolo_detection.png` | YOLO component-detection visualization |
| `samples/output/detected_components.png` | Component-level intermediate output |
| `samples/output/junctions.json` | Extracted junction coordinates |
| `samples/output/ltspice_final.asc` | LTspice-compatible schematic output |
| `samples/output/spice.txt` | LLM-assisted SPICE netlist output |
| `samples/output/sample_statistics.json` | Per-run summary statistics |

## My Contributions

Within the team project, my work focused on system integration and reproducibility.

- Integrated YOLO-based component detection, junction extraction, LTspice schematic generation, and LLM-assisted SPICE netlist generation into a unified Python pipeline.
- Refactored a GUI-coupled circuit-recognition baseline into a callable module for non-interactive schematic generation within an end-to-end workflow.
- Organized timestamped PNG, JSON, `.asc`, and SPICE artifacts to support stage-by-stage debugging.
- Compared YOLOv5- and YOLOv8-based detector workflows for hand-drawn circuit recognition.

## Current Scope

This repository is a curated recovered snapshot for portfolio purposes.

The included orchestration code and sample artifacts demonstrate:

- component detection,
- junction extraction,
- LTspice `.asc` generation,
- LLM-assisted SPICE netlist generation.

The original semantic classifier module and Tkinter client-server GUI source were not included in the recovered project snapshot. The pipeline design retains a semantic-analysis interface, but that stage is not currently reproducible from this repository alone.

## Reproducibility Notes

This repository intentionally does **not** redistribute:

- trained model weights,
- datasets,
- third-party source trees,
- API keys or runtime credentials.

See `docs/third_party_attribution.md` and `docs/recovery_scope.md` for details.

## Project Context

This project explored a sketch-to-simulation workflow for electronics education and EDA automation.

```text
camera-captured circuit sketch
→ object detection
→ schematic reconstruction
→ SPICE netlist generation
→ circuit-level interpretation
```
