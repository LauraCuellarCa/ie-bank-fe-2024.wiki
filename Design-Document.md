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