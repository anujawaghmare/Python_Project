# Supply Chain Exploratory Data Analysis

## Project Overview
This project explores supply chain data to understand revenue, profit, delivery performance, supplier disruptions, and shipping costs. The analysis is performed in a Jupyter Notebook using Python.

## Business Questions
- How do revenue and profit change month by month?
- Which product categories and products generate the most revenue?
- Which regions perform best?
- What are the order cancellation and return patterns?
- How often are orders delivered on time?
- How do carriers compare on delivery performance and shipping cost?
- How does shipping distance relate to shipping cost?

## Tools and Libraries
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- openpyxl

## Dataset
The notebook expects an Excel workbook named `supply_chain_dataset.xlsx` with the following sheets: Orders, Products, Suppliers, Warehouses, Shipments, and Inventory. Place the workbook in the `data/` folder before running the notebook. The dataset is not included in this repository; use a dataset you are authorized to access and share.

## How to Run
1. Clone or download this repository.
2. Install dependencies with `pip install -r requirements.txt`.
3. Place `supply_chain_dataset.xlsx` in the `data/` folder.
4. Open `notebooks/Supply_chain_EDA.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the cells from top to bottom.

## Analysis Includes
- Monthly revenue, profit, and profit margin
- Revenue and profit by category and product
- Regional revenue comparison
- Cancellation, return, and supplier disruption analysis
- On-time delivery analysis by carrier, region, and warehouse
- Shipping cost compared with delivery distance

See the notebook for detailed charts, calculations, and findings.

## Project Structure
```text
supply-chain-eda/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── images/
│   └── charts/
└── notebooks/
    └── Supply_chain_EDA.ipynb
```

## Author
Data Analyst

## Charts

PNG exports of the charts saved in the notebook:

![Supply chain analysis chart 01](images/charts/chart-01.png)

![Supply chain analysis chart 02](images/charts/chart-02.png)

![Supply chain analysis chart 03](images/charts/chart-03.png)

![Supply chain analysis chart 04](images/charts/chart-04.png)

![Supply chain analysis chart 05](images/charts/chart-05.png)

![Supply chain analysis chart 06](images/charts/chart-06.png)

![Supply chain analysis chart 07](images/charts/chart-07.png)

![Supply chain analysis chart 08](images/charts/chart-08.png)

![Supply chain analysis chart 09](images/charts/chart-09.png)

![Supply chain analysis chart 10](images/charts/chart-10.png)

![Supply chain analysis chart 11](images/charts/chart-11.png)

![Supply chain analysis chart 12](images/charts/chart-12.png)

