# Steps to run the code

## Use Main.py code and run it

1. It would first print few statements about what all functionalities  got executed. Few of the points executed are,
    - Read Sales Data using the sales_data.txt file that is present in data golder
    - Parses Data to ensure | delimiter is removed and any commas in amount field is removed etc. 
    - It lists down all the Regions in sorted manner like East, North, South, West.
2. It then asks if user wants to filter the data with y n options. 
3. if User enters y, then it asks the user to input  filtering conditions for Region ('North" or "South" etc.), minimum amount and maximum amount one after the another. 
4. If user doesn't want to enter any filtering condition, then the user has an option to press Enter to skip that specific filtering condition
5. Based on the filtering conditions, the transaction details are shown for those criteria
6. It then validates the data and starts to analyze the sales data. It shows various analysis data like
     - Calculating total revenue across all transactions
     - Sales details at Region level (East, North, South, West)
     - What are the top 5 selling products
     - Detail customer Analysis (i.e. at customer ID level)
     - Sales trend on a daily basis
     - peak sales per day
     - 10 low performing products
7. It then fetches data from API and enriches the data
8. Post that it saves the data in enriched_sales_data.txt which is going to be in data folder
9. It then generates the report in sales_report.txt in output folder 
