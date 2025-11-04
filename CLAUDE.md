# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains a comprehensive soil property prediction system using hyperspectral data analysis. The project focuses on predicting key soil chemistry parameters from visible-near-infrared (VNIR) spectral data using machine learning models.

## Core Architecture

### Data Processing Pipeline
1. **Data Loading**: CSV-based loading from ICRAF-ISRIC Soil VNIR Spectral Library
2. **Preprocessing**: Standard scaling, PCA dimensionality reduction, spectral derivatives
3. **Model Training**: Multiple regression algorithms (PLS, Random Forest, Neural Networks)
4. **Prediction**: Automated soil property prediction with crop suitability analysis
5. **Model Persistence**: Automatic saving/loading of trained models

### Key Components
- **SoilPropertyPredictor**: Main class handling data preprocessing and model training
- **Crop Suitability Analysis**: Functions for agricultural optimization based on predicted properties
- **Enhanced Early Stopping**: Overfitting prevention for neural networks and PLS
- **Model Comparison Framework**: LazyRegressor integration for automated model benchmarking

## Common Development Commands

### Environment Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Key libraries: numpy, pandas, scikit-learn, tensorflow, lazypredict, matplotlib, seaborn
```

### Data Loading and Exploration
```python
# Load ICRAF dataset from CSV files
spectra, properties, wavelengths = load_icraf_data_from_csv('csv_files')

# Create predictor instance
predictor = SoilPropertyPredictor(spectra, properties, wavelengths, use_PCA=True, nPCs=30)
```

### Model Training Workflow
```python
# Target properties to predict
target_properties = ['Clay_Content', 'Organic_Carbon', 'pH', 'Organic_Nitrogen']

# Train models with enhanced early stopping
apply_enhanced_early_stopping(predictor)
pls_model, test_r2, y_test, y_pred = predictor.enhanced_pls_regression('pH')
rf_model, test_r2, y_test, y_pred = predictor.random_forest_regression('Clay_Content')
nn_model, test_r2, y_test, y_pred = predictor.enhanced_neural_network_regression('Organic_Carbon')
```

### Model Evaluation and Comparison
```python
# Bulk model testing with LazyRegressor
apply_lazyregressor(predictor)
models, predictions = predictor.lazyregressor_regression('pH')

# Results analysis
results_df = pd.DataFrame(results).T
print(results_df.round(3))
```

## Data Structure

### CSV Files Location: `csv_files/`
- `ASD Spectra.csv`: Hyperspectral reflectance data (4438 samples × 216 bands, 350-2500nm)
- `Chemical_properties.csv`: Soil chemical properties (pH, organic carbon, nutrients)
- `Physical_properties.csv`: Soil physical properties (clay, sand, silt content)
- `ICRAF sample codes.csv`: Linking table between spectral and property data

### Model Storage: `saved_models/`
- Trained models automatically saved as `.pkl` (sklearn) or `.keras` (TensorFlow) files
- Model naming convention: `{Property}_{ModelType}_model.{ext}`
- Results stored in JSON format for analysis

## Key Model Performance Expectations

### High-Performance Properties (R² > 0.7)
- **Clay_Content**: Best models achieve R² ~0.84 (Enhanced Neural Network with PCA)
- **pH**: Best models achieve R² ~0.72 (ExtraTreesRegressor, Enhanced Neural Network)

### Moderate-Performance Properties (R² 0.5-0.7)
- **Organic_Carbon**: Best models achieve R² ~0.67 (XGBRegressor with PCA)
- **Magnesium**: Best models achieve R² ~0.66 (Enhanced Neural Network)
- **Sodium**: Best models achieve R² ~0.65 (Enhanced Neural Network)
- **Calcium**: Best models achieve R² ~0.60 (Enhanced Neural Network)

### Challenging Properties (R² < 0.5)
- **Organic_Nitrogen**: Best models achieve R² ~0.44 (NuSVR with PCA)
- **Potassium**: Best models achieve R² ~0.29 (ExtraTreesRegressor)

## Preprocessing Strategy

### Optimal Configurations by Property
- **Clay_Content**: PCA with 30-40 components + Enhanced Neural Network
- **pH**: PCA with 15-30 components + ExtraTreesRegressor or Enhanced Neural Network
- **Organic_Carbon**: PCA with 50-70 components + XGBRegressor or MLPRegressor

### Feature Selection Approach
- PCA preprocessing consistently outperforms raw spectral data
- Optimal component counts typically 15-70 depending on target property
- Enhanced Neural Networks show strong performance across properties

## Agricultural Integration

### Crop Suitability Analysis
```python
# Calculate crop suitability score
soil_sample = {'pH': 6.5, 'Organic_Carbon': 2.1, 'Clay_Content': 25}
suitability = calculate_crop_suitability_score(soil_sample)
recommendations = recommend_best_crops(soil_sample, top_n=3)
improvement_plan = create_soil_improvement_plan(soil_sample, target_crop='corn')
```

### Output Applications
- Soil quality classification (Excellent/Good/Fair/Poor)
- Crop-specific suitability scoring
- Agricultural management recommendations
- Soil improvement prioritization

## Model Validation and Testing

### Train-Test Split Protocol
- 80/20 train-test split for unbiased evaluation
- Cross-validation on training set for hyperparameter optimization
- Test set reserved for final performance assessment

### Enhanced Early Stopping Features
- Neural Network: Learning rate reduction, model checkpointing, comprehensive patience
- PLS: Component search optimization with early stopping
- Overfitting prevention through validation monitoring

## File Processing Capabilities

### Hyperspectral Image Processing
```python
# Load ENVI hyperspectral images
image_data, wavelengths, metadata = load_envi_image('image.dat', 'image.hdr')

# Extract spectra and predict soil properties
spectra, pixel_coords = extract_spectra_from_image(image_data, method='random', n_samples=1000)
predictions = predict_soil_properties(spectra, predictor, trained_models)

# Create prediction maps and save as GeoTIFF
prediction_maps = create_prediction_maps(predictions, pixel_coords, image_data.shape)
save_prediction_maps_as_geotiff(prediction_maps, output_dir='prediction_maps')
```

## Performance Optimization

### Memory Management
- Use PCA for dimensionality reduction (216 → 15-100 components)
- Batch processing for large datasets
- Model checkpointing for neural networks

### Training Efficiency
- Enhanced early stopping prevents unnecessary epochs
- Component search optimization for PLS models
- Parallel cross-validation when possible

## Troubleshooting Common Issues

### Data Loading Problems
- Ensure all CSV files are present in `csv_files/` directory
- Check for missing values in target properties (expect 7-32% missing)
- Verify spectral data range (should be 0.0-1.0 reflectance)

### Model Training Issues
- Low R² scores: Try different preprocessing (PCA components, standard scaling)
- Overfitting: Use enhanced early stopping methods
- Memory errors: Reduce PCA components or batch size

### Prediction Workflow
- Load saved models from `saved_models/` directory
- Ensure new spectral data matches training wavelengths (350-2500nm)
- Apply same preprocessing as training (scaler, PCA transformation)

## Integration Points

### External Tools
- **ENVI**: Compatible with ENVI hyperspectral image format
- **GIS Software**: GeoTIFF export for QGIS/ArcGIS integration
- **Agricultural Systems**: CSV export for farm management software

### API Endpoints
- Soil property prediction service ready for deployment
- Batch processing capabilities for large-scale analysis
- Real-time prediction for field applications