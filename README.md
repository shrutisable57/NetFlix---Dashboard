# 📺 Netflix Content Dynamics: A Global Catalog Analysis Dashboard

A concise, high-level data visualization of the Netflix content library from 1925 to 2021, focusing on metrics such as total titles, release trends, genre popularity, content rating distribution, and geographical footprint.

---

## Short Description / Purpose

The **Netflix Content Dynamics Dashboard** is a data exploration tool designed to provide a quick, visual overview of the platform's catalog characteristics. It aggregates and displays crucial metrics like the number of movies, directors, content ratings, and total shows across release years. The primary goal is to help users, such as content strategists or researchers, understand the **scale, composition, and evolution of the Netflix library** up to the year 2021.

---

## Tech Stack

The dashboard was built using the following tools and technologies:

* **📊 Data Visualization Platform:** Power BI Desktop or Tableau (Typical BI tool for this style of report).
* **📂 Data Transformation:** Power Query (M Language) or equivalent ETL process for cleaning and preparing the raw data.
* **🧠 Calculations/Measures:** DAX (Data Analysis Expressions) or calculated fields for key performance indicators (KPIs) and aggregations.
* **📝 Data Source:** A structured dataset Kaggle's Netflix Movies containing title records.
* **📁 File Format:** .pbix (Power BI) for development and **.jpg/.png** for the dashboard snapshot.

---

## Data Source

Source: **Kaggle Dataset *Netflix Movies and TV Shows*** or similar public data.

---

## Features / Highlights

### Business Problem

Netflix needs deep insights into its content library to inform strategic acquisitions, production investments, and geographic targeting. Analyzing the sheer volume of data is challenging without a visual summary.

Key questions addressed by the dashboard:
* What is the total size and composition of the content library?
* Which content ratings (e.g., TV-MA, PG-13) dominate the catalog?
* What is the release year trend for new content?

### Goal of the Dashboard

To deliver a **static, visual, and highly summarized tool** that immediately shows the user the **scale, composition, trend, and geographic spread** of the Netflix library.

### Walkthrough of Key Visuals (Briefly!)

* **Key KPIs (Top Row):** Shows the scale: **8,809 Total Titles**, **4,527 Total Directors**, and content range from **1925 to 2021**.
* **Rating by Movies (Bar Chart):** Highlights the dominance of mature content, with **TV-MA** and **TV-14** being the most frequent ratings.
* **Genres by Total Shows (Bar Chart):** Ranks popular genres; **Dramas**, **International Movies**, and **Stand-Up Comedies** are the most common.
* **Count of Shows by Country (Map):** A heat map showing the highest content volume and representation in **North America, Asia, and Europe**.
* **Count of Movies and Shows (Donut Chart):** Shows the clear content type split: **Movies (69.62%)** significantly outweigh **TV Shows (30.38%)**.
* **Total Shows by Release Year (Line Chart):** Reveals an **exponential increase in content volume starting around 2010**, peaking near 2021, illustrating aggressive recent content expansion.

### Business Impact & Insights

* **Content Strategy:** The library is film-heavy (**~70% Movies**) with a strong focus on **International Drama**.
* **Audience Targeting:** The prevalence of **TV-MA/TV-14** confirms a strategic targeting of adult and young-adult demographics.
* **Growth Trajectory:** The most significant catalog expansion was highly concentrated in the last decade, showing a dramatic ramp-up in content acquisition/production efforts.

---

## Screenshots / Demos

![Netflix Dashboard Snapshot](https://github.com/shrutisable57/NetFlix---Dashboard/blob/main/Netflix_snapshot_of_Dashboard.png)
