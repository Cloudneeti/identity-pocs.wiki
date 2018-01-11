
# Scenario 1 : NBME user should be able to login to an Azure Web App Using their Azure AD Credentials 
Create an Azure AD users thru PS scripts & use that user to login, create user with active and non active state
Deploy web application
## 1.1	Functional 
* Deploy web application, make this application 
* Take this user and try to login to navigating user
* UX with login button on top
* Click on login button it should display Azure login page
* come back to web app then it should display name of the user, user principal name, Auth token name
* On top it should should user name and sign out button
* For non logged in page we should display text saying user has not not logged in 
* Deployment should return output file with created user details
## Negative scenarios
* Try connecting with live id should not work
* another user with exp password or disabled user it should not work
 

# Scenario 2 : Application to Application Authentication
## 1.1	Functional 
### 1.1.1	First Application: 
* It should have a heading and title displaying Application 1  
* There should be a comment besides link ‘by clicking this link you will be navigating to application 2 and sending preauthorised token to application 2  
* When the page loads it should go authenticate against AD application and get the bearer token  
* UX Design: It should have a link to the second application. When you click that link you should be sending bearer token to the second application for Authentication  

### 1.1.2	Second Application 	
- It should have a heading and title displaying Application 2 
- It should validate following scenarios  

**Navigation from Application 1**
- Validate and display Token that it’s coming from application 1   
- Validate Expiration and Display on UX  

**Navigation directly to Application 2**
- Display an error message ‘No valid Auth Token was found’ User has navigated to application 2 directly
## 1.2	Operational
### 1.2.1	Someone has attempted to login to application 2 : somewhere in sign in report
