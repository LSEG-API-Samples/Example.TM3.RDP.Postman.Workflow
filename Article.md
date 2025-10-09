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

[tbd].