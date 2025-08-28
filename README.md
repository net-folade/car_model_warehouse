# Car Models Data Warehouse  

A data warehousing project designed to demonstrate ETL processes and star schema modeling. 
The project uses a car_models dataset and is implemented with Python, SQLAlchemy, and MySQL (MAMP).  

## Features  
- ETL pipeline in Python using **pandas** and **pymysql**  
- Star schema with fact and dimension tables for car models data  
- Sample SQL queries for analytical reporting and business intelligence  
- Tableau dashboards for visualization  

## Setup  

### Prerequisites  
- Python 3.9+  
- MySQL (MAMP with port 3306)  
- Jupyter Notebook  

### Installation  
1. Clone the repository:  
   git clone https://github.com/<net-folade>/car-models-data-warehouse.git
   cd car-models-data-warehouse

2.	Install dependencies:
    pip install -r requirements.txt

3.	Import the SQL schema into MySQL/MAMP. A sample schema file is provided in the sql/ directory.

4.	Run the Jupyter Notebook to execute the ETL pipeline.