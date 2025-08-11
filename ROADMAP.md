# Project Roadmap

A high-level reference for your geospatial machine learning project, guiding you from environment setup through a first modeling prototype.

---

## Prioritized Tasks

| Priority | Task                             | Estimated Effort | Dependencies               |
|----------|----------------------------------|------------------|----------------------------|
| 1        | Environment Setup                | 1–2 days         | None                       |
| 2        | Data Acquisition & Inspection    | 1–2 days         | Environment Setup          |
| 3        | Ingestion Pipeline               | 3–4 days         | Data Acquisition & Inspection |
| 4        | Exploratory Data Analysis (EDA)  | 2–3 days         | Ingestion Pipeline         |
| 5        | Modeling Prototype               | 4–7 days         | Completed EDA              |

---

## Task Details

1. Environment Setup  
   - Create a reproducible virtual environment (conda or venv)  
   - Install GDAL, rasterio, geopandas, scikit-learn, and PyTorch/TensorFlow  
   - Provide an `environment.yml` or `setup.sh` for onboarding  

2. Data Acquisition & Inspection  
   - Download sample GECS test data  
   - Visually inspect files in QGIS or via a Python preview script  
   - Log formats, resolutions, coordinate reference systems, and licensing  

3. Ingestion Pipeline  
   - Develop `src/data_ingest.py` to batch-process imagery and vector data  
   - Standardize to EPSG:4326, validate data types, and handle reprojections  
   - Output cleaned data to `data/processed/`  

4. Exploratory Data Analysis (EDA)  
   - Build `notebooks/exploration.ipynb` with band histograms, spatial overlays, and label counts  
   - Map sample tiles using Folium or Matplotlib  
   - Document anomalies and coverage gaps in a summary report  

5. Modeling Prototype  
   - Implement a baseline model (e.g., U-Net for segmentation)  
   - Set up a minimal train/validation loop and logging of IoU/mAP metrics  
   - Save checkpoints and record results for iteration  

---

## Future Considerations

- Automate linting, tests, and nightly data pulls via GitHub Actions  
- Adopt a changelog convention and semantic versioning for your codebase  
- Integrate model versioning with MLflow or DVC  
- Plan a lightweight deployment (Streamlit/GIS portal) and monitoring dashboard  

