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

#Infrastructure Architecture Design
![](https://www.imghippo.com/i/USt8N1728922602.png)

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

Release Strategy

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




