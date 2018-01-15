## Work in Progress - Demonstrating Application to Application Authentication

## Table of Contents

a. Objective of the POC  
b. Prerequisites  
c. Deployment Steps   
d. Demo Scenarios - Global admin deploys web application  
e. Clear Deployment                               

## How to Guide - Demonstrating Identity POC Two
### a. Objective of the POC  
     Demonstrating Application to Application Authentication 
### b. Prerequisites 
1. Download and install [Git](https://git-scm.com/downloads) to use git as source version control.
2. Azure tenant id and tenant domain name
3. Azure subscription
4. Global admin  username and password
5. It allows only work id - AD accounts. Id should be global admin of Azure Active Directory and Owner of subscription. (Global AD user should be granted Owner access to the Azure Subscription. Left Navigation Bar-> Subscriptions -> Select subscription -> Access Control (IAM) -> + Add )

### c. Deployment Steps

If you are running from Azure CloudShell
```
cd $HOME\Downloads
```
1. Clone the develop branch of [identity-pocs](https://github.com/AvyanConsultingCorp/identity-pocs) repository using following command.
```
git clone -b develop https://github.com/AvyanConsultingCorp/identity-pocs
```

2. Go to deployment folder "identity-pocs\Deployment" in file explorer. Click on File Menu and select option "open windows powershell as administrator"
1. Follow the below sequence and use the command given underneath to demonstrate scenarios.

### d. Demo Scenarios - global admin deploys web application (deploy time: 15-20 min)

Run the following command to install required modules .
```
cd .\identity-pocs\Deployment\
.\ScenarioTwo.ps1 -installModules
```
Run the following command specific to your environment.
```

.\ScenarioTwo.ps1 -deploymentPrefix 'prefix' `
                  -globalAdminUsername '{global admin username to access tenant domain}' `
                  -tenantId '{active directory tenant id}' `
                  -subscriptionId '{subscription id}' `
                  -tenantDomain '{tenant domain name}' `
                  -deploymentPassword '{alphanumeric password}' `
                  -location 'eastus' `

```
The above script will do the following
- Install relevant powershell modules
- Prompt for the global AD administrator password
- Resource groups deployed are
  - < prefix>-artifacts-rg
  - < prefix>-workload-rg  

Login to azure portal using admin account, go to Azure Active Directory then "App Registration", find the Azure AD Application Registration with name "{prefix} student identity application". Go to "required permission" section, add "read directory data" permission as follows.

![app permissions](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/app_permission.png)

Grant permission

![grant permission](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/app_grant.png)

#### Verification steps 
##### 1. Positive scenario
-   1.1 Verify application is working  : Go to azure portal and browse endpoint url of Student URL as shown below.

![student portal url](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/student_url.png) 

You will see Microsoft login page. 

![ms login](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/ms_login.png)
      
 * Enter the user credentials for Student Web application from file (deployment/output/users.txt). 
This will redirect to Student web application (web app) as shown in next screen shot.

![student portal](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/student_portal.png)

-   1.2 Click on "Go to Exam Portal" button and you will be navigated to "WebFred" exam portal as below.

![web fred portal](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/webfred_portal.png)

##### 2. Negative scenario
-   2.1 User tries to login to WebFred web application (web app2) directly, it will show "Unauthorised Access" as shown below
    - Get Web Fred url from azure portal as shown below.
![web fred url](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/webfred_url.png)

    - You will see unauthorized page as below.
![web fred access error](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/webfred_access_error.png)


### e. Clear Deployment   

##### Note : Do not execute clear deployment of POC 2 and install deployment of POC 1 in parallel as clear deployment will remove created AD users.
Run following command to clear all the resources deployed during the demo.

```
.\ScenarioTwo.ps1 -deploymentPrefix 'prefix' `
                  -globalAdminUsername '{global admin username to access tenant domain}' `
                  -tenantId '{active directory tenant id}' `
                  -subscriptionId '{subscription id}' `
                  -tenantDomain '{tenant domain name}' `
                  -clearDeployment 
```
Verification steps -
1. Login to Azure Portal / Subscription
2. Check if all the ResourceGroup with deploymentPrefix is cleared.

