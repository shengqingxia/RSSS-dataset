
# RSSS Dataset

This repository provides access to the dataset collected for **RSSS: Robust Structural Semantic Segmentation for Autonomous Drone Delivery to Door (IROS'25)**.

The dataset contains real-world aerial images of approximately **100 residential houses across six distinct environmental settings**, covering variations in season, weather, illumination, and time of day. It supports research on robust semantic segmentation, structure-aware visual perception, and autonomous drone navigation under diverse environmental conditions.

## Environmental Settings

The dataset covers six representative environmental settings:

- **Summer:** Residential houses surrounded by green vegetation under summer conditions.
- **Fall:** Changes in vegetation color and appearance during autumn.
- **Winter:** Residential environments under winter conditions.
- **Fall + Shadow:** Autumn scenes with prominent shadows and uneven illumination.
- **Winter + Rain:** Winter scenes captured under rainy conditions.
- **Twilight:** Low-light conditions during twilight hours.

![Sample images across six environmental settings](assets/rsss_samples.png)

*Representative aerial images of residential houses across diverse environmental settings.*

## Method Overview

Existing semantic segmentation methods often suffer from performance degradation when environmental conditions change. RSSS addresses this challenge through a **"Let Strong Help Weak"** approach, leveraging reliable segmentation results obtained under favorable conditions to improve those under adverse conditions.

By exploiting the structural properties and spatial layouts of residential houses, which remain largely invariant across environmental changes, RSSS improves semantic segmentation robustness without requiring model retraining for new environments.

![RSSS method overview](assets/rsss_overview.png)

## Dataset Access

The full dataset is available through the following link:

[Download the RSSS Dataset](https://airlab.cs.purdue.edu/datasets#:~:text=semantic%20segmentation%20annotations.-,Download,-More%20information)

## Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{xia2025rsss,
  author = {Shengqing Xia and Jiaxin Du and Chunyi Peng},
  title = {{RSSS: Robust Structural Semantic Segmentation for Autonomous Drone Delivery to Door}},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year = {2025},
  pages = {1651--1658},
  doi = {10.1109/IROS60139.2025.11247732}
}
```
