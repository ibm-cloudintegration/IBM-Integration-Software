# IBM API Connect v12 - DataPower Nano Gateway lab

## Create, Secure, Publish, Subscribe, and Test API 

[Return to main APIC lab page](../ReadMe.md#lab-abstracts)

---

# Table of Contents
- [1. Introduction](#introduction)
- [2. IBM App Connect - Deploying the backend REST Service](#deploy)
- [3. Import an API into the Developer Workspace](#import_api)
	* [3a. Create project](#create-project)
	* [3b. Create API ](#add-api)
	* [3c. Configure Security](#config-api-security)
	* [3d. Configure DataPower Nano Gateway Policy](#config-api-gateway-policy)
- [4. Publish API](#publish-api)
- [5. API Connect Developer Portal<](#devportal)
	* [5a. Subscribe API](#devportal-subscribe)
- [6. Test the API](#test-api)
- [7. Summary](#summary)

---

# 1. Introduction <a name="introduction"></a>

In this lab, you will get a chance to use the IBM API Connect (APIC) Studio and its intuitive interface to import and edit an API using the OpenAPI definition (YAML) of an existing Customer Database RESTful web service.

In this tutorial, you will explore the following key capabilities:

-   Creating an API by importing an OpenAPI definition for an existing backend REST service

-   Configuring ClientID/Secret Security, endpoints, CORS, and proxy to invoke an endpoint

-   Publish API to **IBM DataPower NANO Gateway** and to Developer Portal

-   Testing a REST API in the Developer Portal

<br>

![alt text](./images/component-diagram.png)


**What is IBM DataPower Nano Gateway?**<br>
IBM DataPower Nano Gateway is a lightweight, containerized API gateway built on the IBM DataPower technology foundation. <br>

**What It Is:** 
A minimal-footprint API gateway designed for edge deployments, microservices environments, and resource-constrained infrastructure — as opposed to the full IBM DataPower Gateway which runs on dedicated hardware or full VMs.

![alt text](images/image-44.png)
![alt text](images/image-45.png)
![alt text](images/image-46.png)
![alt text](images/image-47.png)

<br>

# 2. IBM App Connect - Deploying the backend REST Service <a name="deploy"></a>

First, you will deploy a Customer Database REST service and then you will download the OpenAPI file for the Customer Database REST service that you deployed.

1. In a browser, enter the URL for the Platform Navigator URL that is provided by your instructor.


1. Filter instances by the student(number). You will see your instances.(br)

1. Navigate to the **App Connect Dashboard**.
![alt text](./images/image-1.png)

1. Click on the **Dashboard** icon in the left navigation.
![alt text](./images/image-10.png)

1. For this lab, we already have the REST service built and available as a **bar** file. You can download the **CustomerDatabaseV3.bar** file for the service [<u>**here**</u>](./resources/CustomerDatabaseV3.bar).

1. Click on **Deploy integrations**.
![alt text](./images/image-11.png)


1. Click **Quick start integration** and click **Next**.
![alt text](./images/image-12.png)


1. Drag and drop the BAR file that you just downloaded or click to upload.  Once you have dragged and dropped or uploaded, you will see the bar file listed under **to be imported**.  Click **Next**.
![alt text](./images/image-13.png)

1. Click **Next**.
![alt text](./images/image-14.png)

1. Give the Integration Server a **Name** (e.g., student(n)-customerdb) and click **Create**. Replace (n) with your student number, for example student1-customerdb. <br>
![alt text](./images/image-15.png)

1. This will take you back to the Runtimes Dashboard where you will see your new server. It will likely be showing Pending while it is starting up the pod.

	**Note:** It may take a several minutes to start up. You can refresh the page. Once it is up and running it will show the following:

	Click on the newly created Runtime.
![alt text](./images/image-16.png)


1. Confirm that the **Overview** tab is selected and click **Download OpenAPI Document As JSON (or) Download OpenAPI Document As YAML**. Either format can be used to import in API Connect.<br>
![alt text](./images/image-17.png)


<br><br>

# 3. IBM Api Connect - Import backend REST API <a name="import_api"></a>

You will be importing the backend REST API definition into IBM API Connect Studio, then you will configure the API to enable Security, and finally publish the API to community. <br>

1. Navigate to the API Connect instance.

	From the IBM Cloud Pak for Integration Platform Navigator, navigate to apim-demo an IBM API Connect capability. <br>

	Click on apim-demo instance. <br>
![alt text](images/image-2.png)

1. If this is your first time logging in, the login page is presented. Click **Cloud Pak User Registry**.
![alt text](images/image-3.png)

1. Confirm that you are in the provider organization for your username (upper right).
![alt text](images/image-4.png)

1. We are now able to begin to create APIs and Products.  Click **API Studio**
![alt text](images/image-5.png)


## 3a. Create Project <a name="create-project"></a>

1. Click **Create**.
![alt text](images/image-6.png)

1. Clicn **Project** tile. <br>
	![alt text](images/image-6a.png)

1. Enter, <br>
Project Name: **customer-database-agw**, where ngw stands for the Nano Gateway. <br>
Description: **Customer Database for DataPower Nano Gateway** (optional) <br>

	![alt text](images/image-6b.png)

	Click **\<Create\>**. <br>

	![alt text](images/image-6c.png)


<br>

## 3b. Create API <a name="add-api"></a>


1.	Click **API**. <br>

	![alt text](images/image-6d.png)

	Click **REST**. <br>
	![alt text](images/image-6i.png)

	Click "Choose from file". <br>

	
	Click on "drag and drop" 

	Select Customer_Database-1.0.0.yaml <br>
	![alt text](./images/image-6f.png)

	Fill in the values as below. <br>

	![alt text](./images/image-6e.png)
	
	Clicn **\<Next\>** <br>

	Select gateway as **"DataPower API Gateway"**, <br>
	Policy Sequence Name: **customer-database-agw-policy** <br>

	![alt text](images/image-6h.png)

	Clicn **\<Create\>** <br>

	Your backend REST API has been imported successfully. <br>
	
	![alt text](./images/image-6g.png)



## 3c. Configure Security<a name="config-api-security"></a>

1. Click the Components section

	![alt text](images/image-9a.png)

1. Scroll down to **Security Scheme** section, and Click **\<Add security scheme\>**. <br>

	![alt text](images/image-9b.png)

1. Add "X-IBM-Client-Id". <br>
	![alt text](images/image-9c.png)

1.	Similarly, add "X-IBM-Client-Secret". <br>
	![alt text](images/image-9d.png)

	![alt text](images/image-9e.png)

1. Now scroll to the top then click "Security" section. <br>
	![alt text](images/image-9f.png)


1. Click on <\Add Security Schema\>. <br>
	![alt text](images/image-9g.png)

1. First, select both apikeys, then click on <\Create AND group (2 selected)\> button. <br>
![alt text](images/image-9h.png)

1. Now, click <\Add\>. <br>
	![alt text](images/image-9i.png)

	![alt text](images/image-9j.png)

<br>



## 3d. Configure DataPower API Gateway Policy<a name="config-api-gateway-policy"></a>

1. Click the policy under 
![alt text](./images/image-7a.png)

1. Click on "Invoke" policy, and make sure the URL is populated and it starts with double quotes. <br>
![alt text](./images/image-7b.png)


1. Make sure **& $relativeUrl('request')** is at end of the backend URL. <br>
![alt text](./images/image-7c.png)

<br>



# 4. Publish API<a name="publish-api"></a>

Here, you will publish the API to IBM DataPower Nano Gateway and Developer Portal community for consuming the API. <br>

1. Click on "Publish" 
![alt text](./images/image-18.png)

	![alt text](./images/image-19.png)

	![alt text](./images/image-20.png)

1. Click on Catalog button.  <br>
![alt text](./images/image-21.png)


	Don't worry if that little window disappears quickly, you should be able to access the Catalog through Home (or) Manage icons in the left. <br>

	![alt text](images/image-21a.png)

	Navigate to the Portal Section under Catalog Settings, then click on the Portal URL. <br>
	![alt text](./images/image-22.png)


<br>


# 5. API Connect Developer Portal<a name="devportal"></a>

1. Welcome to developer portal
![alt text](./images/image-23.png)

1. Click on \<Sign up\> button. <br>
![alt text](./images/image-24.png)
![alt text](./images/image-25.png)

1. Login as student(n) now. <br>
![alt text](./images/image-26.png)


1. This is the Developer Portal Welcome page. <br>
![alt text](./images/image-27.png)

1. Click on "API Products". <br>
![alt text](./images/image-28.png)


1. You should see customer-database-ngw API that was published earlier, then Click on the API. <br>
![alt text](./images/image-29.png)


## 5a. Subscribe API <a name="devportal-subscribe"></a>

1. Subscribe the API, Click \<Subscribe\>
![alt text](./images/image-30.png)

1. Click "Create new subscription", then click \<Request\>. <br>
![alt text](./images/image-31.png)

1. Enter demo-app-2, then click \<Save\>
![alt text](./images/image-32.png)


1. Click \<Save\> <br>
![alt text](./images/image-33.png)

	See demo-app-2
	![alt text](./images/image-33a.png)

1. Click on the demo-app-2. You should see that your subscription is successful, and acknowledged by the DataPower Nano Gateway. <br>

	You should also see ClientID, and ClientSecret being generated. <br>
![alt text](./images/image-34.png)

	**SAVE the ClientID, and ClientSecret to a NOTEPAD or TEXTPAD.** You will need them when testing the API. <br> 


<br> <br>


# 6. Test the API <a name="test-api"></a>


1. Click on "API Products".
![alt text](./images/image-35.png)

1. Click on the API Product customer-database-ngw-product, then click on the API.
![alt text](./images/image-37.png)

1. Expand "API Resources".
![alt text](./images/image-38.png)

1. Navigate to GET under /customers operation, then click on \<Try\>. <br>
![alt text](./images/image-39.png)

1. Click Headers tab to populate our ClientId, and Secret. <br>
![alt text](./images/image-40.png)

1. The ClientID should be populated automatically, you need to populate X-IBM-Client-Secret and its value that saved into the Notepad. <br>
Click \<Add New\>, and add X-IBM-Client-Secret. <br>
![alt text](./images/image-40a.png)

1. Click **<\Send\>**. <br>
![alt text](./images/image-41.png)


1. If successful, you should get "200 OK" Result.
![alt text](./images/image-42.png)

1. A DataPower Nano Gateway Runtime pod should be started. Switch to OpenShift Console, workloads -> pods -> under project cp4i-apic. <br>

	You should see a pod like this. <br>
	![alt text](./images/image-42a.png)

<br><br>


# 6.Summary <a name="summary"></a>

Congratulations, you have completed the **Create, Secure, publish, subscribe, and tested your API**. Throughout the lab, you learned how to:

-   Create an API by importing an OpenAPI definition for an existing REST service

-   Configure ClientID/Secret Security, endpoints, and proxy to invoke endpoint

-   Publish an API to IBM DataPower Nano Gateway, and to a Developer Portal to socialize the API for developers to consume the API.

-   Test a REST API in the Developer Portal, and witnessed that the Nano Gateway was created on the fly while the API is active. <br>

[Return to main APIC lab page](../ReadMe.md#lab-abstracts)
