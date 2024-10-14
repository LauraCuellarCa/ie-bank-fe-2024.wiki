# Introduction
The IE Bank software was developed to provide an online banking solution that is efficient, secure, and scalable, serving its users by including account management, and storage and access to personal financial data. The application is web-based, having a user-friendly frontend with a robust backend to handle such sensitive financial operations.

The project entailed the creation of a Vue.js frontend interface and a backend API using Flask, which will be hosted on Microsoft Azure to ensure that they can be scaled easily, securely, and with high availability. The backend interacts with a PostgreSQL database for the storage and management of user account data, including account balance, transaction history, and personal details.

An application like the IE Bank is developed to meet the increasing demand for secure and accessible online banking solutions. Traditional banking services have now shifted online, and users expect real-time, always-available platforms in managing their finances. Also, modern cloud infrastructure used for the development of the software reduces manual server management, offers built-in security, and scales the system to meet more users and transactions.

**Core Features and Abilities**
1. Account Management: User can create, update, and delete a bank account. It does unique identification of each account and securely manages it using PostgreSQL.
2. Database Operations with Security: Back-end is interfaced with the PostgreSQL database sitting on Azure where all data relating to accounts is maintained with security.
3. Real-time Financial Data: Provide view and perform management of account balance, with real-time backend API updates.
4. Scalable Cloud Deployment: The application has been deployed in Azure App Services, which can scale up to meet increases in end-user traffic, ensuring high availability.
5. Continuous Integration and Deployment: Continuous deployment through GitHub Actions keeps it smooth for development and updates without requiring manual intervention. This reduces chances of downtime, hence improving its reliability.

**Objectives**
* To provide users with a secure, reliable platform for managing their bank accounts online.
* To ensure real-time access to account balances and transaction history through a robust backend API.
* To maintain a scalable architecture capable of supporting increased user traffic as the bank grows.
* To facilitate seamless user interaction by creating an intuitive and responsive frontend interface.
* To implement modern security measures to protect sensitive user data and maintain compliance with industry standards.

# Assumptions and Constraints

## Assumptions

* Cloud Infrastructure Availability: Microsoft Azure
This application is designed to assume the services provided by Microsoft Azure are always up. From hosting the frontend and backend using App Services, to using its Azure Database for PostgreSQL, the continuity at Azure would be needed for the application. Any interruption in Azure services will definitely affect the scalability and deployment of this application.

* Stable Internet Connection:
It is also presumed that the users will have easy access to a dependable internet service to link them to the web-based banking platform. Since this is a completely web-based platform, a loss of the internet service would amount to a loss of access to the application.

* New Developments in Web Development Technologies:
The project is built on an assumption that future developments in the web frameworks of Vue.js and Flask will remain backward compatible with this current design. In any case, if there is a major update to the used frameworks, adjustments would have to be made on the codebase.

* Access to Testing and Production Environment:
It is assumed that various development, UAT, and production environments will be established to allow for smooth testing and deployment without interference across environments.

* Cross-browser Compatibility:
The frontend assumes that the application will work across modern web browsers like Chrome, Firefox, and Edge. Major changes in browser compatibility may require additional development efforts.

* Availability of Required APIs:
It is also assumed that all third-party APIs or internal APIs the application interacts with are always up. Changes or downtime to these APIs may break the functionality of the software.

## Constraints

* Platform and Infrastructure Standards:
This is limited to the use of Microsoft Azure as the main cloud service provider. This includes but is not limited to Azure App Services and Azure PostgreSQL Database. A change in cloud service provider would again need refactoring of the infrastructure management and deployment strategy.

* Development Frameworks and Languages:
Accordingly, the front-end development is restricted to Vue.js, and the back-end development is to be supported on Flask. These frameworks have been chosen for flexibility and scalability, but they chain a developer from taking the leverage of other frameworks or languages without significant refactoring.

* Security Requirements:
Given that it handles sensitive financial information, the application should have a high level of security. Encryption of data in motion and at rest, strong mechanisms for user authentication, and observance of regulatory standards such as GDPR are needed. Any breach will negatively affect the success and trust of the project.

* Compliance with Financial Regulations:
The solution shall be compliant with the banking and financial regulations at the place of deployment-for example, GDPR for users in Europe, or PCI DSS while processing data related to payments. The needed compliance with regulatory requirements may put constraints on some design decisions, mainly those related to data storage and privacy of users' information.

* Budget:
Though Azure provides the cloud services quite cost-effectively, scalability not planned on has a chance of increasing costs. This restricts increasing the manpower for development or using premium tools and services.

* Preferred Development Tools:
The development should be done in an IDE, preferably Visual Studio Code, with version control on GitHub, and the CI/CD pipelines should be designed around GitHub Actions. Working with these tools would restrict the exploration of other lines of development and deployment pipelines.

* Risk of Potential Issues:
Examples are: Downtime of the Azure services, security vulnerabilities, and changes in regulation. Azure’s global redundancy helps mitigate regional outages, and automated security patches reduce the risk of vulnerabilities.

* Policy and Regulation:
The design needs to take into consideration data sovereignty laws. In this case, user data must be stored in defined geographic regions. This sometimes can put constraints on infrastructure hosting, and due care needs to be taken to ensure that such laws are complied with.

# General System Description

## System Context

The major three components of IE Bank software are integrated to ensure a secure and scalable banking environment. These include:

* Frontend Application-Vue.js
Function: The major purpose of the frontend is to display the user interface of the web application. Users can create, view, and manage their bank accounts. Through this interface, users can go through the balance amount in the account, and they can make updates in their account with the use of web browsers.
Interface: The front end will call these backend APIs using different types of HTTP requests like GET, POST, PUT, and DELETE, depending on the action to be performed and the appropriate API endpoint it is pointed to.

* Backend (Flask API)
Core Functionality: This layer takes care of the core business logic and provides a link for communication between the front-end and the database. It acts upon user requests, such as creating a new account or viewing account details, and interacts with the PostgreSQL database accordingly to store or retrieve data on behalf of the user request.
This is the application logic using SQLAlchemy for handling transactions and interfacing user data with the PostgreSQL database. Set database access credentials securely through environment variables.

* Database: Azure PostgreSQL
The PostgreSQL database houses persistent data about user accounts, including user account information, balance details, transaction history, and other related financial information. The scheme ensures that the data is durable and accessible for the backend queries.
Interface: The back-end would connect to the PostgreSQL database through the SQLAlchemy ORM library. The database is accessed over secure connections, with the credentials held in environment variables managed by the back-end service.

## Infrastructure Architecture Design

<img width="816" alt="Screen Shot 2024-10-14 at 11 36 00 PM" src="https://github.com/user-attachments/assets/deac65d1-58c1-4992-9724-16591a7e81c4">


## Environments Design

The deployment of the IE Bank software will be done on multiple environments. Each environment is different in its purpose, and has various components that make it up.

**1. Local Development Environment**
* Purpose:
> This allows the testing of code changes locally before going live in a shared environment.
* Components:
> * Frontend: The Vue.js application will run in the local Node.js server via npm run serve. 
> * Backend: The Flask API will be running Python and will run locally with a light instance of either SQLite or PostgreSQL. 
> * Database: A local PostgreSQL-or even SQLite-is used to mock the production database so that developers test their queries and operations. 
> * Tools: Visual Studio Code for coding, Git for versioning, and Postman for testing API requests.
> * CI/CD: Developers will push code changes to GitHub, thus unit tests and code quality checks will be triggered before merge.
**2. Cloud Development Environment (Azure)**
* Purpose:
> The cloud development environment is where the code will be deployed once tested locally. It's a more complete setup where the integrations of Azure services can be tested, and thus see the performance of the app in the cloud-hosted environment.
* Components:
> * Azure App Services: Hosts both the frontend, Node.js, and the backend, Flask API, in separate instances within the same App Service Plan. 
> * Azure PostgreSQL: There is a managed PostgreSQL server that hosts development data. 
> * CI/CD Pipeline: GitHub Actions will automate building, testing, and deploying to this environment whenever changes get merged into the development branch. 
**3. User Acceptance Testing (UAT) Environment **
* Purpose:
> The UAT environment simulates the production environment and is used for final testing. It allows users to interact with the system before deployment to production.
* The Architecture will be composed of:
> * Azure App Services: The front end and back end are deployed, with configurations identical to the production setup but isolated from production data.
> * Azure PostgreSQL: It creates a separate UAT PostgreSQL server and configures UAT data similar to actual user data. 
> * CI/CD Pipeline: After the changes have passed all tests and approvals, they will be automatically deployed to the UAT environment.

## Release Strategy

**1. Local Development Release**
* How it works: worked on local environments on different feature branches. Once the feature or fix is developed, code is committed and pushed to the GitHub repository.
* Components Needed:
> * GitHub for version control and code management, Visual Studio Code and Node.js/Python for local development and testing. 

**2. Cloud Development Release Process:**
Once the code is pushed into the development branch, a GitHub Actions workflow is automatically fired off which does the following: 
* Builds the Vue.js frontend and the Flask backend. 
* Execute the unit tests of both frontend and backend. 
* Deploy the app to the cloud development environment - Azure.
* The CI/CD pipeline is going to automate this by ensuring that the latest code changes get deployed on Azure.
Components Involved:
* GitHub Actions for handling the automation in regards to CI/CD.
* Azure App Services for hosting the front end and back end.
* Azure PostgreSQL for development data management.

**3. UAT Release**
Process:
Once the development environment has been tested and approved by developers, the code is merged into the UAT branch.
GitHub Actions will trigger the build and deployment processes of the UAT environment.
This is the environment where we can test the application by emulating real-world usage to verify all functionality that goes into production.
* Components Required:
> Azure App Services, not shared with Production for both front and back ends.
> Azure PostgreSQL for a UAT-specific data store.
> Manual approval steps in GitHub Actions that ensure code has been verified before it is released to UAT.

# Functional Requirements

1. Main Dashboard Navigation
> The main dashboard must include links to all other sections of the web app for easy navigation.
2. Open New Account
> Users should be able to open the web application and click on the "Open New Account" button. Users must provide the following details: a) Full Name, b) Preferred Currency, c) Country of Residence.
3. Fetch All Accounts
> The frontend should fetch and display a list of all existing accounts. The list should include key account details, such as account number, status, and country.
4. View Account Details by ID
> Users should be able to retrieve specific account details using the unique account number.
Supported Currencies Overview
> Users should be able to check which currencies are supported for each account (e.g., Euro, USD) on the app.
6. Account Balance Check
> The system should allow users to view the current balance of any selected account.
7. View Account Status
> Users should be able to view the current status of any account (active/inactive) via the web interface.
8. Update Account Name
> Users must be able to update the name of an existing account in the system.
9. Remove Account
> Users must be able to delete any existing account by its unique ID from the system.
10. Real-time Frontend Updates
> The frontend should reflect any newly created accounts instantly and display real-time updates for account edits.
11. Backend API Output
> When a GET request is made to the API (e.g., through Postman), it should return a JSON object containing all accounts and their details.
12. Database Storage and Retrieval
> The database should store account information, and the stored details should be retrievable via API calls.
13. Unit Testing for Backend
> The backend functions should be independently tested using pytest to verify they work as expected.
14. Backend Functional Testing
> The backend API routes should undergo functional testing to ensure each route operates correctly using pytest.
15. Pre-deployment Backend Testing
> Before deployment, the backend should automatically undergo testing during the build process. If any tests fail, the deployment process should halt.
16. Pre-deployment Frontend Testing
> The frontend build process should automatically check for errors before deployment. If the build fails, deployment should be prevented.
17. Automated Azure Resource Provisioning
> The Azure infrastructure should be provisioned automatically using Infrastructure-as-Code (IaC) files stored in the infrastructure repository during the project deployment process.
18. Continuous Deployment to Development Environment
> The development environment should automatically be deployed whenever code is pushed to any branch.
19. Automatic UAT Deployment
> The UAT environment should be automatically deployed when a pull request is submitted for merging into the main branch.
20. Main Branch Protection Rules
> The main branch must have branch protection rules in place, requiring a pull request for any merge to take place.

# Non-functional Requirements

## Security 

1. Encryption of Data at Rest and in Transit:
All sensitive data will be encrypted while in transit with the use of HTTPS/TLS 1.2 and at rest with encryption such as AES 256-bit. This secures the confidentiality of user information.
2. Role-based Access Control (RBAC):
Roles will be employed that restrict access to Azure resources and the database. This will make sure that proper access for approved individuals is granted to perform certain activities; this should be more stringent in production.
3. IP Whitelisting and Firewall Rules:
Azure App Service and Azure PostgreSQL: It allows access only to trusted IP addresses through firewall rules, allowing access from within the allowed networks only.
4. MFA for Administrative Access:
MFA on all admin users accessing Azure and sensitive user actions in production should be enabled as an additional layer of security.
5. Regular Security Audits and Vulnerability Scanning
Perform recurring security audits and automated vulnerability scanning using tools like Azure Security Center to find threats early and take mitigation steps before deployment.

## Availability and Reliability

1. App Services' High Availability:
The application should be available for at least 99.95% of the time, according to the SLA provided by Azure. This should be achieved through Azure App Service Availability Zones to ensure resiliency in events such as the failure of a data center. Maintenance windows should be performed during hours of low traffic, which usually comes during after-hours hours - say, 2:00 AM to 4:00 AM local time.
2. PostgreSQL Database Replication:
Workloads that require high data resiliency and availability should use the built-in geo-redundant replication in Azure PostgreSQL Flexible Server for disaster recovery purposes and meet its reliability objective of not failing for a very long time. 
3. Planned Downtime and Maintenance:
Planned maintenance should be carried out during preapproved low-traffic times, such as weekends or at late-night/early morning hours, with prior notification to users, ensuring the overall downtime does not exceed the SLA commitment for Azure services. 4. Fault Tolerance and 4. Automated Failover:
It should automatically fail over to a secondary region on the occurrence of a critical failure. Minimizes downtime and hence ensures continuity, especially in production environments. 
5. Load Balancing and Scalability: The system should implement the use of load balancing to distribute traffic across multiple instances of Azure App Service so that no instance gets overwhelmed with so much incoming traffic and, consequently, goes down. This way, spikes will not bring the system down, and services can be reliable.

## Recoverability

1. Automated Backups for Azure PostgreSQL:
The backups of the Azure PostgreSQL Flexible Server should be automated at least on a day-to-day basis and retained for no less than 7 days to restore data from a point in time in case of failure.
2. Geo-Redundant Backups:
Azure App Service and PostgreSQL database backups need to be geo-redundant so that the system is able to restore data from another geographic location if there is some form of regional disaster.
3. Disaster Recovery Plan with RTO/RPO:
The system should define the Recovery Time Objective of less than 4 hours and Recovery Point Objective of less than 15 minutes to assure minimal data loss and rapid restoration after an outage.
4. Failover Testing:
Failover testing should be conducted on a periodic basis to ensure that in the event of a disaster, the system fails over to the backup environment with minimum loss of data and with minimum possible downtime.
5. Service Restoration with Azure Availability Zones:
Azure App Service shall use Availability Zones for quicker infrastructure failure recoveries by automatically routing the traffic to a healthy zone and ensuring that the system can be restored within the defined limits of SLA.

## Business Continuity

1. Resilience through Redundancy:
The system shall leverage redundant infrastructure across Azure Availability Zones to ensure that in an instance of localized failure, core services continue uninterrupted and do not impact business operations.
2. Incident Response Plan:
There shall be a formal Incident Response Plan in place defining the processes for detection, response, and mitigation related to disasters. The plan should cover well-defined roles and responsibilities so that recovery can happen as quickly as possible with limited business impact.
3. Continuous Monitoring and Alerts:
The solution should grant continuous monitoring through Azure tools like Azure Monitor and Application Insights, among many others. It should also set up real-time alerts that would notify the business well in advance of impending issues before they cause disruption of service.
4. Business Impact Analysis and Regular Drills:
A BIA should be conducted to identify vital business processes, and recover them in order of priority. Regular business continuity exercises must be conducted, ensuring that the organization is indeed prepared to continue the most vital functions in case disasters strike.
5. Data and Application Prioritization:
Prioritize critical data and applications for recovery. Azure Site Recovery needs to make sure that key systems can be brought back online within predefined Recovery Time Objectives so that operations can continue uninterrupted.

## Cost Management

1. Right-size Azure App Service Sizing:
Automatically scale up or down the Azure App Service plan to an appropriate SKU based on demands in traffic, using a lowcost SKU-such as Basic B1 for development environments-and scale to a higher tier only when necessary to keep costs minimal.
2. Database Scaling Based on Usage:
Azure PostgreSQL Flexible Server should be set to automatically scale with demand, maintain Burstable compute tiers during low-traffic periods for cost savings, and only shift when needed for production workloads to the General Purpose or higher tiers. 
3. Monitoring and Control Resource Utilization:
The system shall utilize Azure's Cost Management and Billing tool in tracking usage of resources continuously to set limits on spending to ensure budget variance is not exceeded. Thresholds should be set to alert administrators when such spends reach predetermined levels.
4. Automated Resource Shutdown for Non-production Environments:
Different types of non-production environments, such as development and UAT, will automatically shut down during nonworking hours-nights and weekends-to avoid unnecessary consumptions of resources by utilizing Azure Automation to achieve this.
5. Leverage Reserved Instances for Production:
Production should utilize Azure Reserved Instances for App Services and PostgreSQL to lock in usage over a long period of time, which should be at a lower cost than pay-as-you-go pricing to reduce operational costs.

## System Maintenance and Support

1. Real-time Monitoring by Azure Monitor:
The system shall use Azure Monitor to monitor application performance and resource health in real time, thus allowing administrators to find problems - well in advance - and resolve them quickly without affecting end-users, reducing maintenance time.
2. Application Insights for Diagnostics:
Azure Application Insights integration shall provide the capability for deep insights into application errors, performance bottlenecks, and user behaviors. This will make fast diagnosis and resolution of issues at production against downtime and support effort.
3. Centralized Log Management using Log Analytics:
The system shall leverage Azure Log Analytics, which centralizes the logging across the frontend, backend, and database components of the system to track or troubleshoot errors at production using one dashboard.
4. Automated Alerts and Notifications Automation of alerts in Azure Monitor and Application Insights should be enabled to flag critical system issues, such as resource usage and application failures, to the support team for immediate response. This will minimize manual monitoring time.
5. Scheduled Maintenance Windows: 
The system should, therefore, define regular maintenance windows when patching, updates, and scaling of resources are performed. Such windows will be scheduled during the off-peak hours to make the use of impact on users as minimal as possible, and the overall support effort.

# Software Modeling

## Dataflow Diagram

<img width="499" alt="Screen Shot 2024-10-14 at 11 33 02 PM" src="https://github.com/user-attachments/assets/3368e8c2-6354-4a8f-9149-6fefc9ff6bd2">

## ER Diagram
<img width="308" alt="Screen Shot 2024-10-14 at 11 16 12 PM" src="https://github.com/user-attachments/assets/2cf4cab3-eba3-4ce6-89a7-726558626891">

## Use Case and Sequential Model
<img width="559" alt="Screen Shot 2024-10-14 at 11 48 58 PM" src="https://github.com/user-attachments/assets/c63e0ec5-6861-4e96-ba96-cf4059233e1e">




# Software Quality Assurance (SQA) Requirements: Test Plan

Testing of the IE Bank Account Management System is done using an approach that allows for full coverage of functionalities, reliability, and performance. This approach will be able to identify and resolve problems quickly at different development phases by adopting several testing layers, which include unit-level testing, integration testing that tests the end-to-end functionality, and system integration testing that ensures the integrity of the system when its components interact with each other.

**Major testing activities:**

> **Unit Testing:** Pytest should be employed to test isolated components. Take, for instance, the Account model; it needs to be tested in isolation to ensure that it works as expected.

> **Functional Testing:** This involves the automation of tests to verify if API endpoints return expected results. It ensures that basic create, read, update, and delete operations on accounts are working fine.

> **Integration Testing:** This will actually test how the system components, particularly how APIs talk to the database, work together.

> **User Acceptance Testing:** Real users will execute their tasks in a production-like environment to ensure the system behaves as expected and is friendly for its end users.

**Complementary testing activities:**

> Development and maintenance of automated test suites

> Continuous integration testing, always triggered at every code push via GitHub Actions

> Occasional manual testing to complement automated tests

> Periodic Security and Performance testing

**Testing Tools:**
> **pytest:** for unit and functional testing

> **GitHub Actions:** This is for continuous integration in running tests for each commit

> **Bruno:** API testing and documentation

**Tests to be Conducted**

The tests the IE Bank Account Management System will run are under the following categories so that all critical system features are put under thorough evaluation:

**Unit Tests:**

> * **test_create_account:** The test confirms proper instantiation of the Account model-that fields like name, currency, and country are well set up, an account number is generated, and sets the balance to zero with its default status as "Active."

**Functional Tests:**
> * **Basic Endpoint Tests:**
> > - Root ('/'): This checks for the right response at the root-the correct status code, say 200.
> > -'/skull': This tests if the endpoint returns the expected content and status code

> * **Account Management Tests**
> > - GET /accounts: Checks that all accounts were returned with a status of 200.

> > - POST /accounts: Verifies that creating a new account with valid data returns a status of 200 with correct account details.

> > - GET /accounts/: Verifies getting an account by its ID gets the correct data and status 200

> > - PUT /accounts/: Tests that updating account details works fine and changes remain in the system.

> > - DELETE /accounts/: Tests that accounts can be deleted and are no longer accessible by API calls.

> * **Error Handling Tests**
> > - 404 errors: Test the return of a 404 error status for non-existing paths.

> > - 500 errors: Tests returning a 500 error status for operations on a non-existing account or missing fields, like attempting to create an account with incomplete data.

**Integration tests**

> - API and Database Interaction: Test the interaction of API and PostgreSQL database to ensure there is no hitch in pulling data and updates, hence ascertaining that the system is very ready for real life use scenarios with no integration challenge being experienced.
 
**User Acceptance Testing (UAT):**

> The system will be used in real-life interactions by users to test its usability and functionality. Users will be asked to perform tasks like creating new accounts, retrieving account information, and updating information to ensure that the system behaves as expected in a near-production environment. 

> Any issue, discrepancy, or deviation from expectation shall be noted down for resolution before deployment.

**Automated Testing:**

> - Continuous Integration: Automated test suites will be part of running a GitHub Actions CI pipeline. This ensures that the introduction of new code into the system is tested against the existing set of tests before being integrated into the main code base.




