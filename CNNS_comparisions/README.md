# Model Comparison Documentation

This directory contains scripts for comparing different CNN architectures (EfficientNetV2-B3, ResNet50, VGG16, VGG19, EfficientNetB0, EfficientNetB1, EfficientNetB7) on an image retrieval task.

## Prerequisites (Local Ubuntu)

Ensure you have Python 3.8 or higher installed.

1.  **Update system packages:**
    ```bash
    sudo apt update
    sudo apt install python3-pip python3-venv
    ```

2.  **Create a Virtual Environment (Recommended):**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Running Locally

To run the comparison script:

```bash
cd "CNNS_comparisions"
python compare_script.py
```

The script will automatically detect that it is running locally and set the `BASE_DIR` to the parent directory (`../`).

### Expected Output
- Results will be saved in `../results_comparision/model_comparison/`.
- Comparison tables (images) will be in `../results_comparision/model_comparison/comparison_tables/`.
- A summary CSV will be saved as `../results_comparision/model_comparison/comparison_table.csv`.

## Running on Google Colab

1.  **Upload the Project:**
    - Upload the entire `Updated model` folder to your Google Drive.
    - Ensure the path is `/content/drive/MyDrive/Updated model`.

2.  **Open the Notebook:**
    - Open `compare_notebook.ipynb` in Colab.

3.  **Path Configuration:**
    - The notebook includes a cell to mount Google Drive automatically.
    - If your project is in a different location on Drive, update the `BASE_DIR` variable in the first code cell.

    ```python
    if 'google.colab' in sys.modules:
        from google.colab import drive
        drive.mount('/content/drive')
        BASE_DIR = '/content/drive/MyDrive/sketch retrieval' # Update if needed
    ```

4.  **Run All Cells:**
    - Perform `Runtime > Run all` to execute the comparison.

## Directory Structure
- `cnns_comparisions/`: Contains this documentation and scripts.
- `Updated_categories/`: Database of category images.
- `Testing samples/`: Images used for testing the retrieval.
- `results_comparision/`: Generated results.
