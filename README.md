# Geospatial ML Project

## Overview
This project develops machine learning models for geospatial analysis—terrain classification, resource detection, and spatial pattern recognition.

## Structure
- `data/` – raw and processed datasets  
- `notebooks/` – exploratory and modeling notebooks  
- `src/` – data pipelines and training scripts  
- `models/` – serialized model files  
- `reports/` – figures and evaluation reports  

## Setup

1. Create a virtual environment:  
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```

## Usage

- **Exploration:** `notebooks/exploration.ipynb`  
- **Modeling:** `notebooks/modeling.ipynb`  
- **Scripts:**  
  ```bash
  python src/data_preprocessing.py
  python src/model_training.py
  ```

## Future Work
- Add Streamlit dashboard  
- Integrate GitHub Actions for CI/CD  
- Expand to anomaly detection
```

