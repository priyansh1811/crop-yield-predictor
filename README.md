# 🌾 Crop Yield Prediction using Random Forest

A comprehensive machine learning project that predicts crop yield in India using the Random Forest algorithm. This project analyzes historical agricultural data to forecast crop production based on various factors including location, season, crop type, and area.

## 📊 Project Overview

This project implements a robust Random Forest model to predict crop yield, helping with:
- **Agricultural planning** and resource allocation
- **Price control** and market planning
- **Food security** assessment
- **Decision-making** for farmers and policymakers

## 🗂️ Dataset

- **Size**: 246,091 records of agricultural data
- **Time Period**: 1997-2015 (19 years)
- **Coverage**: 33 Indian states, 646 districts
- **Crops**: 124 different crop types
- **Seasons**: 6 seasons (Kharif, Rabi, Whole Year, Summer, Winter, Autumn)

### Top Crops Analyzed:
- Rice (15,104 records)
- Maize (13,947 records)
- Moong/Green Gram (10,318 records)
- Wheat, Sugarcane, Groundnut, and many more

## 🚀 Features

### Model Performance:
- **R² Score**: > 94% accuracy
- **Robust evaluation** with cross-validation
- **Feature importance** analysis
- **Comprehensive metrics** (MAE, RMSE, R²)

### Key Components:
- **Data preprocessing** and feature engineering
- **Hyperparameter tuning** with GridSearchCV
- **Feature importance** ranking and visualization
- **Production-ready** prediction function
- **Comprehensive model evaluation**

## 📁 Project Structure

```
crop-yield-predictor/
├── Crop prediction model .ipynb    # Main Jupyter notebook
├── crop_production.csv             # Dataset
├── README.md                       # Project documentation
└── .gitignore                     # Git ignore file
```

## 🛠️ Installation & Setup

### Prerequisites:
- Python 3.7+
- Jupyter Notebook
- Required Python packages (see below)

### Installation:
1. Clone the repository:
```bash
git clone https://github.com/yourusername/crop-yield-predictor.git
cd crop-yield-predictor
```

2. Install required packages:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `Crop prediction model .ipynb` and run all cells

## 📖 Usage

### Running the Model:
1. **Load the notebook** in Jupyter
2. **Run all cells** sequentially
3. **View results** including model performance and visualizations
4. **Use the prediction function** for new data

### Making Predictions:
```python
# Example prediction
production, yield_val = predict_crop_yield(
    state_name="Andhra Pradesh",
    district_name="CHITTOOR", 
    crop_year=2020,
    season="Kharif",
    crop="Rice",
    area=1000.0
)

print(f"Predicted Production: {production:.2f} tonnes")
print(f"Predicted Yield: {yield_val:.2f} tonnes/hectare")
```

## 📈 Model Results

### Performance Metrics:
- **R² Score**: 94%+ accuracy
- **Cross-Validation**: Stable performance across folds
- **Feature Importance**: Area, Crop type, Location are key factors

### Key Insights:
1. **Area under cultivation** is the most important factor
2. **Crop type** significantly affects yield patterns
3. **Geographic location** (district/state) matters
4. **Season** influences growing conditions
5. **Temporal trends** show long-term patterns

## 🎯 Applications

### For Farmers:
- Crop selection and planning
- Yield estimation
- Resource allocation decisions

### For Government:
- Food security assessment
- Price control mechanisms
- Agricultural policy development

### For Businesses:
- Supply chain planning
- Market analysis and forecasting
- Investment decisions

## 🔬 Technical Details

### Algorithm:
- **Random Forest Regressor** with optimized hyperparameters
- **GridSearchCV** for hyperparameter tuning
- **5-fold cross-validation** for robust evaluation

### Data Processing:
- **Categorical encoding** with dummy variables
- **Missing value** handling
- **Feature scaling** and normalization
- **Train-test split** (75%-25%)

### Evaluation Metrics:
- **R² Score**: Coefficient of determination
- **Mean Absolute Error (MAE)**: Average prediction error
- **Root Mean Squared Error (RMSE)**: Standard deviation of residuals
- **Cross-validation scores**: Model stability assessment

## 📊 Visualizations

The project includes comprehensive visualizations:
- **Actual vs Predicted** scatter plots
- **Residual analysis** plots
- **Feature importance** rankings
- **Distribution comparisons**
- **Cross-validation** score visualizations

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Areas for Contribution:
- Additional feature engineering
- Model improvements
- Documentation enhancements
- Visualization improvements
- Performance optimizations

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- Dataset: Indian agricultural production data
- Libraries: scikit-learn, pandas, numpy, matplotlib, seaborn
- Community: Open source machine learning community

## 📞 Contact

If you have any questions or suggestions, please feel free to reach out:
- Email: your.email@example.com
- GitHub Issues: [Create an issue](https://github.com/yourusername/crop-yield-predictor/issues)

---

⭐ **Star this repository** if you found it helpful!

## 🔗 Related Projects

- [Agricultural Data Analysis](link-to-related-project)
- [Machine Learning in Agriculture](link-to-related-project)
- [Time Series Forecasting](link-to-related-project)

---

*Built with ❤️ for the agricultural community*
