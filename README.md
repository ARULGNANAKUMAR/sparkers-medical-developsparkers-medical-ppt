

# 🏥 AI-Assisted Clinical Decision Support System

### ⚡ Team SPARKERS

> **“Smarter Diagnosis. Safer Lives.”**

---

## 📌 Overview

The **AI-Assisted Clinical Decision Support System (CDSS)** is a Python-based healthcare platform designed to assist doctors in diagnosing diseases more accurately and efficiently.

Instead of replacing medical professionals, this system acts as an **intelligent support tool**, analyzing patient data and providing AI-driven insights to reduce manual diagnostic errors.

---

## 🚀 Problem Statement

Manual diagnosis in healthcare is prone to:

* Human error due to fatigue and workload
* Missed patterns in complex medical data
* Delayed or incorrect treatment decisions

This directly impacts **patient safety and outcomes**.

---

## 💡 Solution

We developed a **Doctor + AI collaborative system** where:

* AI analyzes patient data and predicts possible diseases
* Doctors review AI suggestions and make final decisions
* The system continuously learns from doctor feedback

---

## 🧠 Key Features

* 🤖 **AI-based Disease Prediction**
* 📊 **Confidence & Risk Scoring**
* 🔍 **Explainable AI (Feature Importance)**
* 🔁 **Reinforcement Learning Feedback Loop**
* 🧑‍⚕️ **Doctor Decision Support Interface**
* 📁 **Kaggle Dataset Integration**
* 📈 **Prediction History Tracking**

---

## 🏗️ System Architecture

```
Patient Data → AI Model → Prediction + Confidence  
        ↓  
Doctor Decision (Accept / Modify / Reject)  
        ↓  
Feedback Stored → Model Improvement  
```

---

## 🛠️ Tech Stack

* **Language:** Python
* **Frontend:** Streamlit
* **Backend:** FastAPI
* **Database:** SQLite
* **ML Libraries:** scikit-learn, Pandas, NumPy
* **Model Saving:** Joblib
* **Dataset Source:** Kaggle API
* **Tools:** Google Colab, GitHub

---

## 📊 How It Works

1. **Data Input:** Patient data is entered through the UI
2. **AI Prediction:** Model predicts disease + confidence score
3. **Doctor Review:** Doctor evaluates AI output
4. **Feedback Loop:** System learns from doctor decisions

---

## 🔁 Reinforcement Learning Logic

The system improves using feedback:

```
Reward System:
+1 → Doctor accepts AI prediction  
 0 → Doctor modifies prediction  
-1 → Doctor rejects prediction  
```

This helps the model adapt and improve over time.

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ai-health-system.git
cd ai-health-system
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Setup Kaggle API

* Download `kaggle.json` from Kaggle
* Place it in:

```
~/.kaggle/kaggle.json
```

---

### 4️⃣ Run Backend

```bash
uvicorn api:app --reload
```

---

### 5️⃣ Run Frontend

```bash
streamlit run app.py
```

---

## 📁 Project Structure

```
ai_health_system/
│── app.py              # Streamlit frontend
│── api.py              # FastAPI backend
│── db/                 # Database logic
│── ai_engine/          # ML + RL models
│── dataset_manager/    # Kaggle integration
│── models/             # Saved models
│── utils/              # Helper functions
│── config/             # Configurations
```

---

## ⚡ Challenges

* Handling incomplete medical datasets
* Ensuring AI predictions are explainable
* Designing safe human-AI collaboration
* Building full-stack system within limited time

---

## 🌍 Impact

* Reduces medical errors
* Supports faster diagnosis
* Improves patient safety
* Assists doctors in high-pressure environments

---

## 🔮 Future Scope

* Emotion & behavior-aware AI
* Multi-hospital integration
* IoT health data support
* Digital patient health twin
* Federated learning

## 📜 License

This project is for educational and research purposes.

---
