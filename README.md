# ✈️ Flight Price Predictor

🚀 A Machine Learning based web app that predicts flight ticket prices using user inputs like airline, route, stops, and journey date.

🌐 **Live App:** https://flight-price-prediction-awe6.onrender.com

[🚀 Try Live Demo](https://flight-price-prediction-awe6.onrender.com)

---

## 🌟 Features

* 🎯 Accurate flight price prediction using ML models
* ⚡ Fast and interactive UI built with Streamlit
* 🧠 Uses advanced models (Random Forest, XGBoost, etc.)
* 📊 Smart feature engineering (date, time, route patterns)
* 🌐 Fully deployed web app (Render)

---



## 📸 Preview

![App Screenshot](screenshot.png)

---

## 📂 Project Structure

```
flight-price-predictor/
│
├── app.py             # Streamlit UI
├── pipe.pkl           # Trained ML pipeline
├── Data_Train.xlsx    # Dataset
├── README.md          # Documentation
├── requirements.txt   # Dependencies
```

---

## ⚙️ Tech Stack

* Python 🐍
* Pandas & NumPy
* Scikit-learn
* XGBoost / LightGBM
* Streamlit

---

## 🧠 How It Works

1. User inputs:

   * Airline
   * Source & Destination
   * Stops
   * Journey Date

2. Feature Engineering:

   * Extracts day, month, weekday
   * Identifies weekends
   * Adds time-based features

3. Prediction:

   * Data passed to trained pipeline (`pipe.pkl`)
   * Model predicts log(price)
   * Converted back using exponential

---

## 🚀 Run Locally

```bash
git clone https://github.com/Sukhmanpreetkaur18/flight-price-predictor.git
cd flight-price-predictor
pip install -r requirements.txt
streamlit run app.py
```

---

## ⚠️ Limitations

* Limited cities based on training dataset
* Accuracy may drop for unseen routes

---

## 💡 Future Improvements

* 🌍 Real-time flight data integration
* 📈 Price trend visualization
* 🤖 API integration (live flight data)
* 🎨 Enhanced UI/UX

---

## 👩‍💻 Author

**Sukhmanpreet Kaur**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
