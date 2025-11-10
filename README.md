# 🎯 Vibe Matcher Prototype — Shaik Shahid

## 🧠 Project Overview
**Vibe Matcher** is a lightweight AI recommendation prototype that matches a user’s “vibe” — such as _urban chic_, _boho weekend_, or _minimalist office_ — to relevant fashion products.  
It demonstrates how text embeddings and cosine similarity can power modern recommendation systems.

This project was built as part of the **Nexora Internship Assessment** and developed entirely in **Google Colab** using a real dataset from **Kaggle**.

---

## 📂 Dataset
**Source:** [Fashion Products — Kaggle (Bhanupratap Biswas)](https://www.kaggle.com/datasets/bhanupratapbiswas/fashion-products)  
**Size:** 1 000 products  
**Features:** Product Name, Brand, Category, Color, Size, Price, Rating  

A new field called `desc` was created by combining these columns into a natural language product description such as:  
> “Adidas Sneakers in Men’s Fashion, Color: Black, Size: 10”

---

## ⚙️ Tech Stack
- **Python 3.10+**
- **Google Colab**
- **pandas, NumPy**
- **scikit-learn (cosine similarity)**
- **matplotlib (latency plot)**
- **kagglehub (dataset access)**
- **ipywidgets (interactive input UI)**

---

## 🚀 Workflow
1. Load and clean the Kaggle dataset.  
2. Build `desc` field (combined text features).  
3. Generate offline **deterministic embeddings** to simulate vector representations.  
4. Implement cosine similarity to measure vibe–product closeness.  
5. Display top-3 matching items and similarity scores.  
6. Evaluate latency and overall performance.  
7. Add interactive input for live vibe queries.

---

## 💡 Key Features
- 🔹 **Offline Embeddings:** Reproducible mock embeddings (no API key needed)  
- 🔹 **Cosine Similarity Ranking:** Mathematically finds best matches  
- 🔹 **Latency Tracking:** Shows time per query  
- 🔹 **Interactive UI:** Enter any vibe and get instant recommendations  
- 🔹 **Reflection Section:** Clear summary of learning and future improvements  

---

## 📊 Results & Observations
| Query | Example Top Product | Score |
|:------|:--------------------|:------:|
| energetic urban chic | T-Shirt | 0.086 |
| relaxed boho weekend | Dress | 0.074 |
| minimalist office sleek | Blazer | 0.091 |

*(Scores are low because embeddings are simulated offline. Real AI embeddings like Gemini/OpenAI would produce higher semantic matches.)*

---

## 🔭 Future Improvements
1. Integrate **Gemini or OpenAI Embeddings** for real semantic understanding.  
2. Use **FAISS or Pinecone** for large-scale vector search.  
3. Build a **Streamlit or Gradio Web UI**.  
4. Add **image embeddings** for visual matching.  
5. Include **user feedback (👍/👎)** to personalize results.

---

## 🧑‍💻 Author
**Shaik Shahid**  
🎓 B.Tech CSE (AI & ML), Kalasalingam Academy of Research and Education  
📧 shahidshaik9898p@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/shaik-shahid-7a1897282) | [GitHub](https://github.com/Shahidshaik999)

