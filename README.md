[Excel Assignment 1 - Data Exploration.xlsx](https://github.com/user-attachments/files/35578385/Excel.Assignment.1.-.Data.Exploration.xlsx)
# Assignment-1---Data-Exploration

In this assignment I have explored a product dataset using Excel and performed basic Excel functions, applied
conditional, logical and text functions to get the results for the questions provided.

The workbook used for Data Exploration has mainly 2 sheets
1. Instructions : This sheet includes the assignment questions
2. Dataset : Product details with columns Product ID, Product Name, Brand Name, Price($), Quantity and Category

The Basic Functions used to Explore the Dataset in this assignment are :
1. SUM() = SUM function is used to calculate the total price of all the products in the dataset
   =SUM(number1,[number2],..)

2. COUNTA() = COUNTA function is used to count the total number of products in the dataset
   =COUNTA(value1,[value2],..)

3. AVERAGE() = AVERAGE function is used to calculate the average price of the products
   =AVERAGE(number1,[number2],..)

4. MIN() = MIN function is used to find the minimum price among all the products in the dataset
   =MIN(number1,[number2],..)

5. MAX() = MAX function is used to find the maximum price among all the products in the dataset
   =MAX(number1,[number2],..)

6. IF() = Using IF function, created a new column named Price Range and categorized the products with a price range of
          greater than or equal to $500 as High Price and the remaining as Standard price
   =IF(logical_test,[value_if_true],[value_if_false])

7. SUMIF() = SUMIF function is used calculate the total price of products in the "Electronics" Category.
   =SUMIF(range,criteria,[sum_range])

8. COUNTIF() = COUNTIF function is used to count the number of products with a price less than $100
   =COUNTIF(range,criteria)

9.  LEFT() – Extracted the first two characters to create the Day column.
    =LEFT(text,[num_chars])

11. RIGHT() – Extracted the last two characters to create the Country Code column.
    =RIGHT(text,[num_chars])

13. MID() – Extracted the fourth to sixth characters to create the Month column.
    =MID(text,start_num,num_chars)


   RESULTS OF THE DATA EXPLORATION 
   ------------------------------------

1. Total price of the products	        : 10100
2. Number of products in the list	      : 34
3. AVERAGE price of the products	      : 297.0588235
4. MINIMUM price among all the products	: 30
5. MAXIMUM price among all the products	: 1000
6. SUMIF	                              : 8050
7. COUNTIF                              :	11
