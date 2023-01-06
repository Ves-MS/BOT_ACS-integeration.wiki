**Prerequisites:**

An Azure subscription where you can create the following kind of resources:

* App service

* App service plan

* Bot channels registration

* Azure storage account

* Azure search

* Application Insights

* A copy of the Workplace Awards app GitHub [REPO](https://github.com/Ves-MS/EchoBot)


### **Step 1: Register Azure AD applications**

1. Register one Azure AD applications in your tenant's directory: for the bot and tab app authentication.

1. Log in to the Azure Portal for your subscription and go to the "App registrations" blade [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps).

1. Click on "New registration" and create an Azure AD application.

1. Name: The name of your BOT app - if you are following the template for a default deployment, we recommend "EchoBot".

1. Supported account types: Select "Accounts in any organizational directory"

1. Leave the "Redirect URL" field blank.

![1](https://user-images.githubusercontent.com/66280211/211037773-a137c892-96cd-457c-a946-218cfe95fe09.png)


7. Click on the "Register" button.

8. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. Verify that the "Supported account types" is set to **Multiple organizations**.

![2](https://user-images.githubusercontent.com/66280211/211068947-0a7407da-89e5-42a7-bf63-f8cbfb157e7d.png)


9. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret and select Expires as "24 months". Click "Add".

![3](https://user-images.githubusercontent.com/66280211/211037971-248e622b-42cd-4e78-8fdb-7012a2f725dc.png)


10. Once the client secret is created, copy its **Value**, please take a note of the secret as it will be required later. **NOTE: Make note of the key as it will be masked later**

At this point you have 3 unique values:

* Application (client) ID which will be later used during ARM deployment as Bot Client id and in manifest files as <<botid>>

* Client secret for the bot which will be later used during ARM deployment as Bot Client secret

* Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.

### Step 2: Deploy to your Azure subscription

1. Click on the "Deploy to Azure" button below.

[Deploy to Azure](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FVes-MS%2FBOT_ACS-integeration%2Fmaster%2FEchobot_template.json)

2. When prompted, log in to your Azure subscription.

3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.

![6](https://user-images.githubusercontent.com/66280211/211042728-dda555ea-1517-408e-bf02-2d1738570545.png)


4. Select a subscription and resource group. We recommend creating a new resource group.

5. Enter a "Base Resource Name", which the template uses to generate names for the other resources. The app service names [Base Resource Name], must be available. For example, if you select **echotest** as the base name, the names **echotest** must be available (not taken); otherwise, the deployment will fail with a Conflict error. Remember the base resource name that you selected. We will need it later.

6. Fill in the various IDs in the template:

* **Bot Client ID:** The application (client) ID registered in Step 1.

* **Bot Client Secret:** The client secret registered in Step 1.

* **Tenant Id:** The tenant ID registered in Step 1. If your Microsoft Teams tenant is same as Azure subscription tenant, then we would recommend to keep the default values.

7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.

8. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 20 minutes for the deployment to finish.


![7](https://user-images.githubusercontent.com/66280211/211042899-3780ce25-82b7-4b54-9e46-fab71e815843.png)


### Step 3: Set up authentication for the app


1. Go back to the "App Registrations" page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

1. Enter the Bot client id created in Step 1 under Owned applications search box.

1. Click on the application (this should be the same application registered in step 1)

1. Under left menu, select Authentication under Manage section.

1. Select 'Accounts in any organizational directory (Any Azure AD directory - Multitenant)' under Supported account types and click "+Add a platform".

1. On the flyout menu, Select "Web"

![8](https://user-images.githubusercontent.com/66280211/211086388-c9aaad5a-faa0-4a3d-8eb6-a0987c231f1a.png)

7. Add **Redirect URI:** Enter %redirectUri%from the template deployment output for the **URL e.g.https://[baseresourcename].azurefd.net/signin-simple-end**`and select the check boxes "Access tokens" and "ID tokens"and then click "Configure" button and the bottom

![9](https://user-images.githubusercontent.com/66280211/211086784-aa747a6e-56fd-498e-ae6b-2e34adc890de.png)


### Step 4: Configure the BOT channel with ACS Endpoint

1. Go back to the BOT resource group

1. Select the BOT resource from the list and select Channel configuration from the left pane

![10](https://user-images.githubusercontent.com/66280211/211087904-1473fbfb-15a4-4392-b12a-0e0a75641669.png)

3. Choose the Azure Communication Services Channel 

![12](https://user-images.githubusercontent.com/66280211/211087940-fddc4786-093d-4b8f-a507-57f197a19552.png)

4. Connect your ACS endpoint (part of prerequisites)

![13](https://user-images.githubusercontent.com/66280211/211088014-24d152ed-bf30-4f5b-85a9-35baa33fb627.png)







