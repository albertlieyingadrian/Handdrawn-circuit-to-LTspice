# Third-Party Components and Attribution

## Upstream Baseline and Representative Demo Assets

This repository uses representative demo assets associated with the upstream
[`mputak/circuitrecognition`](https://github.com/mputak/circuitrecognition)
baseline to make the recognition-to-schematic workflow easy to inspect.

The files under `samples/` are retained as representative integration artifacts.
They are not presented as a newly collected standalone benchmark dataset.

## External Components Referenced by the Original Project

- Ultralytics YOLOv5 / YOLOv8 for component detection
- `mputak/circuitrecognition` for baseline circuit-recognition and LTspice-generation logic
- Masala-CHAI-related modules for LLM-assisted SPICE netlist generation

Third-party source trees, pretrained weights, datasets, and API credentials are
not redistributed in this repository.

Any future public release of derived source code should be reviewed against the
original upstream licenses and attribution requirements.
