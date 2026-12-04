# Customer Segmentation using K-Means Clustering

This project uses unsupervised machine learning to identify groups of customers based on their annual income and spending score.
The objective is to discover customer segments without explicitly stating labelsusing K-means Clustering.

## Dataset
 Mall Customer Segmentation Dataset

Source: Kaggle - Customer Segmentation Tutorial

The dataset contains 200 customer records with the following features:

-CustomerID
-Gender
-Age
-Annual Income (k$)
-Spending Score (1-100)

## Finding the Optimal Number of Clusters

Two evaluation techniques were explored:

## Elbow Method

Used to examine how Within-Cluster Sum of Squares (WCSS) changes as the number of clusters increases.

<img width="595" height="366" alt="image" src="https://github.com/user-attachments/assets/3f4809e2-dbf8-4128-a000-b5707412a935" />


## Silhouette Score

Used to evaluate how well-separated the resulting clusters are.

<img width="201" height="113" alt="image" src="https://github.com/user-attachments/assets/9f031713-b015-49dc-87bc-d51b58be9f83" />

The Silhouette Score was highest at K = 5, with a score of 0.5547.

The Elbow Method also indicated that five clusters were a reasonable choice.

## Cluster Analysis

The final model identified five customer segments.

<img width="417" height="151" alt="image" src="https://github.com/user-attachments/assets/f28ee9ef-bfdf-48a7-ac7f-632ca92d2fdf" />


5. Cluster Analysis
