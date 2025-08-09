# Landslide Susceptibility and Prediction

## Introduction
Landslides, intensified by climate change and rapid urbanization, pose significant threats to communities, especially in mountainous regions. Early detection and accurate susceptibility modeling are crucial for effective risk assessment and mitigation. This project leverages deep learning and multi-sensor satellite data to predict landslide-prone areas, providing a robust tool for proactive disaster management.

## Methodology

### Data Gathering
- **Dataset:** 3,799 image patches (128x128 pixels each), split 80:20 for training and testing.
- **Bands Used:**
  - Sentinel-2 multispectral bands (B1–B12)
  - Slope and Digital Elevation Model (DEM) from ALOS PALSAR (B13, B14)
- **Resolution:** All bands standardized to ~10 meters per pixel.
- **Labeling:** Pixel-wise labels for landslide presence.

### Data Preprocessing
- **Format:** Images stored in HDF format.
- **Missing Values:** Replaced NaNs with a small constant.
- **Normalization:** Both z-score and min-max normalization tested; min-max performed better.
- **Feature Selection:**
  - RGB values (surface characteristics)
  - NDVI (vegetation health)
  - Elevation
  - DEM (terrain/topography)
- **Input Shape:** Final input shape per instance: (128, 128, 6)
- **NDVI Calculation:**
  - \( \text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}} \)

### Model Selection
- **Architecture:** U-Net, ideal for semantic segmentation of satellite imagery.
- **Key Features:**
  - Contracting path (encoder) for hierarchical feature extraction
  - Expansive path (decoder) for spatial detail recovery
  - Skip connections for precise localization

### Model Training
- **Framework:** TensorFlow & Keras
- **Loss Function:** Binary cross-entropy
- **Optimizer:** Adam
- **Metrics:** Accuracy, F1 score, Precision, Recall
- **Hyperparameters:**
  - Epochs: 100
  - Batch size: 16
  - Input channels: 6
  - Normalization: Min-max

### Evaluation
- **Metrics:**
  - Accuracy
  - F1 Score (primary metric due to class imbalance)
  - Precision
  - Recall
- **Validation:** Visual and quantitative analysis on test set

## Results

### Feature Selection
- Initial model (RGB + NDVI):
  - Loss: 0.034
  - Accuracy: 0.9866
  - F1 Score: 0.608
  - Precision: 0.7540
  - Recall: 0.518
- Enhanced model (RGB, NDVI, Slope, Elevation):
  - Loss: 0.032
  - Accuracy: 0.987
  - F1 Score: 0.673
  - Precision: 0.804
  - Recall: 0.583

### Normalization
- Min-max normalization outperformed z-score, likely due to better compatibility with sigmoid activation and outlier handling.

### Batch Processing
- Batch size 16 yielded optimal results (F1 score: 0.60 at 10 epochs).
- Stochastic (batch size 1) led to lower F1 scores.

### Model Architecture
- Initial: 3 encoder + 2 decoder blocks
- Final: 5 encoder + 4 decoder blocks (improved performance, avoided overfitting)
- Final metrics (20 epochs, batch size 16):
  - Loss: 0.0311
  - Accuracy: 0.9877
  - Precision: 0.8546
  - Recall: 0.5489
  - F1 Score: 0.6630

### Final Model
- Trained for 100 epochs, batch size 16, min-max normalization, 6 input channels.
- Model weights saved for future predictions.

## Limitations and Challenges
- **Data Limitations:** Lack of non-landslide examples and limited slope/elevation data.
- **Feature Constraints:** Reliance on available GIS data and software (e.g., ArcGIS).
- **Metric Suitability:** F1 score was most informative due to class imbalance; traditional metrics less effective.

## Conclusion
This project demonstrates the effectiveness of U-Net for landslide susceptibility prediction using multi-sensor satellite data. By integrating RGB, NDVI, slope, and elevation features, and optimizing preprocessing and model architecture, the final model achieves robust performance for early landslide detection. The approach supports improved risk assessment and proactive mitigation in vulnerable regions.

## References
- Landslide 4Sense: Reference Benchmark Data and Deep Learning Models for Landslide Detection
- [IEEE Paper: Landslide4Sense Dataset 2022](https://ieeexplore.ieee.org/document/9921261)
- [The Landslide4Sense Dataset 2022](https://www.iarai.ac.at/publication/the-landslide4sense-competition-2022/)
- [Sentinel 2 Bands and Combinations](https://gisgeography.com/sentinel-2-bands-combinations/)
- [Understanding Semantic Segmentation with UNET](https://towardsdatascience.com/understanding-semantic-segmentation-with-unet-6be4f42d4b47)

---

**Author:** Waleed Ahmed (372675)
CS-471 | Machine Learning Final Project