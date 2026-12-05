# Reproducing the experiments

Run all commands from the repository root with Python 3.11 or newer and an activated virtual environment.

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python scripts/evaluate.py
```

The evaluation script overwrites the generated GIFs, diagnostic plots, and measurement files under `results/`. Keep a copy of the recorded files if you want to compare runs. Runtime and memory measurements depend on the computer and installed library versions; the JSON file records the measurement environment.

## Inputs and settings

The four recipes in `examples/` contain the image path, painted mask polygons, motion arrows, and rendering settings. The report names Rapids, Falls, Clouds, and Waves correspond to `river`, `waterfall`, `clouds`, and `synthetic` respectively. The photographs and their source credits are listed in [example_sources.json](example_sources.json).

Each bundled recipe uses 24 uniformly spaced frames, 12 fps, feather radius 12, and a blend fraction of 0.4. The evaluation compares four variants for every image:

| Variant | Change from the recipe |
|---|---|
| `full` | Original settings |
| `no_blend` | Disable temporal blending |
| `no_feather` | Set feather radius to zero |
| `large_motion` | Set motion intensity to 2 |

The river benchmark also uses maximum image dimensions of 256, 512, and 768 pixels. Each timing is a single measured run, including preparation, frame rendering, metric calculation, and GIF encoding.

## Reading the results

- [metrics.json](../results/metrics.json) contains settings, environment details, frame-transition differences, and benchmark measurements.
- [metrics.csv](../results/metrics.csv) contains one row per image and variant.
- [gifs/](../results/gifs/) contains the animations and ablations.
- [figures/](../results/figures/) contains pipeline views, selected frames, and comparison plots.

`seam_ratio` is the last-to-first mean absolute frame difference divided by the median adjacent-frame difference. The differences are measured inside the painted region on RGB frames before GIF quantization. `static_max_error` measures the maximum change outside that region. `boundary_change_mae` measures change on painted pixels touching the unpainted region. These diagnostics describe temporal continuity and spatial stability; they do not measure visual realism.

## Report coverage

The bundled evaluation reproduces the basic method, Table I ablations, and resolution benchmarks. The offline dynamic-programming frame-selection experiment in Section IV-D and Table II of the final report is not included in this repository. Its script and recorded results are needed to reproduce that experiment; the editor and evaluation script here use uniformly spaced frames.

## Quick check

To render just one example without rerunning all measurements:

```bash
python -m stillflow render --example examples/river.json --output outputs/river.gif
```

This saves the GIF and an accompanying `outputs/river.metrics.json` file. The `outputs/` folder is ignored by Git.
