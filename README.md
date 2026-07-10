# 🛍️ Customer Clustering with KMeans to Boost Business Strategy

## About This Project
Businesses often have thousands of customers but treat them all the same
way. This is inefficient — a high-spending loyal customer deserves
different treatment than a customer who bought once two years ago.

This project applies K-Means Clustering — an unsupervised machine
learning algorithm — to automatically group customers into meaningful
segments based on their purchase behaviour, using the industry-standard
RFM framework.

---

## Problem Statement
A retail business wants to understand its customer base without manually
labelling anyone. Given purchase history data, can we automatically
discover natural customer groups and design a targeted strategy for each?

---

## What is Unsupervised Learning?
In supervised learning (like regression or classification), every data
point has a label the model learns from. In unsupervised learning, there
are no labels. The algorithm discovers hidden structure in the data
entirely on its own.

K-Means is the most popular unsupervised clustering algorithm. It finds
K groups (clusters) such that customers within the same group are as
similar as possible, and customers in different groups are as different
as possible.

---

## RFM Framework

RFM stands for Recency, Frequency, and Monetary value. It is a
proven marketing framework used by companies worldwide to score
and segment customers.

| Metric | Meaning | High Value Signals |
|--------|---------|-------------------|
| Recency | Days since the customer last purchased | Recently active and engaged |
| Frequency | Total number of purchases made | Loyal, habitual buyer |
| Monetary | Total amount spent by the customer | High-value, profitable customer |

A customer who bought recently, buys often, and spends a lot is your
best customer. A customer who hasn't bought in a year, bought only once,
and spent very little is likely lost.

---

## How K-Means Works (Step by Step)

Step 1 — Choose K
  Decide how many clusters to create. We use the Elbow Method to find
  the best value of K.

Step 2 — Initialise Centroids
  Randomly place K centroids (centre points) in the feature space.

Step 3 — Assign Points
  Calculate the Euclidean distance from every customer to each centroid.
  Assign each customer to the nearest centroid.

  Distance formula:
    d = √[ (R1−R2)² + (F1−F2)² + (M1−M2)² ]

Step 4 — Update Centroids
  Move each centroid to the mean position of all customers assigned to it.

Step 5 — Repeat
  Repeat steps 3 and 4 until the centroids stop moving (convergence).

---

## Why Feature Scaling is Critical
K-Means uses Euclidean distance. Without scaling:
  - Monetary values range from $50 to $5,000
  - Frequency values range from 1 to 30
  - Recency values range from 1 to 500

The monetary feature would completely dominate the distance calculation
and the other features would be ignored. StandardScaler transforms all
features to mean=0 and standard deviation=1 so every feature
contributes equally.

---

## Finding the Right K

### Elbow Method
We plot inertia (within-cluster sum of squared distances) for K=2 to 10.
Inertia always decreases as K increases. The "elbow" is the point where
adding more clusters gives diminishing returns. The elbow appeared at K=4.

### Silhouette Score
Measures how similar a customer is to its own cluster versus other
clusters. Score ranges from -1 to +1. Higher is better.
Silhouette score also peaked at K=4, confirming our choice.

---

## Customer Segments Discovered

After fitting K-Means with K=4 and mapping clusters to business labels:

🏆 Champions
  - Very low recency (purchased recently)
  - High frequency (buy often)
  - High monetary value (big spenders)
  - Action: Reward them with loyalty perks. Ask for reviews.
    Give early access to new products. They are your brand advocates.

💚 Loyal Customers
  - Medium recency
  - Medium-high frequency
  - Medium spend
  - Action: Upsell premium products. Offer loyalty points.
    These customers have potential to become Champions.

⚠️ At Risk
  - High recency (haven't purchased in a while)
  - Low frequency
  - Medium spend
  - Action: Send personalised win-back emails. Offer a discount.
    Survey to understand why they stopped buying.

💀 Lost Customers
  - Very high recency (inactive for a long time)
  - Very low frequency
  - Low monetary value
  - Action: One final re-engagement campaign with a heavy discount.
    If no response, accept as churned and redirect budget elsewhere.

---

## PCA Visualisation
Since RFM is a 3-dimensional space, we used Principal Component Analysis
(PCA) to reduce it to 2 dimensions for visualisation. PCA finds the
directions of maximum variance in the data and projects all points onto
those axes. The first two components captured the majority of the
variance, giving a clear 2D view of the four clusters.

---

## Key Findings
- K=4 was confirmed by both Elbow Method and Silhouette Score
- Champions generate the most total revenue despite being fewer in number
- Lost Customers are the largest segment — a significant business risk
- Price promotions should be focused on At Risk customers, not Champions
  (Champions already buy without discounts — you'd just reduce margin)

---

## What I Learned
1. Unsupervised learning finds patterns without any labels — the model
   discovers structure entirely from the data itself.
2. Feature scaling is not optional for K-Means — it is mandatory.
   Skipping it produces meaningless clusters.
3. Never pick K by guessing. Always use the Elbow Method and validate
   with Silhouette Score.
4. PCA is a powerful tool not just for modelling but for making
   high-dimensional data humanly understandable.
5. The real value of clustering is the business decision that follows —
   the model is only useful if the segments lead to different actions.

---

## Tech Stack
- Python 3.10
- Pandas — RFM feature creation and data handling
- NumPy — numerical operations
- Matplotlib & Seaborn — Elbow curve, PCA scatter, revenue charts
- Scikit-Learn — KMeans, StandardScaler, PCA, silhouette_score
- Jupyter Notebook — interactive development

---

## Author
Anantha Reddy
B.Tech — Electrical & Electronics Engineering
Vignan's Lara Institute of Technology and Science
CGPA: 7.67 | Completed: June 25, 2026
IBM Skills Network × CognitiveClass.ai | Course ID: GPXX0MYYEN
