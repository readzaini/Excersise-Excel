# Pivot Table

## Exercise

### 1. Create Frequency Distribution Report. "Count of Phones Purchased Report & % Phones Purchased" Report.
Step to solve this:

1. Convert it to table ctrl + T, set cursor to header and then ctrl + shift + arrow down to block range of value and then press CTRL + t
2. Naming table as "tbPhonesPurchased"
3. Go to Insert - pivot table to make cross tabulation table
4. make a pivot table based tblPhonePurchased and  the location in existing workbook


![alt text](./images/pivotTbl_1.gif)


The most purchased is Samsung Galaxy and the less purchased phones is pixel


### 2. From the web site sales data set, create a PivotTable and Pivot Chart to show the number of transactions by hour.

The pivot chart should be
- using bar chart horizontal
- Number of transaction in 2015
- each bar has different color
- use small gap width

Step :
1. CTRL + Shift + arrow to block the value
2. CTRL + T to convert to table and them give the name of table
3. And make pivot table Insert - pivot table
4. drag and drop to each field in pivot
5. Using group to accesing hour and year variable from date series
6. make a chart go to insert - chart -  choose bar chart horizontal

![](./images/pivotTbl_2.gif)

Based on the result, most of transaction happen in 10 am and 12 PM (midday- late morning)

### 3. Create Dashboard to monitor month sales and sales rep COGS by Region.

Requirement :
- Naming each pivottable
- add Slicer by region column
- connect two pivot table to slicer
- make a dasboard (use rectangle)

Answer :

1. Formatting the dashboard first

![alt text](./images/pivotTbl_3_format.gif)


2. Make a Pivot Table (Monthly Sales vs sum of product)

![alt text](./images/pivotTbl_3_pivo1.gif)

3. Make a Pivot table (Sales Rep vs OCGS)

![alt text](./images/pivotTbl_3_pV2.gif)

4. Make A slicer (region column) and connected it to both pivot tables

![alt text](./images/pivotTbl_3_slicer.gif)


### 4. Make a pivot to report contribution sales rep using value of sales from each customer, also show as % Parent Total

![alt text](./images/pivotTbl_4.gif)

Answer
1. Chin (a Salesman) domination in 3/4 customer, following troung with 2/3 customer based on how much sales that they get from customer




 