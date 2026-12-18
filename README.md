# SQL-Module-End-Assignment
SQL Module End Assignment
-- Data Cleaning (Qn. 1)
    -- Impute mean  for the following columns, and round off to the nearest integer if 
    -- required: WarehouseToHome, HourSpendOnApp, OrderAmountHikeFromlastYear, DaySinceLastOrder. 
    
    select sum(warehousetohome is null) from customer_churn; -- total null value count was 251
    select sum(hourspendonapp is null) from customer_churn; -- total null value count was 255
	select sum(orderamounthikefromlastyear is null) from customer_churn; -- total null value count was 265
    select sum(DaySinceLastOrder is null) from customer_churn;  -- total null value count was 307
    
    select avg(warehousetohome) from customer_churn;
    set sql_safe_updates =0; 
    Update customer_churn set warehousetohome = round(15.6399) where warehousetohome is null;
    
    select avg(HourSpendOnApp) from customer_churn;
    Update customer_churn set HourSpendOnApp = round(2.9315) where HourSpendOnApp is null;
    
    select avg(OrderAmountHikeFromlastYear) from customer_churn;
    Update customer_churn set OrderAmountHikeFromlastYear = round(15.7079) where OrderAmountHikeFromlastYear is null;
    
    select avg(DaySinceLastOrder) from customer_churn;
    Update customer_churn set DaySinceLastOrder = round(4.5435) where DaySinceLastOrder is null;
    
    -- Data Cleaning (Qn. 2)
    -- Impute mode for the following columns: Tenure, CouponUsed, OrderCount. 
    select sum(Tenure is null) from customer_churn; -- 264
    select sum(CouponUsed is null) from customer_churn; -- 256
    select sum(OrderCount is null) from customer_churn; -- 258 
    
    SELECT Tenure FROM customer_churn WHERE Tenure IS NOT NULL 
    GROUP BY Tenure
    ORDER BY COUNT(*) DESC
    LIMIT 1;
    UPDATE customer_churn SET Tenure = 1 WHERE Tenure IS NULL;
    
	SELECT CouponUsed FROM customer_churn WHERE CouponUsed IS NOT NULL 
    GROUP BY CouponUsed
    ORDER BY COUNT(*) DESC
    LIMIT 1;
    UPDATE customer_churn SET CouponUsed = 1 WHERE CouponUsed IS NULL;
    
    SELECT OrderCount FROM customer_churn WHERE OrderCount IS NOT NULL 
    GROUP BY OrderCount
    ORDER BY COUNT(*) DESC
    LIMIT 1;
    UPDATE customer_churn SET OrderCount = 2 WHERE OrderCount IS NULL;
    
    -- Data Cleaning (Qn. 3)
    -- Handle outliers in the 'WarehouseToHome' column by deleting rows where the values are greater than 100
    DELETE FROM customer_churn WHERE WarehouseToHome > 100;
    
    -- Dealing with Inconsistencies: 
    UPDATE customer_churn SET
    PreferredLoginDevice = REPLACE(PreferredLoginDevice, 'Phone', 'Mobile Phone'),
    PreferedOrderCat = REPLACE(PreferedOrderCat, 'Mobile', 'Mobile Phone');
    
    UPDATE customer_churn
    SET PreferredPaymentMode = CASE
    WHEN PreferredPaymentMode = 'COD' THEN 'Cash on Delivery'
    WHEN PreferredPaymentMode = 'CC'  THEN 'Credit Card'
    ELSE PreferredPaymentMode
    END;
    
    -- Data Transformation: 
    -- Rename the column "PreferedOrderCat" to "PreferredOrderCat".
	alter table customer_churn rename column PreferedOrderCat to PreferredOrderCat;
    -- Rename the column "HourSpendOnApp" to "HoursSpentOnApp". 
    alter table customer_churn rename column HourSpendOnApp to HoursSpentOnApp;
    
    -- Create a new column named ‘ComplaintReceived’ with values "Yes" if the corresponding value in the ‘Complain’ is 1, and "No" otherwise.
    ALTER TABLE customer_churn ADD COLUMN ComplaintReceived VARCHAR(3);
	UPDATE customer_churn SET ComplaintReceived = CASE WHEN Complain = 1 THEN 'Yes' ELSE 'No' END;
    
    -- Create a new column named 'ChurnStatus'. Set its value to “Churned” if the corresponding value in the 'Churn' column is 1, else assign “Active”. 
    ALTER TABLE customer_churn ADD COLUMN ChurnStatus VARCHAR(10);
    UPDATE customer_churn SET ChurnStatus = CASE
    WHEN Churn = 1 THEN 'Churned'
    ELSE 'Active'
	END;
    
    -- Drop the columns "Churn" and "Complain" from the table. 
    alter table customer_churn drop column Churn, drop column Complain;
    
    -- Data Exploration and Analysis:
    -- Retrieve the count of churned and active customers from the dataset. 
    SELECT ChurnStatus, COUNT(CustomerID) AS CustomerCount FROM customer_churn GROUP BY ChurnStatus; -- churned - 948, Active - 4680 
    -- Display the average tenure and total cashback amount of customers who churned. 
    SELECT AVG(Tenure), SUM(CashbackAmount) FROM customer_churn WHERE ChurnStatus = 'Churned'; -- avg 3.1762 , sum 152030
    
    -- Determine the percentage of churned customers who complained.
    SELECT (SUM(CASE WHEN ComplaintReceived = 'Yes' THEN 1 ELSE 0 END) * 100.0) / COUNT(*) AS Percentage_of_ChurnedCustomers FROM customer_churn WHERE ChurnStatus = 'Churned';
    
    -- Identify the city tier with the highest number of churned customers whose preferred order category is Laptop & Accessory. 
    SELECT CityTier FROM customer_churn WHERE ChurnStatus = 'Churned' AND PreferredOrderCat = 'Laptop & Accessory' GROUP BY CityTier ORDER BY COUNT(CustomerID) DESC LIMIT 1; -- citytier = 3
    
    -- Identify the most preferred payment mode among active customers. 
    SELECT PreferredPaymentMode FROM customer_churn WHERE ChurnStatus = 'Active' GROUP BY PreferredPaymentMode ORDER BY COUNT(*) DESC LIMIT 1;  -- debit card
    
    -- Calculate the total order amount hike from last year for customers who are single and prefer mobile phones for ordering. 
    SELECT SUM(OrderAmountHikeFromlastYear) FROM customer_churn WHERE  MaritalStatus = 'Single' AND PreferredLoginDevice = 'Mobile Phone'; -- 6557
    
    -- Find the average number of devices registered among customers who used UPI as their preferred payment mode. 
    SELECT AVG(NumberOfDeviceRegistered) FROM customer_churn WHERE PreferredPaymentMode = 'UPI';  -- 3.7174 
    
    -- Determine the city tier with the highest number of customers. 
    SELECT CityTier FROM customer_churn GROUP BY  CityTier ORDER BY COUNT(CustomerID) DESC LIMIT 1; -- citytier 1
    
    --  Identify the gender that utilized the highest number of coupons. 
    SELECT Gender FROM customer_churn GROUP BY Gender ORDER BY SUM(CouponUsed) DESC LIMIT 1;  -- male
    
    -- List the number of customers and the maximum hours spent on the app in each preferred order category. 
    SELECT PreferredOrderCat, COUNT(CustomerID) AS NumberOfCustomers, MAX(HoursSpentOnApp) AS MaxHoursSpentOnApp FROM customer_churn GROUP BY PreferredOrderCat;
    
    -- Calculate the total order count for customers who prefer using credit cards and have the maximum satisfaction score. 
    SELECT SUM(OrderCount) FROM customer_churn WHERE PreferredPaymentMode = 'Credit Card' AND SatisfactionScore = (SELECT MAX(SatisfactionScore) FROM customer_churn); -- 1122
    
    -- What is the average satisfaction score of customers who have complained?
    SELECT AVG(SatisfactionScore) FROM customer_churn WHERE ComplaintReceived = 'Yes';  -- 2.9988
    
    -- List the preferred order category among customers who used more than 5 coupons. 
    SELECT PreferredOrderCat FROM customer_churn WHERE CouponUsed > 5;
    
    -- List the top 3 preferred order categories with the highest average cashback amount. 
    SELECT PreferredOrderCat, AVG(CashbackAmount) AS AverageCashback FROM customer_churn GROUP BY PreferredOrderCat ORDER BY AverageCashback DESC LIMIT 3;
    
    -- Find the preferred payment modes of customers whose average tenure is 10 months and have placed more than 500 orders. 
    SELECT PreferredPaymentMode FROM customer_churn WHERE Tenure = 10 AND OrderCount > 500; -- 0
    
    -- Categorize customers based on their distance from the warehouse to home such as 'Very Close Distance' for distances <=5km, 'Close Distance' for <=10km, 
    -- 'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the churn status breakdown for each distance category.
    SELECT
	CASE
		WHEN WarehouseToHome <= 5
		THEN 'Very Close Distance'
		WHEN WarehouseToHome <= 10
		THEN 'Close Distance'
		WHEN WarehouseToHome <= 15
		THEN 'Moderate Distance'
		ELSE 'Far Distance'
		END AS DistanceCategory, ChurnStatus, COUNT(CustomerID) AS NumberOfCustomers
		FROM customer_churn GROUP BY DistanceCategory, ChurnStatus ORDER BY DistanceCategory, ChurnStatus;
        
        
	-- List the customer’s order details who are married, live in City Tier-1, and their order counts are more than the average number of orders placed by all customers. 
		SELECT *
		FROM customer_churn
		WHERE
		MaritalStatus = 'Married' AND CityTier = 1 AND OrderCount > (
		SELECT
		AVG(OrderCount)
		FROM customer_churn
		);
  
  --  Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the following data: 
		CREATE TABLE customer_returns (
			ReturnID INT PRIMARY KEY,
			CustomerID INT,
			ReturnDate DATE,
			RefundAmount INT
		);
		
        INSERT INTO ecomm.customer_returns (ReturnID, CustomerID, ReturnDate, RefundAmount) VALUES
		(1001, 50022, '2023-01-01', 2130),
		(1002, 50316, '2023-01-23', 2000),
		(1003, 51099, '2023-02-14', 2290),
		(1004, 52321, '2023-03-08', 2510),
		(1005, 52928, '2023-03-20', 3000),
		(1006, 53749, '2023-04-17', 1740),
		(1007, 54206, '2023-04-21', 3250),
		(1008, 54838, '2023-04-30', 1990);
        
        -- Display the return details along with the customer details of those who have churned and have made complaints. 
		SELECT   cc.*,   cr.* FROM customer_churn AS cc JOIN customer_returns AS cr ON cc.CustomerID = cr.CustomerID WHERE
		cc.ChurnStatus = 'Churned' AND cc.ComplaintReceived = 'Yes';
