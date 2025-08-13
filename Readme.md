# 🌱 AgriSense — AI-powered Crop Health & Yield Insight Dashboard

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
[](![Build](https://img.shields.io/badge/Build-Passing-brightgreen))
![Data Science](https://img.shields.io/badge/Data%20Science-AgriTech-orange)

**AgriSense** is an open-source platform that combines **satellite imagery, weather data, and soil data** to provide actionable **crop health insights** and **yield predictions**.  
It helps farmers, researchers, and analysts **detect problems early**, **optimize resources**, and **increase agricultural productivity**.

---

## 📊 Features

- **Satellite Image Processing (NDVI Analysis)** — Detect crop health and problem zones using Sentinel-2 or Landsat imagery.
- **Weather Impact Analysis** — Track how rainfall, temperature, and humidity affect crop growth.
- **Soil Quality Insights** — Integrate open soil datasets or upload custom CSV data.
- **AI-based Yield Prediction** — Forecast crop yields using historical health, weather, and soil data.
- **Interactive Dashboard** — Visualize health maps, time series trends, and predictions with Streamlit/Dash.
- **Automated Alerts** — Get notified about drought risk, disease, or nutrient deficiency.

---

## 🗂 Project Structure

```

AgriSense/
│
├── README.md                 # This file
├── requirements.txt          # Dependencies
├── .gitignore                # Ignore data, venv, cache
├── LICENSE                   # Open-source license
│
├── data/
│   ├── raw/                   # Raw datasets
│   ├── processed/             # Cleaned data
│
├── notebooks/                 # Jupyter notebooks for experiments
│   ├── 01\_eda\_satellite.ipynb
│   ├── 02\_weather\_analysis.ipynb
│   ├── 03\_yield\_prediction.ipynb
│
├── src/                       # Source code
│   ├── data\_loader.py
│   ├── preprocessing.py
│   ├── ndvi\_calculator.py
│   ├── weather\_analysis.py
│   ├── yield\_model.py
│   ├── alert\_system.py
│   ├── dashboard.py
│
├── config/
│   ├── settings.yaml
│
├── tests/
│   ├── test\_ndvi.py
│   ├── test\_weather.py
│   ├── test\_yield\_model.py
│
└── docs/
├── architecture.png
├── dashboard\_demo.gif
├── data\_sources.md

````

---

## 📦 Installation

1️⃣ **Clone the repository**
```bash
git clone https://github.com/segdfbn/AgriSense.git
cd AgriSense
````

2️⃣ **Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate    # On Mac/Linux
venv\Scripts\activate       # On Windows
```

3️⃣ **Install dependencies**

```bash
pip install -r requirements.txt
```

---

## 🔑 Configuration

* Create a file `config/settings.yaml` and add your API keys & location settings:

```yaml
weather_api_key: "YOUR_OPENWEATHERMAP_KEY"
satellite_data_source: "sentinel"
crop_type: "maize"
location: "France"
```

---

## ▶ Usage

### 1. **Run NDVI Analysis**

```bash
python src/ndvi_calculator.py
```

### 2. **Train the Yield Prediction Model**

```bash
python src/yield_model.py
```

### 3. **Launch the Dashboard**

```bash
streamlit run src/dashboard.py
```

Open your browser and go to **[http://localhost:8501](http://localhost:8501)**

---

## 📈 Example Results

### 🌍 NDVI Map

![NDVI Map](docs/ndvi_example.png)

### 📊 Yield Prediction Chart

![Yield Chart](docs/yield_prediction.png)

### 🖥 Dashboard Demo

![Dashboard Demo](docs/dashboard_demo.gif)

---

## 📚 Data Sources

* **Satellite** — [Sentinel Hub](https://www.sentinel-hub.com/), [USGS Earth Explorer](https://earthexplorer.usgs.gov/)
* **Weather** — [OpenWeatherMap API](https://openweathermap.org/api)
* **Soil Data** — [FAO Soil Data](https://data.apps.fao.org/), [SoilGrids](https://soilgrids.org/)

---

## 🚀 Future Improvements

* Integrate drone imagery.
* Add pest/disease detection with CNN models.
* Enable offline mode for remote farm locations.
* Add crop rotation planning.

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 💬 Contributing

Contributions are welcome!
Please fork the repository, create a feature branch, and submit a pull request.

---

**Author:** [Seghira MAICHE](https://github.com/segdfbn)
🌱 *Empowering Agriculture with AI and Data Science*

```
