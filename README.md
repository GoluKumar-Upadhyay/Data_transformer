# 🏛️ Intelligent Government Data Search System (Flask + FAISS)

A **Flask-based intelligent search and classification system** built on a **hierarchical government dataset (NCO 2015)**.  
The system enables **real-time, scalable, and accurate search** across occupational codes using **FAISS vector similarity search**.

Designed for **e-governance, labor analytics, and public data platforms**.

---

## 🔍 Project Overview

Government datasets are often:
- Large
- Hierarchical
- Difficult to search using traditional SQL or keyword-based methods

This project solves that challenge by combining:
- **Hierarchical occupational data**
- **Vector-based semantic search**
- **FAISS for ultra-fast retrieval**
- **Flask for API and web access**

Users can enter **any occupation code, title code, or keyword**, and instantly receive the **complete hierarchical classification**.

---

## 🧠 Dataset Hierarchy

The dataset follows the official **NCO 2015 classification hierarchy**:

<img width="1054" height="227" alt="image" src="https://github.com/user-attachments/assets/ca1cad60-ea6d-479f-8d24-eb4b3267138d" />

--

### 📌 Core Fields

- `Division_code`, `Division`
- `Subdivision_Code`, `Subdivision_name`
- `Group_Code`, `Group_Name`
- `Family_Code`, `Family_Name`
- `title_Code`, `title_x`
- `2004_code`, `title_y`
- `Description`

---

## ⚙️ System Architecture

<img width="1244" height="394" alt="image" src="https://github.com/user-attachments/assets/207f413a-d392-4ba6-b4f6-6cfd70fe8849" />
--

---

## 🚀 Key Features

✅ **FAISS-based real-time search**  
✅ **Hierarchical government data mapping**  
✅ **Flask REST API support**  
✅ **High scalability for large datasets**  
✅ **Fast and accurate retrieval**  
✅ **Enterprise & e-governance ready**

---

## 🛠 Technologies Used

| Layer | Technology |
|-----|-----------|
Backend | Flask |
Search Engine | FAISS |
Language | Python |
Data Handling | Pandas, NumPy |
Vectorization | TF-IDF / Embeddings |
Deployment Ready | Yes |

---

## 🔐 Enterprise Capabilities

- 🔒 Secure API structure
- 🧑‍💼 Role-based access (extendable)
- 🌐 Multilingual support (future-ready)
- 🎙️ Voice search integration (future scope)
- 🔐 Encryption-compatible architecture

---

## 🧪 Example Search

### 🔹 Input
- Title Code / Occupation ID
  
### 🔹 Output
<img width="1093" height="437" alt="image" src="https://github.com/user-attachments/assets/8f4050d7-3d74-4f8d-ad40-fa7493fb64ab" />
--

---

## 🌍 Real-World Use Cases

- Government occupational portals
- E-Governance classification systems
- Skill & job mapping platforms
- Labor market analytics
- Public policy research
- AI-powered government search engines

---


---

## ▶️ How to Run the Flask App

1. Clone the repository
```bash
git clone https://github.com/GoluKumar-Upadhyay/Data_transformer







