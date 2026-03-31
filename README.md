# 📊 Hidden Cost of Free Apps Dashboard

> “Free apps aren’t free — you pay with your time and data.”

---

## 🚀 Project Overview

This project analyzes the **hidden cost of free mobile applications** by combining:

- 📱 App usage behavior (time spent)
- 🔐 Privacy risk (permissions data)
- 📊 Popularity metrics (installs)

The goal is to uncover how users unknowingly **trade their time and privacy** while using free apps.

<img width="1138" height="744" alt="image" src="https://github.com/user-attachments/assets/402343ec-c97d-4bab-a500-6cf5d690093b" />

---

## 🎯 Problem Statement

Most users believe free apps are harmless, but in reality:

- They consume significant **user time**
- They request **sensitive permissions**
- They generate hidden **economic and privacy costs**

This dashboard provides a **data-driven perspective** on these hidden trade-offs.

---

## 📂 Dataset Used

1. **Google Play Store Dataset**
   - App Name
   - Category
   - Installs
   - Ratings & Reviews

2. **Android Permissions Dataset**
   - Dangerous Permissions Count
   - Safe Permissions Count
   - Total Permissions

---

## 🛠️ Data Processing

- Cleaned inconsistent app names
- Merged datasets using `App_Name`
- Filtered relevant categories
- Removed nulls and duplicates

---

## 📐 Feature Engineering

Created meaningful metrics:

- **Privacy Risk Score**  
  → Based on ratio of dangerous permissions  

- **Estimated Daily Usage**  
  → Category-based usage approximation  

- **Monthly Time (hrs)**  
  → Daily usage × 30  

- **Time Value Loss (₹)**  
  → Time × assumed hourly value  

---

## 📊 Dashboard Features

### 🔝 KPI Cards
- Total Apps
- Average Privacy Risk
- Total Time Waste
- Total Value Lost

---

### 🎯 Key Visuals

#### 1. Hidden Cost vs Privacy Risk (Scatter Plot)
- X-axis → Monthly Time (hrs)
- Y-axis → Privacy Risk Score
- Size → Installs
- Insight:
  - Top-right quadrant = 🚨 Dangerous Apps
  - Bottom-right = ⏳ Time Wasters
  - Top-left = ⚠️ Risky but less used

---

#### 2. Top Time Consuming Apps
- Identifies apps consuming the most user time

---

#### 3. Most Risky Apps
- Highlights apps with highest privacy risk

---

#### 4. Risk by Category
- Shows which app categories are most privacy-invasive

---

### 🎛️ Interactivity
- Category-based filtering
- Risk-level segmentation

---

## 🧠 Key Insights

- High-usage apps are not always the most risky
- Finance and communication apps show higher privacy sensitivity
- Entertainment and video apps dominate time consumption
- Users pay indirectly through **time + data exposure**

---

## 🛠️ Tools & Technologies

- Power BI
- DAX (Data Analysis Expressions)
- Data Cleaning & Transformation

---

## 📈 Future Improvements

- Real usage data integration
- User-level behavior analysis
- Monetization vs privacy comparison
- App recommendation system

---

## 🙌 Conclusion

This dashboard demonstrates that:

> “If you're not paying for the product, you are the product.”

It provides a clear, visual understanding of how **free apps come with hidden costs** in terms of time and privacy.

---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub and connect with me on LinkedIn!

---
