# 💰 Expense Management System

A full-stack **Expense Management System** built using:

* 🎯 **Frontend**: Streamlit
* ⚙️ **Backend**: FastAPI
* 🧪 **Testing**: Pytest (optional)

This project allows users to track, analyze, and manage expenses efficiently with a simple UI and a scalable backend.

---

## 📂 Project Structure

```
expense-management-system/
│
├── frontend/        # Streamlit UI application
├── backend/         # FastAPI backend server
├── tests/           # Unit & integration tests
├── requirements.txt # Python dependencies
└── README.md        # Project documentation
```

---

## 🚀 Features

* 📊 Expense analytics (monthly/category-wise)
* 🔗 REST API integration using FastAPI
* ⚡ Interactive UI with Streamlit
* 🧱 Clean modular architecture (frontend + backend separation)

---

## 🛠️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
https://github.com/juliet3-lab/Expense-Tracking-System
cd expense-management-system
```

---

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv
```

#### Activate environment:

* **Windows**

```bash
venv\Scripts\activate
```

* **Mac/Linux**

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

### 🔹 Start FastAPI Backend

```bash
uvicorn backend.server:app --reload
```

* API will run on:
  👉 http://127.0.0.1:8000

---

### 🔹 Start Streamlit Frontend

```bash
streamlit run frontend/app.py
```

* App will open in browser:
  👉 http://localhost:8501
---

## 📌 Tech Stack

* Python 🐍
* FastAPI ⚡
* Streamlit 🎨
* Pandas 📊

