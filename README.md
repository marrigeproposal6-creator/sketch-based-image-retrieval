# Sketch-Based Image Retrieval System

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow 2.x](https://img.shields.io/badge/TensorFlow-2.15+-orange.svg)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A complete pipeline for **retrieving real images from hand-drawn sketches**: compare CNN backbones, fine-tune the best models, and (optionally) run a GUI for sketch-based search.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Workflow](#workflow)
- [Results Summary](#results-summary)
- [Google Colab](#google-colab)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This repository implements a **sketch-to-image retrieval** system:

1. **Compare** multiple CNN architectures (VGG16, VGG19, ResNet50, EfficientNet variants) on your dataset.
2. **Fine-tune** the top models (VGG16 & ResNet50) for better retrieval accuracy.
3. **Run inference** via a GUI: draw a sketch and get the most similar images from your image database.

Compatible with **local (Windows/Ubuntu)** and **Google Colab**.

---

## Features

- **Model comparison**: EfficientNetV2-B3, ResNet50, VGG16, VGG19, EfficientNetB0/B1/B7 with cosine similarity and diversity metrics.
- **Fine-tuning**: Train VGG16 and ResNet50 on your own categories for improved retrieval.
- **Structured outputs**: CSV comparison tables, saved models, and optional PNG visualizations.
- **Colab-ready**: Notebooks and scripts detect environment and set paths automatically.

---

## Project Structure

```
sketch-based image retrieval system/
├── CNNS_comparisions/       # CNN comparison scripts and notebook
│   ├── compare_notebook.ipynb
│   ├── extract_png.py       # CSV → PNG table (optional)
│   └── README.md
├── finetuning/              # Fine-tune VGG16 & ResNet50
│   ├── Finetune_Top 2_models.ipynb
│   ├── finetuning_results/  # Saved models and comparison CSV
│   └── README.md
├── final_result/            # Model comparison results
│   └── model_comparison/
│       └── comparison_table.csv
├── Model/                   # Saved model weights (e.g. VGG fine-tuned)
├── Updated_categories/      # Image database (by category) — required
├── Testing samples/        # Test sketches for evaluation
├── requirements.txt
├── LICENSE
└── README.md
```

| Directory | Description |
|-----------|-------------|
| `CNNS_comparisions` | Compare CNN backbones; see `CNNS_comparisions/README.md`. |
| `finetuning` | Fine-tune top models; see `finetuning/README.md`. |
| `final_result` | Comparison tables and CSVs. |
| `Updated_categories` | **Required.** Your images organized by category. |
| `Testing samples` | Test sketches for evaluation. |
| `Model` | Saved fine-tuned model (e.g. `.keras`). |

**Inference / GUI:** If you have an `inference/` folder with `test_tf219.py` and `image_retrieval2_tf219.py`, run from there for the sketch-draw-and-retrieve app.

---

## Installation

### Prerequisites

- **Python 3.8 – 3.10** (for TensorFlow compatibility)
- (Optional) GPU with CUDA/cuDNN for faster training

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/marrigeproposal6-creator/sketch-based-image-retrieval.git
   cd sketch-based-image-retrieval
   ```

2. **Create and activate a virtual environment (recommended)**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## Quick Start

1. **Prepare data**  
   Put your images in `Updated_categories/` (e.g. one subfolder per class). Add test sketches in `Testing samples/`.

2. **Compare models (optional)**  
   ```bash
   cd CNNS_comparisions
   # Run the notebook compare_notebook.ipynb (Jupyter/Colab) or use the comparison logic inside it.
   ```
   Results are written to `final_result/model_comparison/` (e.g. `comparison_table.csv`).

3. **Fine-tune best models**  
   ```bash
   cd finetuning
   # Run Finetune_Top 2_models.ipynb or finetune_script.py if available
   ```
   Fine-tuned models and comparison CSV go to `finetuning/finetuning_results/`.

4. **Run inference (if you have the GUI)**  
   ```bash
   cd inference
   python test_tf219.py
   # Or with pretrained only: python test_tf219.py pretrained
   ```

---

## Workflow

```
Updated_categories + Testing samples
         ↓
   CNNS_comparisions (compare backbones)
         ↓
   final_result/comparison_table.csv
         ↓
   finetuning (VGG16 / ResNet50)
         ↓
   finetuning_results/ + Model/
         ↓
   inference GUI (draw sketch → retrieve images)
```

---

## Results Summary

From the included comparison and fine-tuning runs:

**Model comparison (cosine similarity / diversity):**

| Model           | Cosine Similarity | Diversity Index |
|----------------|-------------------|------------------|
| VGG16          | **0.900**         | 3.62             |
| ResNet50       | 0.897             | 3.57             |
| VGG19          | 0.889             | 3.65             |
| EfficientNetV2-B3 | 0.768         | 3.23             |

**After fine-tuning:**

| Model    | Val Acc Before | Val Acc After | Similarity After |
|----------|----------------|---------------|------------------|
| VGG16    | ~40%           | **~71%**      | **94.0%**        |
| ResNet50 | ~44%           | ~59%          | 89.8%            |

VGG16 fine-tuned is the recommended choice for retrieval.

---

## Google Colab

1. Upload the project folder to Google Drive (e.g. `My Drive/sketch-based image retrieval system`).
2. In a Colab notebook, mount Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Open and run:
   - `CNNS_comparisions/compare_notebook.ipynb` for comparison.
   - `finetuning/Finetune_Top 2_models.ipynb` for fine-tuning.
4. In the notebook, set `BASE_DIR` to your Drive path (e.g. `'/content/drive/MyDrive/sketch-based image retrieval system'`).

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Path / Module not found** | Ensure you run scripts from the repo root or the correct subfolder; check `BASE_DIR` in notebooks. |
| **Model not found at inference** | Run fine-tuning first, or use `python test_tf219.py pretrained`. |
| **TensorFlow / Keras errors** | Use TensorFlow 2.15+ and Python 3.8–3.10. |
| **Out of memory** | Reduce `BATCH_SIZE` in comparison/finetuning notebooks. |

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## Contributing

1. Fork the repo, create a branch, make your changes.
2. Run notebooks/scripts to ensure nothing is broken.
3. Open a Pull Request with a short description of the change.

If you use this project in research or a product, a citation or link back to this repository is appreciated.

---

## Publishing on GitHub

1. Repo already exists: [marrigeproposal6-creator/sketch-based-image-retrieval](https://github.com/marrigeproposal6-creator/sketch-based-image-retrieval).
2. From the project root, run:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: sketch-based image retrieval system"
   git branch -M main
   git remote add origin https://github.com/marrigeproposal6-creator/sketch-based-image-retrieval.git
   git push -u origin main
   ```
4. If `Updated_categories/` or `Testing samples/` are large, consider [Git LFS](https://git-lfs.github.com/) or adding them to `.gitignore` and documenting where to download data in the README.
