# Automatic Image Colorization

This project implements an optimization-based automatic image colorization method inspired by Levin et al. The method converts color images to grayscale, uses color hints from random or manual scribbles, propagates chrominance values based on grayscale pixel similarity, and evaluates the colorized results using PSNR and SSIM.

## Main Files

### `Final.ipynb`

Main notebook containing the full implementation, experiments, visualizations, manual scribble input, and evaluation.

### `Initial_Proposal.docx`

Project initial proposal/report document.

### `445 Final Projec cli122_cc151.pdf`

Project Final proposal/report document.

### `data/color/`

Contains the original color images used for experiments.

### `results/`

Contains generated visual comparisons, metric plots, and CSV evaluation results.

## Method Overview

The colorization pipeline follows these steps:

1. Load an original color image.
2. Resize the image to `128x128` for computational efficiency.
3. Convert the image to grayscale.
4. Generate color hints using selected scribble ratios: `1%`, `3%`, and `10%`.
5. Build a sparse affinity matrix based on local grayscale intensity similarity.
6. Solve sparse linear systems to propagate chrominance values.
7. Reconstruct the final RGB colorized image.
8. Evaluate the result using PSNR and SSIM.
9. Save visual comparisons and metric results.

The notebook also includes a coordinate-based manual scribble input function for user-guided color hints.

## Improved Affinity Weighting

This part compares two affinity weighting methods:

- **Baseline uniform weighting:** each neighboring pixel receives the same weight.
- **Improved Gaussian weighting:** neighboring pixels with more similar grayscale intensity receive stronger weights.

This comparison tests whether grayscale-aware affinity weighting improves color propagation. The notebook runs both methods on the same images and color hints, then compares the results using PSNR, SSIM, and visual comparison figures.

## Requirements

The project uses Python and the following libraries:

- `numpy`
- `pandas`
- `matplotlib`
- `opencv-python`
- `scipy`
- `scikit-image`

If needed, install them with:

```bash
pip install numpy pandas matplotlib opencv-python scipy scikit-image
```

## How to Run

Open the project folder:

```bash
cd CS445_FinalProject
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Final.ipynb
```

Run the notebook cells from top to bottom.

The notebook will:

- Load the images from `data/color/`
- Run colorization experiments on apple, car, and sunflower images
- Test three scribble ratios: `0.01`, `0.03`, and `0.10`
- Save result images to `results/`
- Save quantitative metrics to `results/metrics_colorization_128.csv`
- Save the metric trend plot to `results/metric_trends_128.png`
- Save the affinity comparison table to `results/affinity_comparison.csv`
- Save comparison figures as `results/week4_affinity_comparison_*.png`

## Manual Scribble Input

The notebook includes an additional coordinate-based manual scribble function. Instead of drawing interactively with the mouse, users specify scribble locations as pixel coordinates.

Example:

```python
manual = create_manual_scribbles_from_points(
    "car.jpg",
    target_size=(128, 128),
    brush_size=4,
    scribbles=[
        ([0, 90, 255], [(45, 70), (60, 65), (80, 62), (95, 70)]),
        ([255, 255, 255], [(15, 20), (110, 20), (20, 110), (110, 110)]),
        ([20, 20, 20], [(45, 88), (95, 88), (68, 50)])
    ]
)
```

Then run:

```python
manual_result = run_colorization_with_manual_scribbles(
    manual,
    show=True,
    save=True
)
```

This saves the manual scribble result in the `results/` folder.

## Output

The main outputs are:

- Colorized image comparison figures
- Manual scribble colorization result
- PSNR and SSIM metric table
- PSNR/SSIM trend plot across scribble ratios
- Baseline-vs-improved affinity comparison figures
- Affinity comparison CSV file

## Notes

Images are resized to `128x128` because solving the sparse linear system at higher resolutions is computationally expensive. This keeps the experiments practical while still demonstrating the color propagation behavior.
