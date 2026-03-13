# Fine-Tuning VGG16 & ResNet50

This directory contains code to fine-tune VGG16 and ResNet50 models for image retrieval tasks.

## Contents
- `finetune_script.py`: A Python script version of the notebook, ready for both Local and Colab execution.
- `Finetune_Top 2_models.ipynb`: The original Jupyter Notebook (requires manual path update for some environments).
- `requirements.txt`: Python dependencies.

---

## 🚀 Running Locally (Ubuntu)

### Prerequisites

Ensure you have Python 3.8+ installed.

1.  **Open Terminal** and navigate to this directory:
    ```bash
    cd /path/to/Updated_model/finetuning
    ```

2.  **Create a Virtual Environment (Recommended):**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```


### Execution

Run the script:
```bash
python finetune_script.py
```

The script automatically detects it is running locally and sets the `BASE_DIR` to the parent directory (`../`), so it can find `Updated_categories` and `Testing samples`.

**Output:**
- Results are saved in `../finetuning/finetuning_results/` (relative to `finetuning` folder).
- A summary CSV is saved as `finetuning_summary.csv`.

---

## ☁️ Running on Google Colab

### Option 1: Using the Script (Recommended)
1.  Upload the entire `Updated model` folder to your Google Drive (`My Drive`).
2.  Open a new Notebook in Colab.
3.  Mount Drive:
    ```python
    from google.colab import drive
    drive.mount('/content/drive')
    ```
4.  Navigate to the folder:
    ```python
    import os
    os.chdir('/content/drive/MyDrive/Updated model/finetuning')
    ```
5.  Run the script:
    ```python
    !python finetune_script.py
    ```

### Option 2: Using the Notebook (`Finetune_Top 2_models.ipynb`)
If you prefer using the existing notebook, you must update the **Path Configuration** cell to match your Drive structure.

**Copy and paste this code into the second code cell of the notebook:**

```python
import sys
import os

if 'google.colab' in sys.modules:
    # Google Colab paths
    from google.colab import drive
    drive.mount('/content/drive')
    # ENSURE THIS PATH MATCHES YOUR UPLOAD LOCATION
    BASE_DIR = '/content/drive/MyDrive/Updated model' 
else:
    # Local paths
    import os
    # If running from 'finetuning' folder, go up one level
    if os.path.basename(os.getcwd()) == 'finetuning':
        BASE_DIR = os.path.dirname(os.getcwd())
    else:
        BASE_DIR = os.getcwd()

DATA_DIR = os.path.join(BASE_DIR, 'Updated_categories')
TEST_IMAGES_DIR = os.path.join(BASE_DIR, 'Testing samples')
RESULTS_DIR = os.path.join(BASE_DIR, 'finetuning', 'finetuning_results')
MODELS_DIR = os.path.join(RESULTS_DIR, 'models')

# Create directories
os.makedirs(RESULTS_DIR, exist_ok=True)
os.makedirs(MODELS_DIR, exist_ok=True)

print(f"✓ Data directory: {DATA_DIR}")
print(f"✓ Results directory: {RESULTS_DIR}")
```

This configuration ensures the notebook can find the data regardless of whether it's running locally or on Colab.
