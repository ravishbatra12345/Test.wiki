Web Components:
Identity Provider (IDP) website: Handles Login and Registration.
Account Management website: Users can update account info.
Helpdesk Web: Supports user assistance and password resets.\

Communication:
Web layer communicates via REST with API layer.
IDP web and Account web use IDP API with DB interactions.
Helpdesk web communicates through helpdesk API.\

Back-End Process:
Scheduler: Manages API calls in IDP API, performs asynchronous tasks.

3rd Party Interactions:
IDaaS interacts with multiple 3rd party services for login and verification.

Application Security:
Utilizes SAML 2.0 and OpenID Connect for web-based cross-domain single sign-on (SSO).

Deployment and Logging:
Cloud 9 VMs used for deployments (VDI-like).
QA sets up VMs using templates.
Audit logs stored in MongoDB; audit events viewable in Splunk.

Code Scanning:
Veracode for static code scanning.
Rapid7 for dynamic code scanning.

[Concluding Slide]
IDaaS is a robust internet-based application featuring seamless web communication and secure user interactions. With 3rd party integrations, advanced security measures, and efficient deployment processes, IDaaS provides a reliable and user-friendly identity management solution.





