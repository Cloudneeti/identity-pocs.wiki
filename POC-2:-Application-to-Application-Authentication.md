## Work in Progress - Demonstrating Application to Application Authentication

## Table of Contents

a. Objective of the POC  
b. Prerequisites  
c. Deployment Steps   
d. Demo Scenarios - Global admin deploys web application  
e. Clear Deployment                               

## How to Guide - Demonstrating Identity POC One 
### a. Objective of the POC  
     Demonstrating application to Application Authentication 
### b. Prerequisites 
1. Access to codebase (download the code base)
2. Azure tenant id and tenant domain name
3. Azure subscription
4. Global admin  username and password
5. It allows only work id - AD accounts. Id should be global admin of Azure Active Directory and Owner of subscription. (Global AD user should be granted Owner access to the Azure Subscription. Left Navigation Bar-> Subscriptions -> Select subscription -> Access Control (IAM) -> + Add )

### c. Deployment Steps

1. Clone the develop branch of [identity-pocs](https://github.com/AvyanConsultingCorp/identity-pocs) repository using following command.

 `git clone -b develop https://github.com/AvyanConsultingCorp/identity-pocs`

2. Go to deployment folder "identity-pocs\Deployment" in file explorer. Click on File Menu and select option "open windows powershell as administrator"
1. Follow the below sequence and use the command given underneath to demonstrate scenarios.

### d. Demo Scenarios - global admin deploys web application (deploy time: 15-20 min)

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


#### Verification steps 
##### 1. Positive scenario


