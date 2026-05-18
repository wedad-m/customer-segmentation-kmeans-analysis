# Customer Segmentation using K-Means

This project applies K-Means clustering to segment credit card customers based on their spending behavior and credit card usage. The goal is to discover meaningful customer groups without using predefined labels.

## Dataset

The dataset used in this project is `CC_GENERAL.csv`. It contains information about credit card customers, such as balance, purchases, cash advance, credit limit, payments, and transaction frequency.

## Project Steps

1. Import the required libraries.
2. Load and explore the dataset.
3. Remove the `CUST_ID` column because it is only an identifier.
4. Check and handle missing values.
5. Visualize the data using histograms, scatter plots, and a correlation heatmap.
6. Scale the features using `StandardScaler`.
7. Apply the Elbow Method to choose a suitable number of clusters.
8. Use Silhouette Score to evaluate clustering quality.
9. Build the final K-Means model.
10. Analyze the customer clusters.
11. Visualize the final clusters using PCA.

## Machine Learning Method

K-Means clustering was used because this is an unsupervised learning problem. The dataset does not contain predefined customer segment labels, so clustering is used to find hidden patterns in customer behavior.

## Final Number of Clusters

The final number of clusters selected was:

**K = 4**

This value was chosen based on the Elbow Method, Silhouette Score, and the interpretability of the customer segments.

## Customer Segments

The final clusters represent different types of credit card customers:

- Customers with moderate balance and regular purchasing behavior.
- High-value customers with high purchases, high credit limits, and high payments.
- Customers who rely more on cash advances.
- Low-activity customers with lower purchases and fewer transactions.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Files in This Repository

- `Customer_Segmentation_KMeans_Analysis.ipynb`: The main notebook containing the full analysis and clustering model.
- `CC_GENERAL.csv`: The dataset used in the project.
- `README.md`: Project description and summary.

## Conclusion

This project shows how K-Means clustering can be used to group credit card customers based on their behavior. These customer segments can help companies understand different customer types and design better marketing strategies, such as loyalty offers, cashback promotions, or financial support products.
