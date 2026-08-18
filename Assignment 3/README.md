# Assignment 3 — Morphological Texture Segmentation

Image Processing | CS40019 | IIT Kharagpur | Autumn 25–26
---

The idea here was to use morphological operations to segment textures in grayscale images - no learning based methods just basic operations of erosion, dilation, gradient and thresholding chained together. I also ran the same pipeline using LLM-generated code on `pic1.jpg` and compared results.

## Results

### pic1 — Sand grains (microscopy image)

| Original | Equalized | Morphological Gradient |
|:---:|:---:|:---:|
| ![](pic1.jpg) | ![](pic1_equalized.jpg) | ![](pic1_grad.jpg) |

| Erosion | Dilation | Boundary |
|:---:|:---:|:---:|
| ![](pic1_erosion.jpg) | ![](pic1_dilation.jpg) | ![](pic1_boundary.jpg) |

### pic2

| Original | Equalized | Boundary |
|:---:|:---:|:---:|
| ![](pic2.jpg) | ![](pic2_equalized.jpg) | ![](pic2_boundary.jpg) |

### pic3

| Original | Equalized | Boundary |
|:---:|:---:|:---:|
| ![](pic3.png) | ![](pic3_equalized.png) | ![](pic3_boundary.png) |

---

## LLM comparison (pic1)

| Step | Mine | LLM |
|:----:|:----:|:---:|
| Equalized | ![](pic1_equalized.jpg) | ![](pic1_llm_equalized.jpg) |
| Gradient | ![](pic1_grad.jpg) | ![](pic1_llm_grad_seg_gradient.jpg) |
| Boundary | ![](pic1_boundary.jpg) | ![](pic1_llm_grad_boundary.jpg) |

---

## Pipeline

```
Input -> Grayscale -> Histogram Equalization -> Morphological Gradient
      -> Erosion / Dilation -> Opening & Closing -> Segmentation -> Boundary overlay
```

Output files follow the pattern `{img_name}_{step}.ext` — e.g. `pic1_erosion.jpg`, `pic2_boundary.jpg`.

---

## Files

| File | Description |
|------|-------------|
| `assignment3.ipynb` | Main notebook |
| `Assignment3LLM.ipynb` | LLM-generated implementation |
| `Assignment 3.pdf` | Question sheet (Group C) |
| `Assignment3Report.pdf` | Report |
| `pic1.jpg`, `pic2.jpg`, `pic3.png` | Input images |
| `pic1_llm_*` | LLM outputs for comparison |


### Dependencies:

```bash
pip install numpy matplotlib Pillow scikit-image scipy
```