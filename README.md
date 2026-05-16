# You Can't Judge a Book by Its Price Tag 📚💸
*A Comparative Machine Learning Analysis of Pricing and Quality in Online Retail*

## 📌 Overview
This project investigates a common consumer hypothesis: **Does a higher retail price indicate a higher quality product?** Built as a comprehensive semester project for an Artificial Intelligence university module, this repository contains an end-to-end data science pipeline. It starts by building a custom dataset from scratch via web scraping, cleans and prepares the data, and passes it through both supervised and unsupervised machine learning algorithms to uncover mathematical relationships between a book's price and its consumer star rating.

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3.x
* **Environment:** Jupyter Notebook
* **Data Collection:** `requests`, `BeautifulSoup4` (Web Scraping)
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn` (Regression, Classification, Clustering, Neural Networks)

## 🚀 Core Features & Methodology

### 1. Data Collection (Web Scraping)
* Scraped **200 rows** of structured data across 10 pages from a public retail sandbox (`books.toscrape.com`).
* Extracted 6 distinct features: Title, Price, Star Rating, Stock Status, Book URL, and Image URL.

### 2. Data Preparation & EDA
* Cleaned raw text strings into usable numeric formats (e.g., converting "£51.77" to `51.77` and "Three" to `3`).
* Handled missing values and removed duplicates.
* Split data into **80% Training** and **20% Testing** sets.
* Generated Exploratory Data Analysis (EDA) visualizations, including price distribution histograms and rating count bar charts.

### 3. Predictive Modeling (Machine Learning)
* **Linear Regression:** Built to predict Star Rating based on Price.
* **Classification (Logistic Regression):** Grouped ratings into "High" (4-5 stars) and "Low" (1-3 stars) and trained a classifier to predict categories based on price, generating a confusion matrix to evaluate precision.
* **K-Means Clustering:** Deployed unsupervised learning (k=3) to segment the dataset into natural price-bracket clusters.
* **Neural Network (Multi-Layer Perceptron):** Trained a 2-hidden-layer neural network for the same classification task, plotting the loss curve over epochs to visualize the learning process.

## 📊 Key Findings & The "Plot Twist"
The most significant finding of this project was the mathematical proof that **price has zero correlation to a book's rating** in this dataset. The linear regression model produced a near-horizontal line of best fit.

Because the data was inherently random noise without a hidden pattern, it perfectly demonstrated the limits of algorithmic complexity:
* The simple **Logistic Regression** model scored a **68% accuracy** by recognizing the statistical majority and simply guessing "Low" for every book.
* The advanced **Neural Network** scored a worse **57% accuracy** because it overcomplicated the problem, trying to find non-existent mathematical patterns rather than relying on the statistical majority. 
* **Conclusion:** More complex code does not equate to better predictive power if the underlying data lacks correlation.git