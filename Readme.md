# Automatic Image Colorization

This project implements an optimization-based automatic image colorization method inspired by Levin et al. The method converts color images to grayscale, uses color hints from random or manual scribbles, propagates chrominance values based on grayscale pixel similarity, and evaluates the colorized results using PSNR and SSIM.

## Main Files

### `Final.ipynb`

Main notebook containing the full implementation, experiments, visualizations, manual scribble input, and evaluation.

### `Final_Project_cc151_cli122.docx`

Project proposal/report document.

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

## Notes

Images are resized to `128x128` because solving the sparse linear system at higher resolutions is computationally expensive. This keeps the experiments practical while still demonstrating the color propagation behavior.

The `src/` folder and older notebook files are not required for the final version. The main implementation is contained in `Final.ipynb`.
