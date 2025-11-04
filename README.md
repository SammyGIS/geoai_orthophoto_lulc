# GeoAI Orthophoto LULC Classification

## Overview
This repository contains a collection of Jupyter notebooks for performing Land Use/Land Cover (LULC) classification using orthophoto imagery and digital elevation models (DSM/DTM). The project implements machine learning techniques to classify aerial imagery into different land use categories.

## Project Structure
- `data_resampling_mosaicking.ipynb`: Notebook for preprocessing orthophoto data, including resampling and mosaicking operations
- `lulc_v1.ipynb`: Initial implementation of LULC classification
- `lulc_with_dsm_dtm.ipynb`: Enhanced LULC classification incorporating Digital Surface Model (DSM) and Digital Terrain Model (DTM) data
- `lulc_with_no_dsm.ipynb`: LULC classification implementation without elevation data

## Prerequisites
- Python 3.x
- Jupyter Notebook/Lab
- Required Python libraries:
  - Geospatial libraries (GDAL, Rasterio)
  - Machine Learning libraries (scikit-learn, etc.)
  - Data processing libraries (NumPy, Pandas)
  - Visualization libraries (Matplotlib, Seaborn)

## Workflow

### 1. Data Preprocessing (`data_resampling_mosaicking.ipynb`)
- Data loading and inspection
- Resampling of orthophoto imagery
- Mosaicking multiple tiles
- Quality checks and visualization

### 2. LULC Classification

#### Basic Classification (`lulc_v1.ipynb`)
- Initial implementation
- Feature extraction
- Model training and evaluation
- Classification results

#### Classification with Elevation Data (`lulc_with_dsm_dtm.ipynb`)
- Integration of DSM and DTM
- Enhanced feature engineering
- Model training with elevation features
- Accuracy assessment

#### Classification without DSM (`lulc_with_no_dsm.ipynb`)
- Alternative approach without elevation data
- Feature engineering
- Model implementation
- Results comparison

## Usage
1. Clone the repository
2. Install required dependencies
3. Open the notebooks in Jupyter Lab/Notebook
4. Execute the notebooks in the following order:
   - First: `data_resampling_mosaicking.ipynb`
   - Then: Choose between the LULC classification notebooks based on your data availability

## Results
The project produces LULC classification maps with different approaches:
- Basic classification
- Classification with elevation data
- Classification without DSM

## Contributing
Feel free to fork this repository and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.

## License
[MIT License](LICENSE)

## Author
SammyGIS

## Acknowledgments
- List any references or data sources used
- Mention any collaborators or supporting organizations

## Contact
For questions and feedback, please open an issue in the repository.
