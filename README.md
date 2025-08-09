# Utilizing Looker Studio to Present Viewer Interaction Metrics on BLACKPINK's YouTube Videos

## 📌 Project Description
This project is a **scientific research (penelitian ilmiah)** conducted as part of an academic requirement in the university.  It aims to analyze viewer interaction metrics (views, likes, comments) on videos from BLACKPINK's official YouTube channel.  Data was collected using **YouTube Data API v3** via Python-based web scraping, processed in Jupyter Notebook, and visualized interactively using **Looker Studio**.

---

## Objectives
- Present viewer interaction metrics in a concise and informative visualization format.
- Identify top-performing videos based on views, likes, and comments.
- Compare content performance by video category and artist.

---

## Dataset
- **Source**: BLACKPINK Official YouTube Channel  
- **Date Range**: June 28, 2016 – May 8, 2025  
- **Format**: CSV file obtained from web scraping and data processing  
- **Main Attributes**:
  - `title` → Video title
  - `artist` → BLACKPINK member featured
  - `video_type` → Video category (Music Video, Performance, Teaser, Behind The Scenes, Other)
  - `category_id` → Category code
  - `published_at` → Publication date
  - `views`, `likes`, `comments` → Interaction metrics
  - `url` → Video link

---

## Methodology
1. **Data Collection**  
   - Using *YouTube Data API v3* with `google-api-python-client` library.
   
2. **Data Processing**  
   - Data cleaning (removing duplicates, checking null values).
   - Category correction and classification based on video titles.
   - Detecting featured artist names from titles.

3. **Visualization**  
   - Interactive dashboard in Looker Studio.
   - Components include scorecards, bar charts, pie charts, line charts, and interactive filters.

4. **Testing**  
   - Conducted *Black Box Testing* to ensure visualization functionality met requirements.

---

## Visualization Results
🔗 **[View Dashboard on Looker Studio]( https://lookerstudio.google.com/s/qoF5r4wK_8E)**

**Key Insights**:
- *"DDU-DU DDU-DU" M/V* has the highest view count (>2.29 Billion).
- The year 2020 recorded the peak in total likes.
- Lisa achieved the highest like percentage (33.5%) among BLACKPINK members.

---

