# Stillflow

ROBT310 Image Processing, Group 2, Nazarbayev University.

We animate a single photo by painting a region and drawing motion arrows. The renderer uses NumPy for flow interpolation, backward warping, bilinear sampling, mask feathering, and loop blending.

![Stillflow editor](results/figures/editor.png)

## Run

Requires Python 3.11 or newer. From the project folder:

```bash
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` on Windows PowerShell or `source .venv/bin/activate` on macOS/Linux. Then run:

```bash
python -m pip install -r requirements.txt
python -m stillflow serve
```

Open http://127.0.0.1:8000. Load an example or upload a photo, paint the moving region, add arrows, and render. Save the project to keep the settings or download the GIF.

## Examples and results

Animations: [river](results/gifs/river_full.gif), [waterfall](results/gifs/waterfall_full.gif), [clouds](results/gifs/clouds_full.gif), and [synthetic](results/gifs/synthetic_full.gif).

Measurements are in [results/metrics.csv](results/metrics.csv), with settings and machine details in [results/metrics.json](results/metrics.json). Figures and comparison animations are in [results/](results/).

To render an example from the command line:

```bash
python -m stillflow render --example examples/river.json --output outputs/river.gif
```

## Tests and evaluation

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

Run `python scripts/evaluate.py` to regenerate the example animations, comparisons, figures, and measurements in `results/`. This overwrites the saved results; timings depend on the computer.

The equations and implementation details are in [docs/METHOD.md](docs/METHOD.md). Photo credits are in [docs/example_sources.json](docs/example_sources.json).
