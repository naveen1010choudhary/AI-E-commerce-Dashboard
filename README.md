# AI-Powered E-commerce Sales Dashboard

This project is a comprehensive analysis of the Superstore dataset. The primary goal is to use data science and machine learning to derive actionable insights for an e-commerce business. The analysis includes customer segmentation to identify key customer groups and a forecasting model to predict future sales.

## Key Features

* **Data Cleaning & Preprocessing:** Loaded the Superstore dataset, handled missing values, and converted data types for analysis.
* **Exploratory Data Analysis (EDA):** Visualized sales trends, profit distribution, and relationships between different categories.
* **Customer Segmentation:**
    * Implemented **RFM (Recency, Frequency, Monetary)** analysis to quantify customer value.
    * Used **K-Means Clustering** to group customers into distinct segments (e.g., 'Best Customers', 'At-Risk Customers', 'New Customers').
* **Sales Forecasting:**
    * Aggregated sales data into a monthly time series.
    * Built a **Linear Regression** model to forecast sales for the next 12 months.
    * Visualized the predicted sales against the actual sales.

## Technologies Used

* **Python 3.x**
* **Jupyter Notebook**
* **Pandas:** For data manipulation and analysis.
* **NumPy:** For numerical operations.
* **Scikit-learn (sklearn):** For K-Means clustering and Linear Regression models.
* **Matplotlib & Seaborn:** For data visualization and plotting.

## Project Structure

```
AI-E-commerce-Dashboard/
├── data/
│   └── superstore.csv  (or your dataset file)
├── main.ipynb          (The main Jupyter Notebook with all code and analysis)
├── .gitignore          (Tells Git which files to ignore)
└── README.md           (This file)
```

## How to Run This Project

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/naveen1010choudhary/AI-E-commerce-Dashboard.git](https://github.com/naveen1010choudhary/AI-E-commerce-Dashboard.git)
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd AI-E-commerce-Dashboard
    ```

3.  **Install the required libraries:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn jupyterlab
    ```

4.  **Run the Jupyter Notebook:**
    ```bash
    jupyter notebook main.ipynb
    ```

## Key Visualizations & Results

The `main.ipynb` notebook contains all the final analyses and plots, including:

* **Customer Segments:** A scatter plot showing the different customer clusters based on their RFM scores.
* **Sales Forecast:** A time-series plot showing the historical sales data (training), the actual sales (testing), and the model's predictions.
* **Elbow Method Plot:** A graph used to determine the optimal number of clusters for the K-Means algorithm.
