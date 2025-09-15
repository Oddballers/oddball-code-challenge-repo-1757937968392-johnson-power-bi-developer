# oddball-code-challenge-repo-1757937968392-johnson-power-bi-developer

# Coding Challenge

## Problem Description
Hi Mike! This challenge is for the Power BI Developer position. You will be tasked with creating a visual report and optimizing it using DAX and data modeling techniques while integrating with Azure.

## Requirements
1. Create an interactive Power BI dashboard using the provided data.
2. Develop a data model that supports the dashboard.
3. Write complex DAX formulas to calculate key metrics.
4. Optimize report performance to ensure it runs efficiently.

## Technical Specifications  
- Use Power BI Desktop to create the report.
- The dashboard should include visualizations such as bar charts, line graphs, and tables.
- Ensure the report connects to Azure SQL Database.
- Focus on best practices for data modeling and DAX calculations.

## Starter Files

### File 1: SalesData.csv
```csv
OrderID,ProductID,Quantity,UnitPrice,OrderDate,CustomerID
1,101,2,15.00,2023-01-01,C001
2,102,1,25.00,2023-01-02,C002
3,101,4,15.00,2023-01-02,C001
4,103,1,50.00,2023-01-03,C003
5,102,3,25.00,2023-01-03,C002
6,101,1,15.00,2023-01-04,C001
7,104,5,10.00,2023-01-05,C004
8,103,2,50.00,2023-01-06,C003
```

### File 2: CustomerData.csv  
```csv
CustomerID,CustomerName,Region
C001,John Doe,North
C002,Jane Smith,South
C003,Bob Johnson,East
C004,Alice Brown,West
```

### File 3: AzureConnection.txt (simulated configuration)
```plaintext
Server=tcp:yourserver.database.windows.net,1433;
Database=YourDatabase;
User ID=yourusername@yourserver;
Password=yourpassword;
Encrypt=true;
TrustServerCertificate=false;
Connection Timeout=30;
```

## Sample Data (if applicable)
The provided CSV files (SalesData.csv and CustomerData.csv) contain sample sales and customer data necessary for your Power BI report.

## Evaluation Criteria
- Correctness of DAX formulas and data relationships.
- Performance optimization of the report.
- Quality and interactivity of the dashboard visuals.
- Adherence to best practices in data modeling.

## Submission Instructions
Please submit your Power BI (.pbix) file containing the completed dashboard and any additional documentation in a ZIP file. Ensure that all DAX calculations are clearly commented.