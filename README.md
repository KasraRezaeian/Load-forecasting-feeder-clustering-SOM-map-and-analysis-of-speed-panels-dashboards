# Integrated Electrical Engineering & Machine Learning Project

This project explores the application of machine learning and neural network algorithms to practical problems in Electrical Engineering, pattern recognition, and data analysis.

It consists of four interconnected modules, each addressing a different engineering problem through data preprocessing, model development, visualization, and quantitative evaluation.

### Project Modules

**1. Electrical Load Forecasting — Random Forest**
- Time-series analysis and preprocessing.
- Handling missing values, outliers, duplicate timestamps, and missing time intervals.
- Feature engineering using lag variables and rolling averages.
- Time-aware training and testing to prevent data leakage.
- One-hour-ahead electrical load forecasting.
- Performance evaluation using MAE and RMSE.

**2. Electrical Feeder Clustering — K-Means**
- Analysis and preprocessing of electrical feeder profiles.
- Physical constraint validation and outlier detection.
- Feature standardization.
- Optimal cluster selection using Elbow and Silhouette methods.
- PCA-based visualization and cluster interpretation.
- Post-hoc evaluation using Adjusted Rand Index (ARI).

**3. Topological Mapping — Self-Organizing Maps (SOM)**
- Implementation of a two-dimensional SOM network.
- Best Matching Unit (BMU) identification.
- Visualization using Occupancy Maps and U-Matrix.
- Comparison with K-Means clustering.
- Quantization Error and Topographic Error analysis.
- Hyperparameter sensitivity analysis.

**4. Associative Memory & Anomaly Screening — Hopfield Network**
- Processing 32×32 grayscale traffic sign images.
- Bipolar image encoding (-1, +1).
- Prototype selection using the Medoid method.
- Hebbian learning and asynchronous state updating.
- Energy function analysis and pattern recall.
- Anomaly scoring and threshold calibration using normal training samples.
- Evaluation using Precision, Recall, F1-score, and Specificity.
- Robustness experiments under brightness variations and small geometric shifts.

### Technologies & Libraries

Python, NumPy, Pandas, Matplotlib, Scikit-learn, MiniSom, Pillow.

### Key Concepts

Time-Series Forecasting, Supervised Learning, Unsupervised Learning, Clustering, Dimensionality Reduction, Neural Networks, Associative Memory, Anomaly Detection, Feature Engineering, Model Evaluation, and Robustness Analysis.

### Project Objective

The main objective is to develop a practical understanding of machine learning algorithms through engineering-oriented applications, emphasizing data integrity, reproducibility, mathematical foundations, model evaluation, and critical interpretation of results.

**Note:** The Hopfield Network module investigates anomaly screening on a controlled synthetic traffic sign dataset. Its results should not be interpreted as proof of detecting forged real-world traffic signs.
