# 🌍 Exoplanet Habitability AI

An AI-powered system for detecting and analyzing exoplanet habitability using machine learning and deep learning techniques.

## 📁 Project Structure

```
exoplanet-habitability-ai/
│
├── data/                    # Data storage
│   ├── raw/                 # Raw, unprocessed data
│   ├── processed/           # Cleaned and transformed data
│   └── external/            # External datasets
│
├── pipelines/               # Data and ML pipelines
│   ├── ingestion.py         # Data loading and importing
│   ├── preprocessing.py     # Data cleaning and normalization
│   ├── feature_engineering.py # Feature creation and selection
│   ├── detection.py         # Exoplanet detection models
│   ├── clustering.py        # Habitability clustering
│   └── visualization.py     # Results visualization
│
├── models/                  # Model storage
│   ├── trained_models/      # Saved trained models
│   └── experiments/         # Experimental model versions
│
├── notebooks/               # Jupyter notebooks
│   ├── data_exploration.ipynb
│   └── model_analysis.ipynb
│
├── configs/                 # Configuration files
│   └── pipeline_config.yaml
│
├── results/                 # Output results
│   ├── figures/             # Generated plots
│   └── reports/             # Analysis reports
│
├── requirements.txt         # Python dependencies
├── README.md               # Project documentation
└── main.py                 # Main entry point
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip or conda

### Installation

1. Clone the repository:
```bash
git clone https://github.com/gopisusen8/exoplanet-habitability-ai.git
cd exoplanet-habitability-ai
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the main pipeline:
```bash
python main.py
```

## 🔬 Features

- **Data Ingestion**: Load exoplanet data from NASA Exoplanet Archive and other sources
- **Preprocessing**: Clean and normalize astronomical data
- **Feature Engineering**: Extract habitability-related features
- **Detection**: AI-powered exoplanet detection and classification
- **Clustering**: Group exoplanets by habitability characteristics
- **Visualization**: Generate insightful plots and reports

## 📊 Data Sources

- NASA Exoplanet Archive
- Kepler Mission Data
- TESS Mission Data

## 🤖 Models

- Random Forest Classifier
- Deep Neural Networks
- Clustering Algorithms (K-Means, DBSCAN)

## 📝 License

This project is licensed under the MIT License.

## 👤 Author

- **gopisusen8** - [GitHub](https://github.com/gopisusen8)
