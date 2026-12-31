# IBM API Studio - Generate Testcases

[Return to main lab section](../ReadMe.md)

---

# Table of Contents
- [1. Introduction](#introduction)
- [2. Prerequisite](#prereq)
- [3. Create Test](#create-test)
- [4. Customize Test](#customize-test)
	* [4a. Update POST /customers](#update-post-customers)
	* [4b. Update GET /customers/0](#update-get-customers)
	* [4c. Update DELETE /customers](#update-delete-customers)
	* [4d. Disable PUT /customers/string](#update-put-customers)        
- [5. Run Test](#run-test)
	* [5a. View Test Results](#test-results)
	* [5b. POST /customers Test Results](#test-results-post)
	* [5c. GET /customers/${customerId}](#test-results-get)
	* [5d. DELETE /customers/${customerId}](#test-results-delete)
- [6. Summary](#summary)

---

## 1. Introduction <a name="introduction"></a>
IBM API Studio supports the creation and execution of structured test cases to validate API endpoints against defined functional requirements. These tests help verify response accuracy, error handling, and expected behavior across different inputs and scenarios, ensuring API consistency, quality, and long-term reliability. <br>


## 2. Prerequisite <a name="prereq"></a>

**!!! Attention !!!** <br>
Please complete **Lab2: [Create and Secure an API with DataPower Nano Gateway](../Create-Secure-Publish-DPNGW/ReadMe.md)** before attempting this lab. <br>

## 3. Create Test <a name="create-test"></a>

Open the **customer-database-ngw** API that you created in lab2. 

![alt text](images/image.png)

Click on the (+) sign to create Testcase. <br>
![alt text](images/image-1.png)

![alt text](images/image-2.png)

Provide Test name, API to test as above. <br>
**Test name:** Test-1 <br>
**API to test:** customer-database-ngw <br>

Click **\<Create\>**.

Notice that Test, Environment, and Assertions are genreated automatically. <br>

![alt text](images/image-3.png)


## 4. Customize Test <a name="customize-test"></a>

In this step, let's customize the Requests so that POST /customers, GET /customers/$(customerid), and DELETE /customers/${customerId} can run in the right order. <br>

### 4a. Update POST /customers <a name="update-post-customers"></a>

Scroll down to the Requests, and click on **POST /customers** Request. <br>

![alt text](images/image-4.png)

Click on **Variables** tab, then add two variables as below. <br>
![alt text](images/image-5.png)

Scroll to the top, then click on **Test1** to go back to the Requests. <br>
![alt text](images/image-6.png)


### 4b. Update GET /customers/0 <a name="update-get-customers"></a>
Click on **GET /Customers/0** request. <br>
![alt text](images/image-7.png)

Change request path, update 0 to **${customerId}**. <br>
![alt text](images/image-8.png)

Click on the **Header** tab, then add Key **X-Prev-Status** and value to **${post_status}**. <br>
![alt text](images/image-9.png)

Click on **Variables** tab, and add **get_customer_status** field, and value to **resposeStatus**. <br>

![alt text](images/image-10.png)

Scroll to the top, then click on **Test1** to go back to the Requests. <br>

### 4c. Update DELETE /customers/0 <a name="update-delete-customers"></a>

Click on **DELETE /customers/0** request. <br>
![alt text](images/image-11.png)

Click on the **Header** tab, then add Key **X-Prev-Status** and value to **${get_customer_status}**. <br>

![alt text](images/image-12.png)


Scroll to the top, then click on **Test1** to go back to the Requests. <br>

### 4d. Disable PUT /customers/string <a name="update-put-customers"></a>

![alt text](images/image-13.png)


## 5. Run Test  <a name="run-test"></a>

Click **\<Run test\>** <br>

![alt text](images/image-14.png)

### 5a. View Test Results <a name="test-results"></a>
Click **\<View test results\>** <br>

![alt text](images/image-15.png)

Check **Test results**. <br>

![alt text](images/image-16.png)


### 5b. POST /customers <a name="test-results-post"></a>

Click on Response tab. <br>

![alt text](images/image-17.png)

Notice that the test is successful. <br>

### 5c. GET /customers/${customerId} <a name="test-results-get"></a>

Click on the Request dropdown and select GET /customers/${customerId} operation, then check Response. <br>
![alt text](images/image-18.png)

Notice that the test is successful. <br>


### 5d. DELETE /customers/${customerId} <a name="test-results-delete"></a>

Click on the Request dropdown and select DELETE operation, then check Response. <br>
![alt text](images/image-19.png)

Notice that the test is successful. <br>

## 6. Summary <a name="summary"></a>

Congratulations! You now know how to create Testcases inside IBM API Connect Studio. <br>

[Return to main lab section](../ReadMe.md)
