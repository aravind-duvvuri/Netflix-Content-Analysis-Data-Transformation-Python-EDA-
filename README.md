# 🎬 Netflix Content Analysis & Data Transformation

## 📌 Overview
This project analyzes Netflix content data to uncover trends in movies and TV shows across genres, countries, and release years. It involves extensive data cleaning, transformation, and exploratory analysis.

---

## 📊 Dataset
- Netflix dataset (~8800+ titles)
- Features include:
  - Title, Type (Movie/TV Show)
  - Director, Cast, Country
  - Genre, Release Year, Rating
  - Duration and Date Added

---

## 🧠 Problem Statement
- Understand distribution of content across genres and countries  
- Analyze trends in movies vs TV shows  
- Identify patterns in content duration and release years  

---

## 🔧 Approach

### 1. Data Cleaning & Transformation
- Handled missing values in director, cast, country, and rating  
- Unnested multi-valued columns (director, cast, genre, country)  
- Created a structured dataset by merging multiple transformed tables  

### 2. Feature Engineering
- Converted duration into numeric categories  
- Extracted date features (month, year, week)  
- Standardized and cleaned categorical values  

### 3. Exploratory Data Analysis
- Analyzed distribution of genres and content types  
- Compared movies vs TV shows (~70% vs 30%)  
- Studied duration trends and content spread across countries  

---

## 📈 Key Insights
- Movies dominate Netflix content compared to TV shows  
- Certain genres like Drama and International content are highly prevalent  
- Content distribution varies significantly across countries  
- Duration patterns show most content falls within specific time ranges  

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy)  
- Matplotlib, Seaborn  

---

## 🚀 Conclusion
The analysis highlights content distribution patterns and provides insights into Netflix’s content strategy across genres, regions, and formats.

---

## 📁 Project Structure
- `netflix_analysis.ipynb` 
---

## 📬 Author
Aravind Duvvuri
