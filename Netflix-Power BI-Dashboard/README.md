# 🎬 Netflix Power BI Dashboard

## 📊 Project Overview
This project is an **interactive Power BI dashboard** built using a Netflix IMDb dataset.  
It provides insights into **content distribution, IMDb ratings, runtimes, age certifications, and release trends** across Netflix titles.  
The goal is to help stakeholders understand **what type of content performs best** and **how Netflix’s library has evolved over the years**.

---

## 🧾 Dataset Information
- **Source:** Netflix IMDb dataset (Kaggle / public dataset)
- **Total Records:** ~7,000 titles  
- **Columns Used:**
  - `title`
  - `type` (Movie / TV Show)
  - `release_year`
  - `runtime`
  - `imdb_score`
  - `imdb_votes`
  - `age_certification`
  - `description`

---

## ⚙️ Tools & Techniques Used
- **Power BI Desktop**
- **Power Query** → Data cleaning (removed null & empty values)
- **DAX (Data Analysis Expressions)** → Custom measures
- **Data Visualization** → Interactive charts, KPIs, and slicers
- **Slicers Added:** Type (Movie/Show), Release Year

---

## 📈 Dashboard Features

### 🔹 Key Visuals
1. **Movie vs TV Show Distribution** — Donut chart showing content share  
2. **Top 10 Titles by IMDb Score** — Table visual  
3. **Most Common Runtime** — KPI card  
4. **Most Releases in a Year** — KPI card  
5. **IMDb Votes Over Time** — Trend analysis with line chart  
6. **Average Runtime Over Years** — Line chart for content runtime trends  
7. **Age Certification vs IMDb Score** — Bar chart for content maturity levels  
8. **Runtime vs IMDb Score** — Scatter plot showing correlation  
9. **Average IMDb Score per Year** — Line chart  
10. **Movies vs Shows Over the Years** — Area chart trend comparison  
11. **IMDb Score vs IMDb Votes** — Relationship analysis chart  

---

## 💡 Key Insights
- **Movies** make up **around 64%** of Netflix’s total content.  
- The **most common runtime** across titles is **90 minutes**.  
- **2019** had the **highest number of releases** on Netflix.  
- **TV-MA** and **TV-14** are the most frequent age certifications, showing Netflix’s focus on mature and teen audiences.  
- **Average IMDb scores** remained stable across years with peaks around **2015–2020**.  
- **Higher runtimes** don’t always mean **higher IMDb ratings** — there’s moderate correlation.



