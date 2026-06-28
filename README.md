# Customer Segmentation using K-Means Clustering

## SkillCraft Technology - Machine Learning Internship

**Track:** Machine Learning

**Assignment:** 2 - Customer Segmentation using K-Means Clustering

---

# Overview of the Project:

This project is focused on implementing a customer segmentation algorithm to analyze customers based on their purchasing habits as a retail mall would do.

Our goal is to analyze the customers as a group or cluster so that companies can better understand how their customers behave and therefore, use this information to create targeted marketing campaigns.

---

# Data

**Data File We Will Use: Mall Customer Dataset**

The data contains a sample size of **200** customers with the following features:

• CustomerID

• Gender

• Age

• Annual Income (k$)

• Spending Score (1-100)

Clustering model was created based on:

• Annual Income (k$)

• Spending Score (1-100)

---

# Technology Used

• Python

• Google Colab

• Pandas

• NumPy

• Matplotlib

• Seaborn

• Scikit-learn


---

# Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unmonitored machine learning technique used to identify the similar characteristics of customers and group them into different groupings or clusters based on the characteristics.

It works by grouping data points together into groups based on how “far” away they are from each other.


---

# Project Work Flow

1. Importing Required Libraries

The first step was to import every library I will use to analyze, visualize, preprocess data and cluster the customers.

---

2. Load the Dataset

The next step in my project was to load the Mall Customer Data into a Pandas dataframe.

---

3. Exploratory Data Analysis

For this section, I performed the following:

• Number of rows and columns

• Basic information about the dataset

• Descriptive Statistics (mean, median, std, etc)

• Checking for missing values

• Checking for duplicate records
### 4. Feature Selection

Two features were picked:

- Annual Income (in thousands)
- Spending Score (1 through 100)

These two features will help provide meaningful insight into how customers buy so we can separate them into segments.

---

### 5. Feature Scaling

The selected features were standardized using the method **StandardScaler** to enhance the clustering function.

---

### 6. Elbow Method

The Elbow Method was used to determine the optimum number of clusters for the K-Means Clustering Algorithm.

The optimum number of clusters is the following:

**K=5**

---

### 7. Model Training

The K-Means Clustering Algorithm was trained with:

- K=5 (clusters) 
- Random State = 42

---

### 8. Customer Segmentation

Each customer has been assigned to one of five clusters, and customer segments have been compared against the centroids of the respective clusters. 

# 1. Data Visualizations

There will be multiple visualizations associated with the project including:

- Elbow Method
- Customer Segmentation with K-Means
- Correlation Heat Map
- Number of Customers in Each Cluster
- Pair Plot Visualization

# 2. Business Insights

The clustering algorithm was able to find five distinct customer segments.

These segments may be used for:

- Identifying high-value customers
- Designing targeted marketing campaigns
- Increasing customer retention
- Increasing sales through targeted promotions
- Understanding the purchasing habits of customers

Customer segmentation is an important aspect of retail analytics and business decision-making today.

# 3. Conclusion

The project demonstrates the use of the **K-Means Clustering** algorithm for customer segmentation.

Through the elbow method, it was determined there were **5 clusters** identified, which provided valuable insight to businesses as they grouped customers based on purchasing behavior.

The resulting customer segments can be exploited by businesses to improve their marketing strategies as well as their customer relationship management (CRM).

# 4. Repository Content

```
SCT_ML_2/
│
├── HouseCustomerSegmentation.ipynb
├── Mall_Customers.csv
├── README.md
├── elbow_method.png
├── customer_segmentation_kmeans.png
├── correlation_heatmap.png
├── customer_count_per_cluster.png
└── customer_pairplot.png 
```

# 5. Author

**Name:** N S Aishwarya

**Internship:** SkillCraft Technology - Machine Learning Internship

**Task:** 02

# 6. Thank You

Thank you for taking the time to review this project.
