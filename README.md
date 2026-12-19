# 🌱 AgriBot – AI Farmer Assistant

### AI-Powered Smart Agriculture Support System

AgriBot is an AI-powered agriculture assistant designed to help farmers with crop recommendations, plant disease detection, fertilizer information, weather assistance, and government agriculture schemes.

It combines Machine Learning, Deep Learning, Gemini API, and Retrieval-Augmented Generation (RAG) to provide useful agricultural information in **Tamil and English**.

---

## 🎯 Project Objective

The main objective of AgriBot is to support farmers by providing accessible agricultural information and AI-based assistance.

It aims to make farming decisions easier through intelligent recommendations and a simple interactive chatbot.

---

## 🚀 Features

### 1. 🌾 Crop Recommendation
- Recommends suitable crops based on soil and environmental conditions.
- Uses Nitrogen (N), Phosphorus (P), Potassium (K), temperature, humidity, pH, and rainfall.
- Uses Random Forest Classification.

### 2. 🍃 Plant Disease Detection
- Detects possible tomato leaf diseases from uploaded images.
- Identifies three classes:
  - Healthy
  - Early Blight
  - Late Blight
- Uses TensorFlow and MobileNetV2.
- Displays prediction confidence.

### 3. 🧪 Fertilizer Information
- Provides information about organic fertilizers.
- Explains chemical fertilizers.
- Describes NPK nutrients and their importance.

### 4. 🌦️ Weather Assistance
- Provides current weather information based on location.
- Displays temperature, humidity, rainfall, wind speed, and weather conditions.
- Uses Open-Meteo API.

### 5. 🏛️ Government Agriculture Schemes
Provides information about:
- PM-KISAN Samman Nidhi
- Pradhan Mantri Fasal Bima Yojana (PMFBY)
- Kisan Credit Card (KCC)
- Pradhan Mantri Krishi Sinchayee Yojana (PMKSY)

### 6. 🤖 AI Chatbot
- Supports Tamil and English conversations.
- Answers agriculture-related questions.
- Uses Gemini API and Retrieval-Augmented Generation (RAG).
- Retrieves relevant information from an agricultural knowledge base.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Machine Learning | Crop Recommendation |
| Random Forest | Crop Prediction Model |
| TensorFlow | Deep Learning |
| MobileNetV2 | Plant Disease Detection |
| Gemini API | AI Chatbot |
| RAG | Agriculture Knowledge Retrieval |
| Sentence Transformers | Text Embeddings |
| Gradio | User Interface |
| Open-Meteo API | Weather Assistance |
| Google Colab | Development Environment |

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/AgriBot-AI-Farmer-Assistant.git
```

### Step 2: Open the Project Folder

```bash
cd AgriBot-AI-Farmer-Assistant
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn tensorflow gradio requests sentence-transformers
```

### Step 4: Configure Gemini API

Create a Gemini API key and configure it securely using an environment variable or Google Colab Secrets.

Never upload your API key to GitHub.

### Step 5: Run the Project

Open the AgriBot notebook in Google Colab and execute the cells in order.

---

## 📂 Project Structure

```text
AgriBot-AI-Farmer-Assistant/
│
├── AgriBot_Assistant.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── assets/
    └── project_screenshot.png
```

---

## 🌟 Expected Impact

- Helps farmers access agricultural information easily.
- Supports informed crop selection.
- Provides preliminary tomato leaf disease identification.
- Improves awareness of fertilizers and irrigation.
- Makes government scheme information more accessible.
- Provides multilingual AI-based agricultural assistance.

---

## ⚠️ Limitations

- Disease detection currently supports only tomato leaves and three classes.
- Model predictions are experimental and should be verified by agricultural experts.
- Weather information depends on API availability.
- Government scheme eligibility and application rules may change. Refer to official government portals for updated information.
- Crop recommendations depend on the training dataset and are not a substitute for professional agricultural advice.

---

## 🔮 Future Enhancements

- Support disease detection for multiple crops.
- Improve prediction accuracy using larger datasets.
- Add voice-based Tamil chatbot support.
- Integrate live agricultural market prices.
- Expand government scheme information.
- Develop a mobile-friendly application.

---

## 👩‍💻 Developed By

**Bairavi D.**

AI & Data Science Student

GitHub: [bairavidevendhiran-sys](https://github.com/bairavidevendhiran-sys)

---

### 🌱 AgriBot – Empowering Farmers Through Artificial Intelligence
