# 📰 RAG News Assistant

A Retrieval-Augmented Generation (RAG) based News Assistant that allows users to search and retrieve relevant news headlines using semantic similarity.

---

## 🚀 Project Overview

This project implements a simple RAG pipeline where:

* News data is stored in a dataset
* Text is converted into vector embeddings
* User queries are matched using similarity search
* Top relevant news headlines are returned via a web interface

---

## 🎯 Features

* 🔍 Semantic search (not keyword-based)
* ⚡ Fast vector similarity using embeddings
* 🌐 Simple and clean Flask web UI
* 🧠 RAG-based architecture (retrieval + response)

---

## 🛠️ Tech Stack

* Python
* Flask
* Sentence Transformers
* NumPy & Pandas
* Endee (Docker)

---
## 🔗 Endee Integration

This project is built using the concepts of the Endee Vector Database.

- Used for: Semantic Search & Retrieval
- Base Repository: https://github.com/endee-io/endee

Endee helps in efficient vector storage and similarity search for building RAG (Retrieval-Augmented Generation) applications.

---

## 📂 Project Structure

```
rag-news-assistant/
│
├── app.py                # Main Flask application
├── vector_store.py       # Handles embeddings & similarity search
├── rag_pipeline.py       # RAG logic for generating responses
├── requirements.txt      # Dependencies
├── dataset/
│     └── news.csv        # News dataset
└── templates/
      └── index.html      # Frontend UI
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/navjot6/rag-news-assistant.git
cd rag-news-assistant
```

---

### 2️⃣ Setup Endee (Vector Database)

Make sure you have Docker installed, then run:
docker pull endee/endee
docker run -p 8000:8000 endee/endee

This will start the Endee vector database locally.
### 2️⃣ Install dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Run the application

```
python app.py
```

---

## 🌐 Usage

Open your browser and go to:

```
http://127.0.0.1:5000/
```

Enter a query like:

```
AI
```

---

## 📊 Output

```
Top relevant news:
- AI startup raises funding
- Medical AI breakthrough
- Machine learning improves healthcare
```

---

## 🧠 How It Works

1. Dataset is loaded from CSV file
2. Text is converted into embeddings using Sentence Transformers
3. Query is converted into vector form
4. Cosine similarity (dot product) is used to find closest matches
5. Top results are displayed to the user

---

## 📌 Future Improvements

🔥 Add real-time news API
💬 Chatbot-style interface
🎨 Enhanced UI/UX
☁️ Deploy on cloud (Render/Heroku)

---

## 👩‍💻 Author

Navjot Kaur

---

## ⭐ Acknowledgement

This project is inspired by modern RAG systems and vector database concepts.
