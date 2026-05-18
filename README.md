## Final Questions

1. Why is this an unsupervised learning problem?
we don't know in advance which group each customer belongs to. We're discovering patterns on our own.

2. Why did we remove the `CUST_ID` column?
It's just an ID, it doesn't describe customer behavior at all, so it would confuse the clustering.

3. Which columns had missing values?
Two columns contained missing values:
  CREDIT_LIMIT: 1 missing value
  MINIMUM_PAYMENTS: 313 missing values

4. How did you handle the missing values?
I filled them with the mean of each column using df.fillna(df.mean()).

5. Why is scaling important before applying K-Means?
Because K-Means uses distance. If one feature has much larger values than another, it will dominate the result. Scaling makes all features equally important.

6. Why is scaling important before applying K-Means?
K = 3. The elbow curve bends at K=3 and it also has the highest silhouette score (0.2506), so it gives the best and most interpretable clusters.

7. Which K value did you choose? Explain your answer using the elbow method and silhouette score.
Cluster 0 → Cash advance-heavy customers, high balance, barely pay in full.
Cluster 1 → Big spenders, high payments, most engaged customers.
Cluster 2 → Low activity, low spending, the majority of customers.

8. Which cluster may represent high-value customers?
Cluster 1 — they spend the most and make the highest payments.

9. Which cluster relies most on cash advance?
Cluster 0 — their cash advance is ~$3,870 on average and they almost never pay in full.

10. How can a company use these clusters?
Cluster 0 → offer debt management or low-interest loans, watch for credit risk.
Cluster 1 → reward them with cashback and loyalty perks to keep them.
Cluster 2 → send offers and promotions to get them more active.
