# Electoral Violence Prediction

<a name="readme-top"></a>

## 📘 About

This repository contains a demonstration of predicting electoral violence using integrated conflict data. The project includes data ingestion, cleaning, spatiotemporal feature construction, and modeling techniques for electoral violence prediction.

**Authors:** Delphine Nyaboke, Marlyn Mayienga  
**Status:** Manuscript in progress (Feb 2025)  
**Repository Type:** Single-notebook demo (no raw data included)

## 📗 Table of Contents

- [About](#about)
- [Built With](#built-with)
- [Repository Contents](#repository-contents)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Setup & Installation](#setup--installation)
  - [Running the Notebook](#running-the-notebook)
- [Data Requirements](#data-requirements)
- [Usage](#usage)
- [Contributing](#contributing)
- [Authors & Contact](#authors--contact)
- [Citation](#citation)
- [License](#license)

## 🛠️ Built With

- **Python 3.8+**
- **Jupyter Notebook / JupyterLab**
- **Core Libraries:**
  - pandas
  - geopandas
  - numpy
- **Machine Learning:**
  - scikit-learn
  - xgboost (optional)
  - tensorflow/keras (optional)
- **Visualization:**
  - matplotlib
  - seaborn

## 📂 Repository Contents

- `final_project.ipynb` - Main notebook containing:
  - Data ingestion and minimal cleaning
  - Spatiotemporal feature engineering
  - Illustrative modeling and evaluation

## 🚀 Getting Started

### Prerequisites

- Python 3.8+ (Python 3.9 recommended)
- JupyterLab or Jupyter Notebook
- Git (for cloning the repository)

### Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Marlyn-Mayienga/Electoral-Violence-Prediction.git
   cd Electoral-Violence-Prediction
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install jupyter pandas geopandas numpy scikit-learn matplotlib seaborn
   
   # Optional packages
   pip install xgboost tensorflow
   ```

### Running the Notebook

1. **Start Jupyter**
   ```bash
   jupyter notebook
   # or
   jupyter lab
   ```

2. **Open the notebook**
   - Navigate to `final_project.ipynb`
   - Run cells sequentially

## 📊 Data Requirements

This notebook is designed for demonstration purposes and does not include the manuscript's full datasets. The notebook expects:

- Conflict event data with temporal and spatial components
- Electoral calendar data
- Relevant socioeconomic indicators

**Note:** Placeholder data can be used for testing the pipeline functionality.

## 💡 Usage

This repository is intended for:
- **Demonstration** of electoral violence prediction techniques
- **Teaching** spatiotemporal modeling approaches
- **Pipeline prototyping** for similar research projects

The notebook provides a complete workflow from data ingestion to model evaluation, serving as a foundation for electoral violence prediction research.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 👥 Authors & Contact

- **Delphine Nyaboke** - [GitHub Profile](https://github.com/delphine-nyaboke)
- **Marlyn Mayienga** - [GitHub Profile](https://github.com/Marlyn-Mayienga)

For questions or collaboration inquiries, please open an issue in this repository.

## 📝 Citation

If you use this code or find it helpful for your research, please cite:

```bibtex
@misc{nyaboke2025electoral,
  title={Predicting Electoral Violence Using Integrated Conflict Data},
  author={Nyaboke, Delphine and Mayienga, Marlyn},
  year={2025},
  howpublished={GitHub repository},
  url={https://github.com/Marlyn-Mayienga/Electoral-Violence-Prediction}
}
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="right">(<a href="#readme-top">back to top</a>)</p>
