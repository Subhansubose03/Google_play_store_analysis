📊Summarized Insights

1. Dataset Cleaning

The dataset contained missing values in key columns (Rating, Reviews, Installs) which were removed.

Columns like Installs and Price had formatting issues (symbols like +, ,, $) which were cleaned.

Duplicates were dropped, and version-related nulls were filled with placeholders.

After cleaning, the dataset was ready for analysis with no major inconsistencies.

2. App Categories

Games dominate the Play Store, followed by Tools, Entertainment, Productivity, and Communication.

These categories collectively account for the majority of apps.

However, dominance in count does not always mean higher ratings or installs.

3. Category Ratings

Education, Books & Reference, and Events apps often achieve the highest average ratings (close to 4.5+).

Dating and Social categories tend to have lower average ratings, suggesting mixed user satisfaction.

This indicates niche, content-focused categories are better at engaging users.

4. Reviews vs Ratings

A clear positive relationship exists: apps with more reviews usually have higher visibility and tend to hold decent ratings.

However, extremely popular apps (millions of reviews) often stabilize around an average rating (4.1–4.3).

5. Installs by Category

Games, Communication, Social, and Tools dominate in total installs.

Maps & Navigation and Productivity apps show relatively high installs per app, signaling strong demand despite fewer titles.

This suggests some categories are more concentrated but still achieve large user bases.

6. Free vs Paid Apps

The store is heavily skewed toward free apps (90%+).

Paid apps are fewer but sometimes score slightly higher ratings, possibly due to dedicated users.

Free apps, however, gather the overwhelming majority of installs and reviews.

7. Content Ratings

Most apps are rated “Everyone”, making the store broadly family-friendly.

Smaller segments exist for Teen and Mature 17+ apps.

The broad focus on “Everyone” indicates Google Play’s mass-market approach.

8. App Size

Most apps fall between 5 MB and 40 MB.

Games are typically the largest apps by size, while Productivity/Tools apps are usually lightweight.

Larger size correlates with categories that require richer media.

9. Last Updated / Staleness

Many apps receive regular updates, but some categories (e.g., Events, Parenting) lag behind in updates.

Frequent updates are correlated with higher installs and better ratings.

Actively maintained apps are rewarded by both users and visibility.

10. Data Quality / Outliers

A few invalid values existed (ratings above 5, inconsistent installs text), cleaned during preprocessing.

Some duplicate app names appeared, which were dropped.

After cleaning, the dataset quality was reliable for insights.