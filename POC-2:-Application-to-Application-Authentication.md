## Work in Progress - Demonstrating Application to Application Authentication

## Table of Contents

a. Objective of the POC  
b. Prerequisites  
c. Deployment Steps   
d. Demo Scenarios - Global admin deploys web application  
e. Clear Deployment -                                

## How to Guide - Demonstrating Identity POC One 
### a. Objective of the POC  
     Demonstrating application to Application Authentication using their Azure AD Credentials


### b. Prerequisites 
1. Access to codebase (download the code base)
2. Azure tenant id and tenant domain name
3. Azure subscription
4. Global admin  username and password
5. 


### c. Deployment Steps

1. Clone the develop branch of [identity-pocs](https://github.com/AvyanConsultingCorp/identity-pocs) repository using following command.

 `git clone -b develop https://github.com/AvyanConsultingCorp/identity-pocs`

2. Go to deployment folder "identity-pocs\Deployment" in file explorer. Click on File Menu and select option "open windows powershell as administrator"
1. Follow the below sequence and use the command given underneath to demonstrate scenarios.

### d. Demo Scenarios - global admin deploys web application (deploy time: 15-20 min)

Run the following command specific to your environment.
```
.\ScenarioOne.ps1 -deploymentPrefix 'prefix' `
                  -globalAdminUsername '{global admin username to access tenant domain}' `
                  -tenantId '{active directory tenant id}' `
                  -subscriptionId '{subscription id}' `
                  -tenantDomain '{tenant domain name}' `
                  -deploymentPassword '{alphanumeric password}' `
                  -location 'eastus' `

```
The above script will do the following
- Install relevant powershell modules
- Prompt for the global AD administrator password, required to create test users for the application testing
- Resource groups deployed are
  - < prefix>-artifacts-rg
  - < prefix>-workload-rg  


#### Verification steps 
##### 1. Positive scenario
   1.1 Verify application is working  : Go to {prefix}-identity-webapp and browse endpoint url of Student URL as shown below. You will see Microsoft login page. Enter valid credentials for Student Web application. This will redirect to WebFred web application (web app2) as shown in next screen shot.

![User Details](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/UserDetails.png)

   1.2 Sign Out : Click on Sign out and you will be successfully signed out and application will again redirected to Microsoft sign in page

![sign out](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/Sign%20Out.png)

##### 2. Negative scenario
   2.1 User tries to login to WebFred web application (web app2) directly, it will show "Unauthorised Access" as shown below
* Go to {prefix}-identity-webapp and browse endpoint url. you will see Microsoft login page. Enter credentials of user which is not added in active directory.

![User not added](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/User%20Notadded.png)

