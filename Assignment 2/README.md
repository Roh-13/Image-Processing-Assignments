# Assignment 2 — Skeletonization & Distance Transforms

Image Processing | CS40019 | IIT Kharagpur | Autumn 25–26

---

Three binary images (Flower, Idol, Vase) are put through a morphological pipeline. The goal was to implement the Chamfer distance transform and medial axis from scratch and understand how skeletonization works in practice.

## Results

### Flower

| Input | Chamfer Distance | Medial Axis | Skeleton Overlay |
|:---:|:---:|:---:|:---:|
| ![](Flower_binary.png) | ![](Flower_binary_chamfer_distance.png) | ![](Flower_binary_medial_axis.png) | ![](Flower_binary_skeleton_overlay.png) |

### Vase

| Input | Chamfer Distance | Medial Axis | Skeleton Overlay |
|:---:|:---:|:---:|:---:|
| ![](Vase_binary.png) | ![](Vase_binary_chamfer_distance.png) | ![](Vase_binary_medial_axis.png) | ![](Vase_binary_skeleton_overlay.png) |

### Idol

| Input | Chamfer Distance | Medial Axis | Skeleton Overlay |
|:---:|:---:|:---:|:---:|
| ![](Idol_binary.png) | ![](Idol_binary_chamfer_distance.png) | ![](Idol_binary_medial_axis.png) | ![](Idol_binary_skeleton_overlay.png) |

---

**Chamfer distance** — two-pass 3×3 approximation of Euclidean distance. The heatmap shows how far each foreground pixel is from the nearest edge, so the "brightest" part of the shape is the furthrest from the edge.

**Medial axis** — iterative algorithm that strips away boundary pixels while keeping the shape connected. It results in a skeleton of the image

**Skeleton overlay** — the skeleton drawn in red on top of the original binary image, just to visualise the skeleton better.

---

## Files

| File | Description |
|------|-------------|
| `assignment2.ipynb` | Main notebook |
| `Assignment-2.pdf` | Question sheet (I was in Group C) |
| `Assignment-2-Report.pdf` | Report |
| `*_binary.png` | Binary inputs |
| `*_chamfer_distance.png` | Distance transform heatmaps |
| `*_medial_axis.png` | Skeleton images |
| `*_skeleton_overlay.png` | Overlay visualisations |

### Dependencies:

```bash
pip install numpy matplotlib Pillow scikit-image scipy
```
