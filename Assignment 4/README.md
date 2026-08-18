# Assignment 4 — Mean-Shift Segmentation

Image Processing | CS40019 | IIT Kharagpur | Autumn 25–26


---

Mean-shift applied to three photos - a campus view, an orchid, and a pond. The algorithm clusters nearby pixels in colour space to produce flat, region-like segments. Boundaries are then extracted from the segmented output.

## Results

### Campus

| Original | Histogram | Segmented | Boundary |
|:---:|:---:|:---:|:---:|
| ![](Campus.jpg) | ![](Campus_histogram.jpg) | ![](Campus__MeanShift_segmented.jpg) | ![](Campus_MeanShift_boundary.jpg) |

### Orchid

| Original | Histogram | Segmented | Boundary |
|:---:|:---:|:---:|:---:|
| ![](Orchid.jpg) | ![](Orchid_histogram.jpg) | ![](Orchid__MeanShift_segmented.jpg) | ![](Orchid_MeanShift_boundary.jpg) |

### Pond

| Original | Histogram | Segmented | Boundary |
|:---:|:---:|:---:|:---:|
| ![](pond.jpg) | ![](pond_histogram.jpg) | ![](pond__MeanShift_segmented.jpg) | ![](pond_MeanShift_boundary.jpg) |

---

Mean-shift is a non-parametric clustering method as we don't specify the number of cluster but instead each pixel is iteratively shifted toward the local density peak in feature space (colour + position). Pixels that converge to the same peak (or mean) get merged into a segment. The bandwidth parameter helps us control how coarse or fine the segmentation is.

## Files

| File | Description |
|------|-------------|
| `Assignment4.ipynb` | Main notebook |
| `Assignment _4.pdf` | Question sheet (Group C) |
| `Campus.jpg`, `Orchid.jpg`, `pond.jpg` | Input images |
| `*_histogram.jpg` | Colour histograms |
| `*__MeanShift_segmented.jpg` | Segmented images |
| `*_MeanShift_boundary.jpg` | Boundary images |


### Dependencies:

```bash
pip install numpy matplotlib Pillow scikit-image scipy opencv-python
```
