# Health Insurance Cost Predictor

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.22.0-red.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)
[![ML](https://img.shields.io/badge/ML-Scikit--learn%20%7C%20XGBoost-orange.svg)](https://scikit-learn.org/)

A machine learning-powered web application that predicts health insurance costs using age-segmented regression models. Built with Streamlit for an intuitive user interface and scikit-learn for robust ML predictions.

## 🎯 Overview

This application predicts an individual's health insurance cost using two pre-trained regression models and matching scalers. The project intelligently segments users by age and loads the appropriate model and scaler at runtime to provide accurate predictions.

### Key Features
- **Age-based Model Selection**: Young segment (≤25) vs Rest segment (>25)
- **Comprehensive Input Collection**: 12 key factors affecting insurance pricing
- **Real-time Predictions**: Instant cost estimates with proper preprocessing
- **User-friendly Interface**: Clean, responsive Streamlit web application
- **Production Ready**: Robust error handling and validation

## 🏗️ Architecture

### Model Segmentation Strategy
- **Young Segment** (Age ≤ 25): Uses `model_young.joblib` and `scaler_young.joblib`
- **Rest Segment** (Age > 25): Uses `model_rest.joblib` and `scaler_rest.joblib`

### Feature Engineering Pipeline
1. **Input Validation**: Type coercion and range checking
2. **Categorical Encoding**: One-hot encoding for categorical variables
3. **Risk Scoring**: Medical history risk calculation and normalization
4. **Feature Scaling**: Age-appropriate feature scaling
5. **Prediction**: Model selection and inference

## 📊 Input Features

| Category | Features | Description |
|----------|----------|-------------|
| **Demographics** | Age, Gender, Marital Status, Region | Basic personal information |
| **Financial** | Annual Income (Lakhs), Insurance Plan | Financial capacity and plan preference |
| **Health** | BMI Category, Smoking Status, Medical History, Genetic Risk | Health indicators and risk factors |
| **Lifestyle** | Employment Status, Number of Dependants | Work and family situation |

### Detailed Input Specifications

#### Categorical Options
- **Gender**: Male, Female
- **Marital Status**: Unmarried, Married
- **BMI Category**: Normal, Obesity, Overweight, Underweight
- **Smoking Status**: No Smoking, Occasional, Regular
- **Employment Status**: Salaried, Self-Employed, Freelancer
- **Region**: Northwest, Southeast, Northeast, Southwest
- **Insurance Plan**: Bronze, Silver, Gold
- **Medical History**: No Disease, Diabetes, High Blood Pressure, Thyroid, Heart Disease, and combinations

#### Numeric Ranges
- **Age**: 18-100 years
- **Dependants**: 0-20
- **Income**: 0-200 Lakhs
- **Genetic Risk**: 0-5

## 🚀 Quick Start

### Prerequisites
- Python 3.11 (required for model compatibility)
- pip package manager

### Local Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd Ml-Project-Premium-Prediction-main
   ```

2. **Create virtual environment**
   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   python -m pip install --upgrade pip setuptools wheel
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   streamlit run main.py
   ```

5. **Open your browser**
   Navigate to `http://localhost:8501`

### Streamlit Community Cloud Deployment

1. **Ensure runtime.txt exists** with content:
   ```
   3.11
   ```

2. **Push to GitHub** repository

3. **Deploy on Streamlit Cloud**:
   - Choose "New app"
   - Select your repository
   - Set main file path to `main.py`
   - Choose Python 3.11 in Advanced settings
   - Deploy

## 📁 Project Structure

```
Ml-Project-Premium-Prediction-main/
├── main.py                 # Streamlit web interface
├── prediction_helper.py    # ML pipeline and preprocessing
├── requirements.txt        # Python dependencies
├── runtime.txt            # Python version specification
├── LICENSE               # Apache 2.0 license
├── README.md             # This file
└── artifacts/            # Pre-trained models and scalers
    ├── model_young.joblib
    ├── model_rest.joblib
    ├── scaler_young.joblib
    └── scaler_rest.joblib
```

## 🔧 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `streamlit` | 1.22.0 | Web interface framework |
| `scikit-learn` | 1.3.0 | Machine learning algorithms |
| `xgboost` | 2.0.3 | Gradient boosting models |
| `pandas` | 2.0.2 | Data manipulation |
| `numpy` | 1.25.0 | Numerical computing |
| `joblib` | 1.3.2 | Model persistence |

## 🧠 Machine Learning Details

### Model Architecture
- **Algorithm**: XGBoost Regression
- **Training**: Pre-trained on health insurance datasets
- **Segmentation**: Age-based model selection for optimal performance

### Feature Preprocessing
- **Categorical Encoding**: One-hot encoding for categorical variables
- **Risk Normalization**: Medical history risk scoring (0-1 scale)
- **Feature Scaling**: StandardScaler for numeric features
- **Input Validation**: Type checking and range validation

### Prediction Pipeline
1. **Input Collection** → User provides 12 features
2. **Preprocessing** → Feature engineering and encoding
3. **Model Selection** → Age-based routing to appropriate model
4. **Scaling** → Apply age-appropriate scaler
5. **Prediction** → Generate cost estimate
6. **Output** → Display result in user interface

## 🐛 Troubleshooting

### Common Issues

#### Python Version Mismatch
**Problem**: `InconsistentVersionWarning` or unpickle errors
**Solution**: Ensure Python 3.11 is used and install exact versions from requirements.txt

#### Model Loading Errors
**Problem**: "Model not found" errors
**Solution**: Verify all four .joblib files are in the artifacts/ directory

#### Port Conflicts
**Problem**: "Port already in use" locally
**Solution**: Use `streamlit run main.py --server.port 8502` or close other instances

#### Streamlit Cloud Build Issues
**Problem**: Build uses Python 3.13 instead of 3.11
**Solution**: Ensure runtime.txt contains "3.11" and redeploy

### Debug Mode
Run with verbose logging:
```bash
streamlit run main.py --logger.level debug
```

## 🔮 Extending the Project

### Adding New Features
1. **Update Input Interface**: Modify `main.py` to collect new features
2. **Extend Preprocessing**: Update `prediction_helper.py` preprocessing logic
3. **Retrain Models**: Train new models with updated feature set
4. **Update Artifacts**: Replace .joblib files with new models

### Model Improvements
- **Hyperparameter Tuning**: Optimize XGBoost parameters
- **Feature Selection**: Identify most important features
- **Cross-validation**: Implement k-fold validation
- **Ensemble Methods**: Combine multiple model predictions

### Testing
```python
# Basic model loading test
import joblib
model = joblib.load("artifacts/model_young.joblib")
scaler = joblib.load("artifacts/scaler_young.joblib")
print("Models loaded successfully!")
```

## 📈 Performance Considerations

### Model Size
- **Young Model**: ~1.6KB (optimized for smaller datasets)
- **Rest Model**: ~140KB (comprehensive model for larger demographic)

### Prediction Speed
- **Preprocessing**: <100ms
- **Model Inference**: <50ms
- **Total Response Time**: <200ms

### Scalability
- **Concurrent Users**: Supports multiple simultaneous predictions
- **Memory Usage**: Efficient model loading and caching
- **CPU Usage**: Minimal computational overhead

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request


## 🙏 Acknowledgments

- **Codebasics**: Original machine learning course inspiration
- **Streamlit**: Web application framework
- **Scikit-learn**: Machine learning library
- **XGBoost**: Gradient boosting implementation

---

**Note**: This application is for educational and demonstration purposes. Insurance predictions should not be used as the sole basis for financial decisions.

