# IBM API Studio - Generate Testcases

[Return to main lab section](../index.md#lab-section)

## 1. Introduction
IBM API Studio supports the creation and execution of structured test cases to validate API endpoints against defined functional requirements. These tests help verify response accuracy, error handling, and expected behavior across different inputs and scenarios, ensuring API consistency, quality, and long-term reliability. <br>


## 2. Prerequisite

**!!! Attention !!!** <br>
Please complete **Lab2: [Create and Secure an API with DataPower Nano Gateway](../Create-Secure-Publish-DPNGW/ReadMe.md)** before attempting this lab. <br>

## 3. Create Test 

Open the **customer-database-ngw** API that you created in lab2. 

![alt text](image.png)

Click on the (+) sign to create Testcase. <br>
![alt text](image-1.png)

![alt text](image-2.png)

Provide Test name, API to test as above. <br>
Test name: Test-1 <br>
API to test: customer-database-ngw <br>

Click **<\Create\>**.

Notice that Test, Environment, and Assertions are genreated automatically. <br>

![alt text](image-3.png)


## 4. Customize Test

In this step, let's customize the Requests so that POST /customers, GET /customers/$(customerid), and DELETE /customers/${customerId} can run in the right order. <br>

### 4.1 Update POST /customers

Scroll down to the Requests, and click on **POST /customers** Request. <br>

![alt text](image-4.png)

Click on **Variables** tab, then add two variables as below. <br>
![alt text](image-5.png)

Scroll to the top, then click on **Test1** to go back to the Requests. <br>
![alt text](image-6.png)


### 4.1 Update GET /customers/0
Click on **GET /Customers/0** request. <br>
![alt text](image-7.png)

Change request path, update 0 to **${customerId}**. <br>
![alt text](image-8.png)

Click on the **Header** tab, then add Key **X-Prev-Status** and value to **${post_status}**. <br>
![alt text](image-9.png)

Click on **Variables** tab, and add **get_customer_status** field, and value to **resposeStatus**. <br>

![alt text](image-10.png)

Scroll to the top, then click on **Test1** to go back to the Requests. <br>

### 4.1 Update DELETE /customers/0

Click on **DELETE /customers/0** request. <br>
![alt text](image-11.png)

Click on the **Header** tab, then add Key **X-Prev-Status** and value to **${get_customer_status}**. <br>

![alt text](image-12.png)


Scroll to the top, then click on **Test1** to go back to the Requests. <br>

### 4.1 Disable PUT /customers/string

![alt text](image-13.png)


## 5. Run Test 

Click **\<Run test\>** <br>

![alt text](image-14.png)

Click **\<View test results\>** <br>

![alt text](image-15.png)

Check **Test results**. <br>

![alt text](image-16.png)


### 5.1 POST /customers

Click on Response tab. <br>

![alt text](image-17.png)

Notice that the test is successful. <br>

### 5.2 GET /customers/${customerId}

Click on the Request dropdown and select GET /customers/${customerId} operation, then check Response. <br>
![alt text](image-18.png)

Notice that the test is successful. <br>


### 5.2 DELETE /customers/${customerId}

Click on the Request dropdown and select DELETE operation, then check Response. <br>
![alt text](image-19.png)

Notice that the test is successful. <br>

## 6. Summary

Congratulations! You now know how to create Testcases inside IBM API Connect Studio. <br>

[Return to main lab section](../index.md#lab-section)
