# Social Media Analysis Dashboard

An interactive browser-based Data Analyst internship project by **Nagashree Poojari** that cleans raw multi-platform social media CSV data, filters out duplicates and fake accounts, and visualizes engagement metrics.

## Key Features
- **CSV Upload & Sample Dataset:** Upload custom social media CSV files or explore built-in sample data for South India.
- **Automated Data Cleaning:**
  - **Duplicate Removal:** Removes rows where `post_id` has already appeared.
  - **Fake Account Detection:** Filters out accounts with fewer than 25 followers or where `likes + comments + shares > reach`.
- **Interactive Dashboard:** Filter metrics by Platform (Instagram, Facebook, X, YouTube), South Indian State, and Campaign.
- **KPIs & Visualizations:** Tracks average engagement rate by platform, monthly trends, content type performance, regional reach, and top 10 posts.

## Formulas Used
- **Engagement Rate (%)** = `(Likes + Comments + Shares) ÷ Reach × 100`
