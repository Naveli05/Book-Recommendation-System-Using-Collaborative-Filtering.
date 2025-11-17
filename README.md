# 📚 Book Recommendation System

A complete end-to-end **Book Recommendation System** built using the Book-Crossing dataset.  
Includes data cleaning, EDA, popularity-based recommendations, SVD collaborative filtering, and item-item KNN recommendations.

---

## 🚀 Features
- Data cleaning & preprocessing  
- Exploratory Data Analysis (EDA)  
- Popularity-Based Recommender  
- Model-Based Collaborative Filtering (SVD)  
- Item-Item Collaborative Filtering (KNN + Cosine Similarity)  
- Evaluation using RMSE & MAE  
- User-level & book-level recommendations  

---

## 📁 Dataset
Book-Crossing dataset containing:
- **Books** – title, author, year, publisher  
- **Users** – demographics  
- **Ratings** – explicit (1–10) & implicit (0)  

---

## 🧹 Data Cleaning
- Fixed invalid publication years  
- Cleaned user age and extracted country  
- Removed corrupted book rows  
- Filtered ratings to valid users & ISBNs  
- Filled missing authors/publishers  

---

## 📊 EDA Insights
- Most users aged **20–35**  
- Major countries: **USA, Canada, UK, Germany**  
- Rating **8** is most common  
- Fiction & novels dominate  

---

## ⭐ Recommendation Models

### 1️⃣ Popularity-Based Model
Recommends books with highest weighted score based on:
- Number of ratings  
- Average rating  

### 2️⃣ SVD Collaborative Filtering
- Predicts user–item ratings  
- Tuned using GridSearchCV  
- Produces personalized recommendations  

### 3️⃣ Item-Item KNN
- Cosine similarity between books  
- Recommends similar books (e.g., more like *Harry Potter*, etc.)

---

## 📈 Model Evaluation
- Metrics: **RMSE**, **MAE**  
- SVD performs well for medium–high ratings  
- KNN effective for similarity-based suggestions  

---

## 🛠 How to Run

```bash
git clone https://github.com/yourusername/book-recommendation-system.git
cd book-recommendation-system
pip install -r requirements.txt
jupyter notebook
