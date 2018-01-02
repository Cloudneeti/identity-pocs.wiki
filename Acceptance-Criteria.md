### Scenario 1 : Acceptance Criteria



# 1	Scenario 2 : Application to Application Authentication
## 1.1	Functional 
### 1.1.1	First Application: 
•	It should have a heading and title displaying Application 1
•	There should be a comment besides link ‘by clicking this link you will be navigating to application 2 and sending preauthorised token to application 2’
•	When the page loads it should go authenticate against AD application and get the bearer token
•	UX Design: It should have a link to the second application. When you click that link you should be sending bearer token to the second application for Authentication
### 1.1.2	Second Application 	
•	It should have a heading and title displaying Application 2
•	It should validate following scenarios
o	Navigation from Application 1
	Validate Token that it’s for application 2 and Display on UX
	Validate Expiration and Display on UX
o	Navigation directly to Application 2
	Throw an error ‘No valid Auth Token was found’ User has navigated to application 2 directly
## 1.2	Operational
### 1.2.1	Someone has attempted to login to application 2 : somewhere in sign in report
