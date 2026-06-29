# YouTube-Analytics-Dashboard-Power-BI-Project-
📌 Project Overview
This project analyzes YouTube video performance using a custom Power BI dashboard built from a large dataset of video metrics. It visualizes engagement, watch behavior, and audience trends to uncover insights about what drives viewer retention and interaction.

🎯 Objectives
Understand viewer engagement patterns across categories, devices, and time.
Measure watch behavior using Watch Percent, Watch Time, and Engagement Rate.
Compare performance metrics like Total Views, Clicks, and Subscriber Engagement.
Identify top-performing categories and time slots for trending videos.

| Measure | Formula | Purpose |
| --- | --- | --- |
| **Engagement Rate** | ``(Likes ``+ ``Comments ``+ ``Shares) ``/ ``Views`` | Shows audience interaction level |
| **Watch Percent** | ``WatchTime ``/ ``VideoDuration ``* ``100`` | Indicates viewer retention |
| **Like–Dislike Ratio** | ``Likes ``/ ``Dislikes`` | Measures sentiment |
| **Days to Trend** | ``DATEDIFF(PublishDate, ``TrendingDate, ``DAY)`` | Tracks how fast videos trend |
| **Engagement per Subscriber** | ``(Likes ``+ ``Comments) ``/ ``Subscribers`` | Evaluates subscriber activity |

📊 Dashboard Pages
Page 1 – Overview
KPI cards for Avg Watch Percent, Avg Watch Time, Total Views, Clicks, and Engagement per Subscriber.
Charts for category distribution, device engagement, and watch time by weekday/weekend.
Heatmap showing total views by device and category.
Pie chart for category share and bar chart for estimated dislikes.

Page 2 – Tooltip Page
Acts as a drill-through tooltip for detailed insights.
Displays Watch Time vs. Like–Dislike Ratio by Month.
Helps users quickly compare engagement trends over time when hovering over visuals.

🧠 Insights
Viewer engagement peaks during morning hours and weekends.
Mobile and tablet users show slightly higher engagement rates.
Tech and Gaming categories attract the most views and dislikes, suggesting high competition.
Average watch percent remains strong (~76%), indicating good content retention.

🛠️ Tools Used
Power BI Desktop for data modeling and visualization
Excel / CSV for data cleaning
DAX for custom measures
YouTube Dataset (Kaggle source)

💡 Future Enhancements
Add sentiment analysis using video comments.
Integrate real-time YouTube API data.
Include predictive modeling for trending likelihood.
