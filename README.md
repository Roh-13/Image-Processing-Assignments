# Image Processing Assignments

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

Assignments from the **Image Processing (CS40019)** course at IIT Kharagpur (Autumn 25–26).  

---

Each assignment is in its own folder with the notebook, output images, and a short writeup. The code is all written from scratch in Python in Jupyter notebooks - no pre-existing libraries beyond numpy for the actual image processing..

**Disclosure**: Generative AI was used (with acknowledgement) in this repo.

| Assignment | Topic | Notebook |
|---|---|---|
| 2 | Binary Morphology & Skeletonization | [`assignment2.ipynb`](Assignment%202/assignment2.ipynb) |
| 3 | Morphological Texture Segmentation | [`assignment3.ipynb`](Assignment%203/assignment3.ipynb) |
| 4 | Mean-Shift Segmentation | [`Assignment4.ipynb`](Assignment%204/Assignment4.ipynb) |

---

## Assignment 2 — Skeletonization & Distance Transforms

Chamfer distance, medial axis, and skeleton overlay on three binary images.

<table>
  <tr>
    <th align="center">Input</th>
    <th align="center">Chamfer Distance</th>
    <th align="center">Medial Axis</th>
    <th align="center">Skeleton Overlay</th>
  </tr>
  <tr>
    <td align="center"><img src="Assignment 2/Vase_binary.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Vase_binary_chamfer_distance.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Vase_binary_medial_axis.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Vase_binary_skeleton_overlay.png" width="160"/></td>
  </tr>
  <tr>
    <td align="center"><img src="Assignment 2/Flower_binary.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Flower_binary_chamfer_distance.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Flower_binary_medial_axis.png" width="160"/></td>
    <td align="center"><img src="Assignment 2/Flower_binary_skeleton_overlay.png" width="160"/></td>
  </tr>
</table>

[Link to Assignment 2](Assignment%202/)

---

## Assignment 3 — Texture Segmentation

Histogram equalization -> morphological gradient -> erosion/dilation -> boundary extraction. Also includes a comparison with LLM-generated code for the same problem set.

<table>
  <tr>
    <th align="center">Original</th>
    <th align="center">Equalized</th>
    <th align="center">Boundary</th>
  </tr>
  <tr>
    <td align="center"><img src="Assignment 3/pic1.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 3/pic1_equalized.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 3/pic1_boundary.jpg" width="210"/></td>
  </tr>
</table>

[Link to Assignment 3](Assignment%203/)

---

## Assignment 4 — Mean-Shift Segmentation

Mean-shift clustering applied to real/RGB photos for colour-based region segmentation.

<table>
  <tr>
    <th align="center">Original</th>
    <th align="center">Segmented</th>
    <th align="center">Boundary</th>
  </tr>
  <tr>
    <td align="center"><img src="Assignment 4/Campus.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 4/Campus__MeanShift_segmented.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 4/Campus_MeanShift_boundary.jpg" width="210"/></td>
  </tr>
  <tr>
    <td align="center"><img src="Assignment 4/Orchid.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 4/Orchid__MeanShift_segmented.jpg" width="210"/></td>
    <td align="center"><img src="Assignment 4/Orchid_MeanShift_boundary.jpg" width="210"/></td>
  </tr>
</table>

[Link to Assignment 4](Assignment%204/)

---
### Dependencies:

```bash
pip install numpy matplotlib Pillow scipy scikit-image opencv-python
```

Disclaimer: This work was done as my assignment in the Image Processing Course and I have open-sourced it here hoping it helps others learn the basics of image processing.