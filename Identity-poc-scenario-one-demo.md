## How to Guide - Demonstrating Identity POC One
# Deployment Steps
1. Clone the develop branch of [identity-pocs](https://github.com/AvyanConsultingCorp/identity-pocs) repository using following command.
`git clone -b develop https://github.com/AvyanConsultingCorp/identity-pocs`
1. Go to deployment folder "identity-pocs\Deployment" in file explorer. Click on File Menu and select option "open windows powershell as administrator"
1. Follow the below sequence and use the command given underneath to demonstrate scenarios.
   _(Please Note: The .\ScenarioOne.ps1 uses command from script .\ScenarioOne.ps1, hence, subscription id, tenant id and other details are already specified in command. in case to modify these values, please, open the .\ScenarioOne.ps1 script in editor and edit the required values)_

## 4.  *Step 1: SiteAdmin deploys web application (deploy time: 10-15 min)**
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
The above script with do the following
- Install relevant powershell modules
- Prompt for the global AD administrator password, required to create service principals and test user credentials for the application to work
- Resource groups deployed are
  - < prefix>-artifacts-rg
  - < prefix>-workload-rg  
- You will find list of created users at following location "identity-pocs\Deployment\scripts\pshscripts\Users.txt" in file explorer.

### Acceptance Test Criteria
1. Functional Acceptance Criteria : 
   1.1 Verify application is working  : Go to {prefix}-identity-webapp and browse endpoint url. you will see Microsoft login page. Enter credentials of created user from user.txt and you will see following UI with signed in user details
![User Details](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/UserDetails.png)
   1.2 Click on Sign Out : You will be successfully signed out from application and application will again redirected to Microsoft sign in page
![Sign Out](https://github.com/AvyanConsultingCorp/identity-pocs/blob/develop/Document/Images/SignOut.png)


