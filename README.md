<div align="center">

# CoinVision — Coin Counting & Classification

### Classical computer vision pipeline for detecting, separating, counting, and classifying coins using Otsu thresholding, distance transform, and Watershed segmentation

[![Python](https://img.shields.io/badge/Python-3.10%2B-22D3EE?style=for-the-badge&logo=python&logoColor=F4F7FF&labelColor=060B16)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-3B82F6?style=for-the-badge&logo=opencv&logoColor=F4F7FF&labelColor=060B16)](https://opencv.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Image%20Processing-10B981?style=for-the-badge&logo=numpy&logoColor=F4F7FF&labelColor=060B16)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-8B5CF6?style=for-the-badge&logo=jupyter&logoColor=F4F7FF&labelColor=060B16)](https://jupyter.org/)

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Tech Stack](#tech-stack)

</div>

---

## Overview

**CoinVision** is a university **Computer Vision & Digital Image Processing** project that automatically detects, separates touching coins, counts, and classifies coins using purely classical image-processing techniques—no deep learning required.

---

## Features

- **Automatic Segmentation**: Compares **Otsu Thresholding** vs. **Adaptive Mean Thresholding** with CLAHE contrast enhancement and Gaussian denoising.
- **Touching Coin Separation**: Uses morphological opening/closing, **Distance Transform**, connected components, and **Watershed Segmentation** to split adjacent coins.
- **Size-Based Classification & Value**: Estimates coin radius via minimum enclosing circles and categorizes coins into `XS`, `S`, `M`, `L`, and `XL` classes to compute total value.
- **Quantitative Evaluation**: Measures Count Accuracy, **MAE**, **RMSE**, over-detection rate, under-detection rate, and automatically surfaces failure cases.
- **Interactive Notebook & CSV Export**: Batch-process images, visualize every pipeline stage, interact via `ipywidgets`, and export evaluation metrics to CSV.

---

## Architecture

### Computer Vision Pipeline

```mermaid
flowchart LR
    A["Input Image"] --> B["Grayscale + CLAHE + Gaussian Blur"]
    B --> C["Otsu / Adaptive Thresholding"]
    C --> D["Morphological Opening & Closing"]
    D --> E["Distance Transform"]
    E --> F["Watershed Segmentation"]
    F --> G["Connected Components & Enclosing Circle"]
    G --> H["Size Classification (XS–XL) & Total Value"]
```

### Classification Classes

| Class | Category | Basis |
| :---: | :--- | :--- |
| `XS` | Extra Small | Minimum enclosing circle radius |
| `S` | Small | Minimum enclosing circle radius |
| `M` | Medium | Minimum enclosing circle radius |
| `L` | Large | Minimum enclosing circle radius |
| `XL` | Extra Large | Minimum enclosing circle radius |

### Directory Structure

```text
Coin-Counting-Classification-System/
├── Coin_Counting_Classification.ipynb  # Complete interactive pipeline notebook
├── requirements.txt                    # Python dependencies
├── .gitignore
└── README.md
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3.10+ | Core implementation |
| **Computer Vision** | OpenCV | Filtering, thresholding, morphology & Watershed |
| **Numerics & Data** | NumPy + Pandas | Array math & CSV evaluation metrics |
| **Visualization** | Matplotlib + Pillow | Stage visualization & image handling |
| **Interactivity** | `ipywidgets` + Jupyter / Colab | Interactive notebook controls |

---

## Getting Started

```bash
# Clone repository
git clone https://github.com/martinwassimx/Coin-Counting-Classification-System.git
cd Coin-Counting-Classification-System

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook Coin_Counting_Classification.ipynb
```

You can also upload `Coin_Counting_Classification.ipynb` directly to **Google Colab**.

---

## Limitations & Roadmap

Because classification currently relies on detected radius, results can be sensitive to camera distance, lighting, shadows, perspective distortion, and overlapping coins. Planned improvements:

- [ ] Automatic coin scale calibration & perspective correction
- [ ] Color and texture feature extraction
- [ ] Denomination recognition with CNN / YOLO comparison
- [ ] Web-based detection interface

### Team

| Member | Contribution |
| :--- | :--- |
| **Martin** | Preprocessing & Segmentation |
| **Marwan** | Thresholding & Morphology |
| **Amr** | Watershed & Detection |
| **Seif** | Classification, Evaluation & Analysis |

---

## License

Academic Computer Vision Project. All Rights Reserved © 2026 **Martin Wassim**.

---

<div align="center">

**[Portfolio](https://www.martinx.work/) · [GitHub](https://github.com/martinwassimx) · [LinkedIn](https://www.linkedin.com/in/martin-wassim/) · [Systemize EG](https://www.systemize-eg.tech/) · [Email](mailto:martinwassims@gmail.com)**

<sub>Built & maintained by <b>Martin Wassim</b> · © 2026</sub>

</div>
