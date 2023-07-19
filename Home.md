IDaas is known as ‘Identity as a Service’ built on two main features Verification(Registration) and Authentication(Login). 
When user login, the system interacts with various services to get accurate user Identity information 
Fraudnet and Hunter service checks user's device id, OS version and verify personal details for fraud prevention. 
Experian Bureau service is called to verify user details in case there is any matches. If user details are not available in Bureau, they are checked in bank wizard for users Credit/Debit cards and bank details validation.
While login 2FA checks are made through SMS and landline calls.
While user registration all core checks are made using above services along with KBV check which is a knowledge-based check.
During registration process a third-party service is called to check document validity like passport and driving license
At the same time MiTek service is called to verify user selfie with driving license.
Also, while registering user, he/she can directly sign up for credit expert journey to know their credit score.
EDQ service is used to validate the user email id once entered during the verification process.
Similarly, QAS service verifies the user address and looks up to 3 addresses.
There are other services which interact with IDaas like GDS, ECS, MSE.
Account Management service helps user to manage the account details.
Salesforce and Helpdesk helps user during the onboarding process while resolving their queries.





IDaaS is an internet-based application. All requests and responses have been communicated through web browsers built in services.
There are 3 web components 
Identity provider (IDP) website  : Handles Login and Registration
Account management website  : User can change account number, phone number 
Helpdesk web : Helpdesk personnel can identify users calling in for support. Users can call in for re-setting their password, updating basic information etc.
Web layer communicates with API layer using REST. The ‘IDP web' and 'account web' communicate using iDP API, which performs business logic and makes calls to DB for different functions.
The Helpdesk web communicates to API layer using 'helpdesk API’.
Scheduler is a back-end process(windows service) used for queue management. It performs asynchronous tasks. It manages the API calls in iDP API.
IDaaS interacts with multiple 3rd party services as part of login and verification process. All the associated services work on the principles of computer-based network infrastructure and services.
Application Security is a key factor of IDaaS system. The system uses SAML 2.0 and OpenID Connect that enables web based cross domain single sign on (SSO).
Cloud 9 VMs  are used for deployments - It is like VDI only. VMs are setup using a              template by QA.
For logging they have an audit collection and stored in Mongo DB. Details can be seen in Splunk to see audit events in production.
For code scanning currently Veracode is used for static scan and Rapid7 for dynamic scan.
