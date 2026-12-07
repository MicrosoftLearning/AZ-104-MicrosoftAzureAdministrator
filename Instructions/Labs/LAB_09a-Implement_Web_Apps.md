---
lab:
  title: 'Lab 09a: Implement Web Apps'
  module: Administer PaaS Compute Options
  description: Configure and scale Azure web apps. 
  duration: 20 minutes
  level: 300
  islab: true
  primarytopics:
    - Azure
    - Web Apps
    - Deployment slots
---

# Lab 09a - Implement Web Apps


## Lab introduction

In this lab, you learn about Azure web apps. You learn to configure a web app to display a Hello World application in an external GitHub repository. You learn to create a staging slot and swap with the production slot. You also learn about autoscaling to accommodate demand changes.

This lab requires an Azure subscription. Your subscription type may affect the availability of features in this lab. You may change the region, but the steps are written using East US.

## Estimated timing: 20 minutes

## Lab scenario

Your organization is interested in Azure Web apps for hosting your company websites. The websites are currently hosted in an on-premises data center. The websites are running on Windows servers using the PHP runtime stack. The hardware is nearing end-of-life and will soon need to be replaced. Your organization wants to avoid new hardware costs by using Azure to host the websites. 

## Architecture diagram

![Diagram of the tasks.](../media/az104-lab09a-architecture.png)

## Job skills

+ Task 1: Create and configure an Azure web app.
+ Task 2: Create and configure a deployment slot.
+ Task 3: Configure web app deployment settings.
+ Task 4: Swap deployment slots.
+ Task 5: Configure and test autoscaling of the Azure web app.

## Task 1: Create and configure an Azure web app

In this task, you create an Azure web app. Azure App Services is a Platform As a Service (PAAS) solution for web, mobile, and other web-based applications. Azure web apps is part Azure App Services hosting most runtime environments, such as PHP, Java, and .NET. The app service plan that you select determines the web app compute, storage, and features. 

1. Sign in to the **Azure portal** - `https://portal.azure.com`.

1. Search for and select `App Services`.

1. Select **+ Create**, from drop-down menu, **Web App**. Notice the other choices. 

1. On the **Basics** tab of the **Create Web App** blade, specify the following settings (leave others with their default values):

    | Setting | Value |
    | --- | ---|
    | Subscription | your Azure subscription |
    | Resource group | `az104-rg9` (If necessary, select **Create new**) |
    | Web app name | any globally unique name |
    | Publish | **Code** |
    | Runtime stack | **PHP 8.5** |
    | Operating system | **Linux** |
    | Region | **East US** |
    | Pricing plans | **Premium V3 P1V3** |
    | Zone redundancy | accept the defaults |

 1. Click **Review + create**, and then **Create**.

    >**Note**: Wait until the Web App is created before you proceed to the next task. This should take about a minute.
    
    >**Note**: If the deployment fails, change to another region and try again. This is due to quotas in different regions.  

1. After the deployment, select **Go to resource**.

## Task 2: Create and configure a deployment slot

In this task, you will create a staging deployment slot. Deployment slots enable you to perform testing prior to making your app available to the public (or your end users). After you have performed testing, you can swap the slot from development or staging to production. Many organizations use slots to perform pre-production testing. Additionally, many organizations run multiple slots for every application (for example, development, QA, test, and production).

1. On the blade of the newly deployed Web App, click the **Default domain** link to display the default web page in a new browser tab.

1. Close the new browser tab and, back in the Azure portal, in the **Deployment** section of the Web App blade, click **Deployment slots**.

1. Click **Add slot**, and add a new slot with the following settings:

    | Setting | Value |
    | --- | ---|
    | Name | `staging` |
    | Clone settings from | **Do not clone settings**|

1. Select **Add** to create the slot.

1. Refresh the page to view the Production and Staging slots. 

1. Select the entry representing the newly created staging slot.

    >**Note**: This will open the blade displaying the properties of the staging slot.

1. Review the staging slot blade and note that its URL differs from the one assigned to the production slot.

## Task 3: Configure Web App deployment settings

In this task, you will configure Web App deployment settings. Deployment settings allow for continuous deployment. This ensures that the app service has the latest version of the application.

1. In the **staging** slot, under **Settings**, select **Configuration** then **General settings**.

    >**Note:** Make sure you are on the staging slot blade (instead of the production slot).

1. Under **SCM Basic Auth Publishing Credentials**, enable the checkbox and select **Apply**. 

1. Ensure the **Deployment** section of the service menu is expanded, and select **Deployment Center** then **Settings**.

1. If an alert banner appears stating "SCM basic authentication is disabled for your app", select **Enable here** and complete the steps to enable it. 
   
1. Select **Manual Deployment (Push)**. In the **Source** drop-down list, select **External Git**. Notice the other choices.

1. In the repository field, enter `https://github.com/Azure-Samples/php-docs-hello-world`

1. In the branch field, enter `master`.

1. Select **Save**.

1. From the staging slot, select **Overview**.

1. Select the **Default domain** link, and open the URL in a new tab. 

1. Verify that the staging slot displays **Hello World**. 

>**Note:** The deployment may take a minute. Be sure to **Refresh** the application page.

## Task 4: Swap deployment slots

In this task, you will swap the staging slot with the production slot. Swapping a slot allows you to use the code that you have tested in your staging slot, and move it to production. The Azure portal will also prompt you if you need to move other application settings that you have customized for the slot. Swapping slots is a common task for application teams and application support teams, especially those deploying routine app updates and bug fixes.

1. Navigate back to the **Deployment slots** blade, and then select **Swap**.

1. Review the default settings and click **Start Swap**. Wait for the notification that the swap has finished.

1. Return to the portal home page. You should have both the production web app and the staging slot.

1. Search for `App Services` and select your App Service web app. This returns you to the Production Deployment slot.

1. Select the App Service web app and on the **Overview** blade of the Web App select the **Default domain** link to display the website home page.

1. Verify the production web page now displays the **Hello World!** page.

    >**Note:** Copy the Default domain **URL** you will need it for load testing in the next task. 

## Task 5: Configure and test autoscaling of the Azure Web App

In this task, you will configure automatic scaling of your Azure web app based on incoming HTTP traffic. Automatic scaling adds instances as demand increases, up to the maximum burst configured for the App Service plan. Rules based scaling instead uses metrics, such as CPU usage, or schedules to determine when to scale.

1. On the production web app's **Overview** blade, note the **App Service plan** name.

1. Open **Cloud Shell**. Run the following commands, replacing the plan and web app names with your own values. Wait for the first command to complete successfully before running the second command.

    ```sh
    az appservice plan update --resource-group az104-rg9 --name <your-app-service-plan-name> --elastic-scale true
    az webapp update --resource-group az104-rg9 --name <your-web-app-name> --slot staging --minimum-elastic-instance-count 1
    ```

    >**Note:** Automatic scaling must be enabled on the App Service plan before you update the staging slot's minimum elastic instance count. Selecting **Automatic** in the portal without saving does not enable it.

1. In the left pane, in the **App Service plan** section, select **Scale out**.

    >**Note:** Ensure you are working on the production slot, not the staging slot.

1. From the **Scaling** section, select **Automatic**. Notice the **Rules Based** option. Rules based scaling can be configured for different app metrics.

1. In the **Maximum burst** field, select **2**. Leave **Minimum instances** and **Always ready instances** at their current values.

    ![Screenshot of the autoscale page.](../media/az104-lab09a-autoscale.png)

1. Select **Save** and wait for confirmation that the scaling settings were updated.

1. Select **Diagnose and solve problems** (left pane of the web app main page).

1. In the **Load Test your App** box, select **Create Load Test**.

    + Select **+ Create** and give your load test a **name**.  The name must be unique.
    + Select **Review + create** and then **Create**.

1. Wait for the load test to create, and then select **Go to resource**.

1. From the **Overview** | **Create by adding HTTP requests**, select **Create**.

1. On the **Test plan** tab, click **Add request**. In the **URL field**, paste in your **Default domain** URL. Ensure this is properly formatted and begins with **https://**. Select **Add** to save your changes. 

1. Select **Review + create** and **Create**.

    >**Note:** It may take a couple of minutes to create the test. Watch the notifications.

1. Navigate to the test (it is listed on the home page). 

1. Refresh the browser page and review the test metrics including **Virtual users**, **Response time**, and **Requests/sec**.

1. If the test is still running, select **Stop** to initiate the stop request, then select **Stop** again in the confirmation dialog to complete the test run. You don't need to wait for the test to complete.

## Cleanup your resources

If you are working with **your own subscription** take a minute to delete the lab resources. This will ensure resources are freed up and cost is minimized. The easiest way to delete the lab resources is to delete the lab resource group. 

+ In the Azure portal, select the resource group, select **Delete the resource group**, **Enter resource group name**, and then click **Delete**. When a second Delete confirmation dialog appears, click **Delete** again to complete the deletion.
+ Using Azure PowerShell, `Remove-AzResourceGroup -Name resourceGroupName`.
+ Using the CLI, `az group delete --name resourceGroupName`.

## Extend your learning with Copilot
Copilot can assist you in learning how to use the Azure scripting tools. Copilot can also assist in areas not covered in the lab or where you need more information. Open an Edge browser and choose Copilot (top right) or navigate to *copilot.microsoft.com*. Take a few minutes to try these prompts.

+ Summarize the steps to create and configure an Azure web app.
+ What are ways I can scale an Azure Web App?

## Learn more with self-paced training

+ [Host a web application with Azure App Service](https://learn.microsoft.com/en-us/training/modules/host-a-web-app-with-azure-app-service/). Learn how to create a website through the hosted web app platform in Azure App Service.
+ [Configure web app settings](https://learn.microsoft.com/en-us/training/modules/configure-web-app-settings/). Learn how to create and manage application settings, install SSL/TLS certificates to secure web traffic, enable diagnostic logging, create virtual app to directory mappings, and manage app features.
  
## Key takeaways

Congratulations on completing the lab. Here are the main takeaways for this lab. 

+ Azure App Services lets you quickly build, deploy, and scale web apps.
+ App Service includes support for many developer environments including ASP.NET, Java, PHP, and Python.
+ Deployment slots allow you to create separate environments for deploying and testing your web app.
+ You can manually or automatically scale a web app to handle additional demand.
+ A wide variety of diagnostics and testing tools are available. 
