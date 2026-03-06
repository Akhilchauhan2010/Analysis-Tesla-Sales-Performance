# Analysis-Tesla-Sales-Performance
Project Overview
This project analyzes Tesla's social media performance, ad spend ROI, and follower growth across multiple digital platforms (Facebook, Instagram, Twitter, and YouTube). By evaluating marketing campaigns such as the Cybertruck Launch, Model Y Campaign, FSD Update, and Sustainability Drive, this analysis uncovers insights into how different content types, hashtags, and platforms drive engagement and ultimately influence consumer behavior and sales pipelines.

🎯 Key Objectives
The analysis is broken down into several core data tasks:

Post-Level Performance (Task 1 & 2): Analyzing specific post metrics (Likes, Shares, Comments, Impressions, Reach, Clicks) to calculate Engagement Rates by platform and content type (Video, Image, Reel, Story, Carousel, Text).

Follower Growth & Ad Spend (Task 3 & 6): Tracking weekly net followers against advertising spend to determine the cost-effectiveness of audience acquisition.

Hashtag & Content Strategy (Task 4): Evaluating the effectiveness of branded tags (#TeslaCoInnovation, #FutureOfDriving, #EVRevolution) to see which generates the highest average likes and comments.

Campaign ROI & Uplift (Task 5): Calculating Total Budget vs. ROI% for core marketing campaigns. We also measure the "Uplift" (Engagement rate before vs. during the campaign).

🗂️ Dataset Description
The data consists of normalized relational datasets exported as CSVs:

Social Posts Dataset: Post ID, Platform, Date, Content Type, Impressions, Reach, Clicks, Hashtags, Campaign_Name.

Engagement Dataset: Aggregated Sum of Likes, Sum of Shares, Sum of Comments cross-referenced by platform and content type.

Follower Tracking: Week_Start_Date, New_Followers, Unfollows, NET_followers, Total_Followers, GROWTH RATE.

Campaign & Financials: Total_Budget, Ad_Spend, ROI %, Avg.Before, Avg.During, uplift.

🛠️ Tools & Technologies Used
Data Processing & Cleaning: Microsoft Excel / CSV handling

Data Aggregation: Pivot Tables (Grouping by Week, Platform, Content Type)

Metrics Calculation: Custom formulas for Engagement Rate, Growth Rate, and Campaign Uplift

💡 Key Findings & Insights
Based on the extracted aggregations:

Platform Strengths: Different platforms yield different engagement results. For instance, YouTube and Twitter consistently show strong engagement rates for high-production campaigns (like the FSD Update).

Content Formats: Visual/interactive content (Carousels and Reels) generally yields higher shareability and click-through rates compared to plain text posts.

Hashtag Optimization: #TeslaCoInnovation and #EVRevolution drive massive reach.

Campaign ROI: The Cybertruck Launch and Model Y Campaign saw significant spikes in net followers, justifying the high ad spend associated with these pivotal release periods.
