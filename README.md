# Operation Night Shift
## Deep Learning for Phishing URL Detection and HDFS Log Anomaly Detection

### 1. Project Overview

This project implements two deep learning-based security detectors:

- **Phishing URL Detection:** A character-level Convolutional Neural Network (CNN) that classifies URLs as legitimate or phishing.
- **HDFS Log Anomaly Detection:** A Gated Recurrent Unit (GRU) network that identifies anomalous sequences of HDFS log events.

The project also includes traditional machine learning baselines, Red-Team testing, model evaluation, and a prediction script for processing new input data.

### 2. Project Structure

```text
Operation-Night-Shift/
│
├── README.md
├── requirements.txt
├── predict.py
│
├── part1_phishing.ipynb
├── part2_logs.ipynb
├── part3_handover.ipynb
│
├── models/
│   ├── cnn.pt
│   └── rnn.pt
│
├── redteam_urls.csv
├── redteam_predictions.csv
├── blocks20.csv
├── blocks20_predictions.csv
│
└── DLC_A2_TeamName_report.pdf
```

*Note: The structure above represents the main project files. Additional output files or saved baseline models may be included if generated.*

### 3. Requirements

- Python 3.10 or newer
- PyTorch
- pandas
- NumPy
- scikit-learn
- matplotlib
- joblib

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 4. Dataset Preparation

The datasets are not included in the project archive. They must be downloaded separately.

**Part 1 – PhiUSIIL Phishing URL Dataset**

Download `PhiUSIIL_Phishing_URL_Dataset.csv`.

Required columns:
- `URL`
- `Domain`
- `label`

The original labels are inverted during preprocessing so that:
- `1` = Phishing
- `0` = Legitimate

**Part 2 – Loghub HDFS Dataset**

Download `HDFS_v1.zip` and extract the preprocessed files.

Required files:
- `Event_traces.csv`
- `anomaly_label.csv`
- `HDFS.log_templates.csv`

The log events and anomaly labels are joined using `BlockId`. A stratified sample of 150,000 blocks is used.

Place the downloaded datasets in the locations specified in the dataset-loading cells of the notebooks.

### 5. Execution Order

Run the notebooks in the following order:

**Step 1 – `part1_phishing.ipynb`**

- Load and explore the PhiUSIIL dataset.
- Perform domain-based data splitting.
- Train and evaluate the TF-IDF baseline.
- Build and train the character-level CNN.
- Conduct Red-Team testing.

**Step 2 – `part2_logs.ipynb`**

- Load and preprocess the HDFS dataset.
- Create the block-level train, validation, and test splits.
- Train the event-count baseline.
- Build and train the GRU model.
- Evaluate seen and unseen sequences.
- Perform the event-order experiment.
- Analyze selected anomaly blocks.

**Step 3 – `part3_handover.ipynb`**

- Prepare the prediction inputs.
- Run the prediction script on Red-Team URLs.
- Run predictions on 20 randomly selected HDFS test blocks.
- Evaluate the prediction outputs and operational forecasts.

### 6. Prediction Tool

The `predict.py` script loads a saved model and its validation threshold, processes an input CSV file, and generates predictions.

**Usage:**

```bash
python predict.py input.csv output.csv
```

The input CSV must contain one of the following columns:

- `url` – for phishing URL detection.
- `events` – for HDFS log anomaly detection.

Example URL input:

```csv
url
https://example.com
http://example.org
```

Example HDFS input:

```csv
events
"E5 E22 E5 E11 E9"
"E5 E5 E22 E7"
```

The output CSV contains the original input data and two additional columns:

- `score` – predicted probability between 0 and 1.
- `alert` – classification result (1 = alert, 0 = no alert).

The script uses the saved validation threshold from the corresponding model checkpoint.

### 7. Saved Models

The `models/` directory contains the trained deep learning checkpoints:

- `cnn.pt` – trained character-level CNN.
- `rnn.pt` – trained GRU model.

The checkpoints contain the model parameters, vocabulary, sequence length, and validation threshold required for inference.

### 8. Prediction Outputs

The project includes the following prediction files:

- `redteam_predictions.csv` – CNN predictions for the ten manually created Red-Team URLs.
- `blocks20.csv` – input data containing 20 randomly selected HDFS test blocks.
- `blocks20_predictions.csv` – GRU predictions for the selected HDFS blocks.

### 9. Reproducibility

The experiments use random seed 42. Data splitting, model training, and evaluation are documented in the executed Jupyter notebooks.

The validation set is used for model selection and threshold selection. The test set is reserved for final evaluation.

### 10. Notes

- Original datasets are not included in the submission archive.
- URLs are treated as strings and are never opened or visited.
- Model checkpoints must remain in the `models/` directory for `predict.py` to work with its default configuration.
- All reported metrics and experimental results are documented in the final report.
