# EdTech Course Analysis & Power BI Dashboard

## 📊 Project Overview
This project focuses on analyzing data from various EdTech platforms to uncover valuable insights and trends in the online education space. As a Data Analyst for an EdTech startup looking to expand its recorded lectures offerings, the goal is to clean, process, and visualize the data. The final output is an interactive Power BI dashboard that helps the startup identify areas for improvement, strategic growth opportunities, and learner preferences.

## 🎯 Problem Statement
The startup needs to make data-driven decisions to strategically grow its recorded lecture services. By analyzing existing EdTech course data, we aim to understand:
- Learner demand and category preferences.
- Viewer engagement patterns across categories, sub-categories, and languages.
- The most sought-after skills in today's educational landscape.
- The impact of accessibility features like subtitles on viewer engagement.
- High-performing instructors and the relationship between course duration and viewership.

## 🔑 Key Insights & Objectives Analyzed
The analysis and the resulting Power BI dashboard are designed to address the following key business questions, with a primary emphasis on **category-wise** insights:

1. **Course Distribution:** Trends in course types across different categories and sub-categories to align with learner demand.
2. **Viewer Engagement:** Average views per category, sub-category, and language to inform content development strategies.
3. **Skill Relevancy:** The most commonly taught skills in the current job market, categorized for maximum impact.
4. **Language Distribution:** The spread of languages used in course creation.
5. **Language Preferences:** Top 5 categories analyzed for language preferences to optimize accessibility and align with audience demand.
6. **Subtitle Impact:** The relationship between subtitle availability and the number of course views.
7. **Top Instructors:** Identifying the top 3 rated instructors per category/sub-category for potential content partnerships.
8. **Course Duration vs. Engagement:** How course length influences viewer engagement, factoring in flexible scheduling up to 200 hours.
9. **Skill Variety Impact:** Investigating if the variety of skills offered within categories measurably affects viewership.

## 🗂️ Dataset Overview
The dataset used in this analysis (`Online_Courses.csv`) contains extensive information about online courses, including:
- **Course Details:** Title, URL, Short Intro, Duration, Course Type, Level.
- **Categorization:** Category, Sub-Category.
- **Instructors & Ratings:** Instructors, Rating, Number of Viewers, Number of Reviews.
- **Language & Accessibility:** Language, Subtitle Languages.
- **Content:** Skills taught, Prerequisites, What you will learn.
- **Source:** Site / Platform.

## 🛠️ Tech Stack
- **Data Analysis & Visualization:** Power BI (`.pbix`)
- **Data Cleaning & Preparation:** Power Query / Python / DAX (Depending on implementation)
- **Data Source:** CSV File

## 📁 Repository Structure
- `Edtec Analysis.pbix` - The complete Power BI Dashboard containing all visualizations and DAX measures.
- `Online_Courses.csv` - The raw dataset used for analysis.
- `Project Problem Statement.pdf` - The original client requirements and problem statement.
- `README.md` - Project documentation.

## 🚀 How to Use
1. Clone this repository to your local machine.
2. Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3. Open `Edtec Analysis.pbix` to interact with the dashboard and view the analysis.
4. If the data source needs to be refreshed, update the data source settings in Power BI to point to the local path of `Online_Courses.csv`.
