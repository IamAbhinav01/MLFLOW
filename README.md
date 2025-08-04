# 🚀 MLFLOW Project

A comprehensive machine learning project showcasing MLflow integration for experiment tracking, model versioning, and deployment. This project demonstrates best practices for ML experiment management using MLflow with various machine learning algorithms.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Projects](#projects)
- [MLflow Tracking](#mlflow-tracking)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project serves as a learning platform for MLflow integration in machine learning workflows. It includes multiple ML projects with experiment tracking, hyperparameter tuning, and model versioning capabilities.

## ✨ Features

- **Experiment Tracking**: Comprehensive MLflow integration for tracking experiments
- **Hyperparameter Tuning**: Grid search optimization for model parameters
- **Model Versioning**: Automatic model registration and versioning
- **Multiple ML Algorithms**: Random Forest, Logistic Regression, and more
- **Jupyter Notebooks**: Interactive development and experimentation
- **Reproducible Results**: Consistent environment with dependency management

## 📁 Project Structure

```
MLFLOW/
├── house_Price_Predicition/     # House price prediction project
│   ├── 1.ipynb                  # California housing dataset analysis
│   └── mlruns/                  # MLflow tracking data
├── project-1/                   # Iris classification project
│   ├── 1.ipynb                  # Iris dataset classification
│   ├── practise.ipynb           # Practice notebook
│   ├── mlartifacts/             # Model artifacts
│   └── mlruns/                  # MLflow tracking data
├── main.py                      # Main application entry point
├── pyproject.toml              # Project configuration
├── requirements.txt            # Python dependencies
├── .python-version             # Python version specification
└── README.md                   # This file
```

## 🔧 Prerequisites

- Python 3.9 or higher
- pip or uv package manager
- Git

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/IamAbhinav01/MLFLOW.git
   cd MLFLOW
   ```

2. **Set up virtual environment**
   ```bash
   # Using uv (recommended)
   uv sync
   
   # Or using pip
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Start MLflow tracking server**
   ```bash
   mlflow ui --host 0.0.0.0 --port 5000
   ```

## 🚀 Usage

### Running the Main Application

```bash
python main.py
```

### Working with Jupyter Notebooks

1. **House Price Prediction**
   ```bash
   cd house_Price_Predicition
   jupyter notebook 1.ipynb
   ```

2. **Iris Classification**
   ```bash
   cd project-1
   jupyter notebook 1.ipynb
   ```

## 📊 Projects

### 1. House Price Prediction (`house_Price_Predicition/`)

**Dataset**: California Housing Dataset  
**Algorithm**: Random Forest Regressor  
**Features**:
- Hyperparameter tuning with GridSearchCV
- MLflow experiment tracking
- Model performance metrics (MSE)
- Automatic model registration

**Key Features**:
- Median income, house age, rooms, bedrooms
- Population, occupancy, latitude, longitude
- Target: Median house value (in $100,000)

### 2. Iris Classification (`project-1/`)

**Dataset**: Iris Dataset  
**Algorithm**: Logistic Regression  
**Features**:
- Multi-class classification
- Accuracy metrics
- MLflow experiment tracking
- Model signature inference

**Classes**: Setosa, Versicolor, Virginica

## 🔍 MLflow Tracking

### Accessing the MLflow UI

1. Start the tracking server:
   ```bash
   mlflow ui --host 0.0.0.0 --port 5000
   ```

2. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

### Tracking Features

- **Experiment Management**: Organize runs by experiments
- **Parameter Logging**: Track hyperparameters and configurations
- **Metric Tracking**: Monitor model performance over time
- **Artifact Storage**: Store models, plots, and other artifacts
- **Model Registry**: Version and manage deployed models

### Example Tracking Code

```python
import mlflow
import mlflow.sklearn

# Start a new run
with mlflow.start_run(run_name="My Experiment"):
    # Log parameters
    mlflow.log_param("param1", value1)
    
    # Train model
    model = train_model()
    
    # Log metrics
    mlflow.log_metric("accuracy", accuracy_score)
    
    # Log model
    mlflow.sklearn.log_model(model, "model")
```

## 🛠️ Development

### Adding New Projects

1. Create a new directory for your project
2. Add Jupyter notebooks with MLflow integration
3. Update this README with project details
4. Ensure proper experiment tracking

### Best Practices

- Always use MLflow for experiment tracking
- Log parameters, metrics, and artifacts
- Use descriptive run names and tags
- Version your models appropriately
- Document your experiments

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Project Repository](https://github.com/IamAbhinav01/MLFLOW.git)

---

**Note**: This project is actively maintained and will be continuously updated with new features and improvements. Stay tuned for more ML projects and enhancements!
