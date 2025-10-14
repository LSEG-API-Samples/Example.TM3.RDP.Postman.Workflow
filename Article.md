# A Step By Step Client File Store (CFS) File API using Postman
- version: 1.0.0
- Last update: October 2025
- Environment: Postman

# Overview

The Client File Store (CFS) is a capability of [Delivery Platform](https://developers.lseg.com/en/api-catalog/refinitiv-data-platform/refinitiv-data-platform-apis) (aka Data Platform or RDP - formerly known as Refinitiv Data Platform) that provides authorization and enables access to content files stored in publisher repositories. LSEG provides various content file domains (aka *bucket*) for consumers such as CFS ESG data, Green Revenue data, Symbology data, Tick History, Starmine, Municipal Market Monitor (TM3) much more. 

A consumer can get a bulk file via a series of HTTP RESTful RDP and CFS APIs calls. The "Workflow" of these APIs calls might be to hard for some users who used to familiar with the legacy SFTP connection. That is why I am creating this article to demonstrate a workflow using [Postman](https://www.postman.com/) as a simple tool to guide you to get your file.

This article is a simplify version of my previous article, [A Step-By-Step Workflow Guide for RDP Client File Store (CFS) API](https://developers.lseg.com/en/article-catalog/article/a-step-by-step-workflow-guide-for-rdp-client-file-store--cfs--ap) which got a lot of feedback that it is too complex for non-technical people.

**For the Municipal Market Monitor (TM3) file users**: There is another article aims for your TM3 bulk file available on the [A Step By Step Guide for Getting Municipal Market Monitor (TM3) Bulk File Using C#](https://developers.lseg.com/en/article-catalog/article/a-step-by-step-guide-for-tm3-bulk-file-csharp) article. I highly recommend you check it.

## Important Note

*I am demonstrating with the Municipal Market Monitor (TM3) bulk file (**bucket=bulk-Custom**)*. However, you can change a bucket name to other supported bucket name (bulk-ESG, bulk-GreenRevenue,bulk-Symbology,bulk-FMRD, etc.). The workflow are the same.

The actual Bulk files are hosted on the Cloud (currently supports only [Amazon S3](https://aws.amazon.com/s3)). 

Please note that this Postman collection is intended for demonstration purposes only and is **not optimized for production use**.

## Introduction to Postman

[Postman](https://www.postman.com/) application is a universal remote for talking to APIs and websites. Postman provides a clear, visual way to interact (run, test, and manage) with APIs request-response messages without needing to write a code for you. It helps teams organize requests, verify that systems work correctly, and share workflows easily.

![alt text](images/postman_intro.png "postman intro")

## Introduction to TM3 Bulk File

The Municipal Market Monitor (TM3) is a product providing US Municipal Bond information to clients. All the municipal market information collected from across the globe is consolidated and displayed in TM3 website.

To enhance scalability and leverage modern capabilities, TM3 is migrating its components to the Client File Store (CFS) within the [Delivery Platform](https://developers.lseg.com/en/api-catalog/refinitiv-data-platform/refinitiv-data-platform-apis) (aka Data Platform or RDP) on the cloud.

## What You Need

Now we come to the prerequisite of getting the TM3 bulk file via the CFS API.

1. RDP Machine ID , Password, and App Key credential.
2. Access to RDP CFS API and your file.
3. Your bucket name package ID (If you are TM3 users, your bucket name is **bulk-Custom**).
4. [Postman application](https://www.postman.com/downloads/).

Please contact your LSEG's representative or Account Manager to help you to access to RDP CFS API. 

## Overview of the TM3 CFS API Workflow

My next point is an overview of the workflow. An application's workflow can be summarized to the following steps:

1. **Log in to the RDP Authentication Service**

    Require: Machine ID, Password, App Key
    Retrieves: *access token*, *refresh token*, and *expires_in*.

2. **Query the File-Set**  

    Require: 

    - *access token* in HTTP Authentication header
    - *bucketname* = Your bucket name (**bulk-Custom** for TM3 data)  
    - *package_id* = Your package ID (ask your LSEG contact)  
    - *modifiedSince* = Only show files updated after this date  
    - *pageSize* = How many results to show (max 100)
    
    Retrieves:

    - Array in of Files information in JSON messages. The **File-Set** is in each **files** array of each message. 
    - Handles *@nextLink* for pagination (if the results are more than 100 entries).
        
3. **Get the actual File URLfrom the Cloud**  

    Require
        
    - *access token* in HTTP Authentication header
    - *File-Set* = selected File-Set from Step 2

4. **Download the file from the Actual URL**  

    Download the Bulk file using the actual URL from Step 3.

5. **Refresh Token before expires_in**  

    Require:App Key and refresh token
    Retrieves: *access token*, *refresh token*, and *expires_in*.

6. **Log out when done**  
   
   Require:App Key and access token

![alt text](images/cfs_subscriber.png "file consumer workflow")

That covers an application workflow summary.

## Postman Workflow

### Import the Postman Collection and Environment 

Let’s start with how to set up your Postman application. There are 2 files that you need for the workflow:

- **TM3 CFS API.postman_collection.json**: This collection contain all HTTP requests with the RDP CFS file API. The requests are in ordered from Step 1 to Step 6.
- **TM3 CFS Environment.postman_environment.json**: This environment contains all parameters consumers need for requesting data with the requests in RDP CFS API Collection (including the credential).

On the Postman application, click on the menu button --> File -> **Import...** option.

![alt text](images/postman_cfs_1.png "Postman import files")

Then the popup window for uploading the files will be appeared. 

![alt text](images/postman_cfs_2.png "Postman import files")

Please upload both **TM3 CFS API.postman_collection.json** and **TM3 CFS Environment.postman_environment.json** files.

![alt text](images/postman_cfs_3.png "Postman upload collection and environment")

Once the import process is successful, you will see the **TM3 CFS API** collection on your Postman Collections tab.

![alt text](images/postman_cfs_4.png "Postman import success")

### Set Your Credential and Package ID

Now let me move on to the next step, setting your RDP credential and package ID to the Environment.

On the Postman Environments tab, click on the **TM3 CFS Environment**. Then input the following information.

- USERNAME: Your RDP username (email) or Machine-ID
- PASSWORD: Your RDP password
- APP_KEY: Your API App Key. Please refer to this [How to get App Key](https://community.developers.refinitiv.com/discussion/133019/how-to-get-app-key?tab=accepted#latest) post for more detail.
- PACAKGE_ID: Your bulk file Package ID. Please contact your LSEG representative or Account Manager to get it.

![alt text](images/postman_cfs_5.png "Input your detail")

Now, your Postman application is ready for a CFS API workflow.

### Step 1: Get Access Token using Password Grant (Machine ID)

Let’s start with the authentication. The first step of an application workflow is to login to RDP Auth Service. 

The required credential information is as follow:

- Username: The username/machine-id. 
- Password: Password associated with the username/machine-id. 
- Client ID (**AppKey**): A unique ID for your app, created using the App Key Generator. Keep it private.
- Grant Type **password**: This is for initial authentication request using username/password combination.

Click on the Postman Collections tab --> **TM3 CFS API** --> **Step 1: Get Access Token using Password Grant (Machine ID)** request. Then select the **TM3 CFS Environment** on the environment list on the top right corner of an application. 

You can verify the variables (your credential) and click on the **Send* button to send an authentication POST request message to RDP.

Once the authentication success, the function gets the RDP Auth service response message and keeps the following RDP token information in the variables.

- **access_token**: Used to get data from RDP APIs. Keep this safe for future requests.
- **refresh_token**: Used to get a new Access Token when the old one is about to expire.
- **expires_in**: How long (in seconds) the Access Token is valid.

The response message including the token information will be displayed on the screen.

![alt text](images/postman_cfs_6.png "Step 1: Get Access Token using Password Grant")

Next, after the application received the Access Token (and authorization token) from RDP Auth Service, all subsequent REST API calls will use this token to get the data. Please find more detail regarding RDP APIs workflow in the following resources:

- [RDP APIs: Introduction to the Request-Response API](https://developers.lseg.com/en/api-catalog/refinitiv-data-platform/refinitiv-data-platform-apis/tutorials#introduction-to-the-request-response-api) page.
- [RDP APIs: Authorization - All about tokens](https://developers.lseg.com/en/api-catalog/refinitiv-data-platform/refinitiv-data-platform-apis/tutorials#authorization-all-about-tokens) page.

### Step 2: Listing the FileSets using the Bucket Name and Package ID modifiedSince

The next step is to getting the FileSets information. The application needs to send an HTTP GET request to the RDP **/file-store/v1/file-sets?bucket={bucket-name}&packageId={packageId}&pageSize=100&modifiedSince={modifiedSince}** endpoint to list all FileSets under the input **bucket-name** (always **bulk-Custom** for TM3) and **packageId**.

Click on the  **Step 2: Listing the FileSets using the Bucket Name and Package ID modifiedSince** request. Please be noticed that the environment **TM3 CFS Environment** must be remain selected. 

The required information in the request message is as follows:

- An access token in HTTP request message header
- bucket-name = **bulk-Custom** for TM3 files
- package-id =Your package ID (provided by your LSEG contact)
- pageSize = 100 (returns up to 100 entries; default is 25)
- modifiedSince = Only returns FileSets modified after this timestamp (example *2025-09-12T12:00:00Z*). You can change date and time of your query here.

On the request's **Authorization** tab. You see that the request has set Authentication Type as **Bearer Token** with Token **{{ACCESS_TOKEN}}** which the request dynamically set from the Step 1. The reason is every subsequent API requests must include this token in the Authorization header like this:

- Header: 
    * Authorization = ```Bearer <RDP Access Token>```

Click on the **Send* button to send the request message. 

![alt text](images/postman_cfs_7.png "Step 2: Listing the FileSets using the Bucket Name and Package ID modifiedSince")

The FileSets responses are in array of JSON message. Please note that a number of data entries can be **up to 100 entries per one response message**. The example response is shown below:

```json
{
    "value": [
        {
            "id": "41e8-b461-ad46ca0b-bbf8-cf6171fcfb4b",
            "name": "TESTDEVDATALIBRARY2025-09-12T09:00:00.000-04:00",
            "bucketName": "bulk-custom",
            "packageId": "41c7-5071-e124b4b7-a663-0c40a5c74a6d",
            "attributes": [],
            "files": [
                "45b8-da3e-12c87cd3-90aa-2eedd4ffc601"
            ],
            "numFiles": 1,
            "contentFrom": "2025-09-12T11:00:00Z",
            "contentTo": "2025-09-12T13:00:00Z",
            "availableFrom": "2025-09-12T13:01:17Z",
            "availableTo": "2026-03-12T13:01:16Z",
            "status": "READY",
            "created": "2025-09-12T13:01:17Z",
            "modified": "2025-09-12T13:01:19Z"
        },
        {
            "id": "46a6-1023-c8c8b578-8acc-099e8307a6dc",
            "name": "TESTDEVDATALIBRARY2025-09-12T11:00:00.000-04:00",
            "bucketName": "bulk-custom",
            "packageId": "41c7-5071-e124b4b7-a663-0c40a5c74a6d",
            "attributes": [],
            "files": [
                "4e24-0015-1b5f5321-ae10-c129e93d3b7d"
            ],
            "numFiles": 1,
            "contentFrom": "2025-09-12T13:00:00Z",
            "contentTo": "2025-09-12T15:00:00Z",
            "availableFrom": "2025-09-12T15:02:12Z",
            "availableTo": "2026-03-12T15:02:12Z",
            "status": "READY",
            "created": "2025-09-12T15:02:12Z",
            "modified": "2025-09-12T15:02:15Z"
        },
        {
            "id": "4aed-3224-cdd0d4d7-a49a-b7da7c90cffb",
            "name": "TESTDEVDATALIBRARY2025-09-12T13:00:00.000-04:00",
            "bucketName": "bulk-custom",
            "packageId": "41c7-5071-e124b4b7-a663-0c40a5c74a6d",
            "attributes": [],
            "files": [
                "4a73-df2b-465698a8-a7c0-417899a22cea"
            ],
            "numFiles": 1,
            "contentFrom": "2025-09-12T15:00:00Z",
            "contentTo": "2025-09-12T17:00:00Z",
            "availableFrom": "2025-09-12T17:01:38Z",
            "availableTo": "2026-03-12T17:01:38Z",
            "status": "READY",
            "created": "2025-09-12T17:01:38Z",
            "modified": "2025-09-12T17:01:41Z"
        },
		...
    ]
}
```

The File Set is in the **files** property of each file entry above.

```json
 {
    "id": "41e8-b461-ad46ca0b-bbf8-cf6171fcfb4b",
    "name": "TESTDEVDATALIBRARY2025-09-12T09:00:00.000-04:00",
    "bucketName": "bulk-custom",
    "packageId": "41c7-5071-e124b4b7-a663-0c40a5c74a6d",
    "attributes": [],
    "files": [
        "45b8-da3e-12c87cd3-90aa-2eedd4ffc601" <--- This is a File Set value
    ],
    "numFiles": 1,
    ...
}
```

### Step 2.5: (Optional) Listing the FileSets using the Bucket Name and Package ID - Next Page

When you query the file-sets endpoint, the response may contain more than 100 entries. However, each response can only return up to 100 entries at a time.

If there are more than 100 entries, the response will include a special field called **@nextLink**, which provides the URL to fetch the next page of results. Here's an example response:

![alt text](images/postman_cfs_8.png "nextLink example")

You can get this **@nextLink** value from the **/file-store/v1/file-sets?bucket=bulk-Custom&packageId={packageId}&pageSize=100&modifiedSince={modifiedSince}** endpoint response message as follow.

![alt text](images/postman_cfs_9.png "Query for nextLink to get more data entries")

**Important Note**: an application still need to send an access token in the request message header.

[tbd]