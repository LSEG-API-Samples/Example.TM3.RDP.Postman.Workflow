# A Step By Step TM3 Client File Store (CFS) File API using Postman
- version: 1.0.0
- Last update: October 2025
- Environment: Postman

Example Code Disclaimer:
ALL EXAMPLE CODE IS PROVIDED ON AN “AS IS” AND “AS AVAILABLE” BASIS FOR ILLUSTRATIVE PURPOSES ONLY. LSEG MAKES NO REPRESENTATIONS OR WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, AS TO THE OPERATION OF THE EXAMPLE CODE, OR THE INFORMATION, CONTENT, OR MATERIALS USED IN CONNECTION WITH THE EXAMPLE CODE. YOU EXPRESSLY AGREE THAT YOUR USE OF THE EXAMPLE CODE IS AT YOUR SOLE RISK.

## Introduction 

This Postman collection and environment show how to retrieve the Municipal Market Monitor (TM3) bulk file via the [Delivery Platform](https://developers.lseg.com/en/api-catalog/refinitiv-data-platform/refinitiv-data-platform-apis)—also known as the Data Platform or RDP using the Client File Store (CFS) API REST API.

You can use this Postman collection to test your RDP CFS TM3 account, package-id, and generate the code.

Please note that this Postman collection is intended for demonstration purposes only and is not optimized for production use.

**Important Note:**
- The collection has not been tested with Insomnia application.

### What If I Use Others Bucket?

This Postman collect workflow also mostly compatible with other CFS API buckets (bulk-ESG, bulk-GreenRevenue,bulk-Symbology,bulk-FMRD, etc.). However if your buck file is in zip, or tar.gz format, you may need to manual download a file on step 4.

## <a id="prerequisite"></a> Prerequisite

This example requires the following dependencies.

1. [Postman application](https://www.postman.com/).
2. RDP access credential with your TM3 Package ID.
3. Internet connection.

Please contact your LSEG representative to help you to access the RDP account and TM3 access.

## <a id="how_to_run"></a>How to run the demo application

1. Import a file name **TM3 CFS API.postman_collection.json** to the Postman application
2. Import a file name **TM3 CFS Environment.postman_environment.json** to the Postman application.
3. Open the **TM3 CFS Environment** in your Postman, and set the following information

    - USERNAME
    - PASSWORD
    - APP_KEY
    - PACKAGE_ID
5. Run the steps from step 1 through steps 6


