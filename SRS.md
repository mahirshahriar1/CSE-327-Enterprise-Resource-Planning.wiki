# Software Requirements Specification for Enterprise Resource Planning (ERP)

### Prepared by:
- **Tanvir Ahmed Khan** - 2131491642
- **Sharjil Khan** - 2131861642
- **Tahsinul Haque Wrudra** - 2131252642
- **Mahir Shahriar Tamim** - 2131377642

#### North South University  
**Software Engineering (CSE - 327)**  
30 September 2024

## Contents
- [Revision History](#revision-history)
- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose)
  - [1.2 Intended Audience](#12-intended-audience)
  - [1.3 Intended Use](#13-intended-use)
  - [1.4 Product Scope](#14-product-scope)
  - [1.5 Risk Definition](#15-risk-definition)
- [2. Overall Description](#2-overall-description)
  - [2.1 User Classes and Characteristics](#21-user-classes-and-characteristics)
  - [2.2 User Needs](#22-user-needs)
  - [2.3 Operating Environment](#23-operating-environment)
  - [2.4 Constraints](#24-constraints)
  - [2.5 Assumptions](#25-assumptions)
- [3. Requirements](#3-requirements)
  - [3.1 Functional Requirements](#31-functional-requirements)
  - [3.2 Non-Functional Requirements](#32-non-functional-requirements)
- [4. Appendices](#4-appendices)
  - [Appendix A: Glossary](#appendix-a-glossary)


---

##  Revision History

| Revision | Date       | Author(s)             | Description                      |
|----------|------------|-----------------------|----------------------------------|
| 1.0      | 28-09-2024 |   Sharjil Khan        | Initial Draft                    |
| 2.0      | 29-09-2024 | Tanvir Ahmed Khan     | Reviewed and Updated             |
| 3.0      | 29-09-2024 | Tahsinul Haque Wrudra | Further Enhancements             |
| 4.0      | 30-09-2024 | Mahir Shahriar Tamim  | Final Revision and Approval      |

---

# 1. Introduction
The Enterprise Resource Planning (ERP) system is designed to provide a seamless integration of various business operations such as finance, human resources, sales, and inventory management. By leveraging a role-based access approach, the ERP system ensures that users only interact with the relevant features and data specific to their responsibilities.

## 1.1 Purpose
The ERP system aims to streamline business processes across various departments, allowing admins to manage user roles and access controls, employees to perform their day-to-day tasks, and directors to gain insights into overall business performance. Each user’s experience is tailored based on their role, enhancing productivity and ensuring secure access to relevant data.

## 1.2 Intended Audience
- Developers
- Project Testers
- Marketing Department

## 1.3 Intended Use
- **For Developers**: This SRS enables developers to grasp the project's essence effortlessly, determine which areas demand greater attention, identify aspects requiring enhancement, and explore potential avenues for integrating new features or functionalities in future updates.
- **For Project Testers**: Utilizing this SRS, testers can methodically assess the software in alignment with specified requirements. This structured approach streamlines testing by providing testers with clear indications of where to focus their efforts and what errors or bugs to scrutinize.
- **Marketing Department**: The Marketing Department can utilize this SRS to gain insights into the project's promotional aspects, understand its features, and comprehend how these features will benefit clients or users.

## 1.4 Product Scope
The Cloud-Based ERP System is a web application developed to simplify and enhance various business processes, like HR, finance, inventory management, and customer relationships. The system is designed to be flexible, secure, and easy to use, offering different features to suit the needs of admins, employees, and customers.

**Benefits of this web application:**
- **User Management**: Create and manage accounts with role-based access control.
- **Role-Based Login**: Secure login and personalized dashboards based on user roles.
- **Financial Management**: Track financial transactions through general ledger, manage accounts payable or receivable, and generate financial reports.
- **Inventory Management**: Manage product stock, warehouse operations, and product categorization.
- **CRM**: Handle customer data, generate invoices, and track customer interactions.
- **HRM**: Track employee attendance and manage leave requests.

**Objectives:**
- Bring all essential business functions into one unified platform.
- Help managers and admins streamline their daily tasks and generate useful reports.
- Give employees easy access to the services and information they need.

**Goals:**
- Boost efficiency across the board by automating manual tasks.
- Provide secure access to sensitive business data based on user roles.
- Offer powerful analytics and reports to help make informed business decisions.

## 1.5 Risk Definition
- **Network Stability**: If the network is unstable, users may experience disruptions in accessing real-time data.
- **Data Security**: The system handles sensitive business data, so it must adhere to strict security protocols like encryption and role-based access control to prevent breaches.
- **Server Congestion**: High user traffic may lead to server congestion, causing delays in system response.

# 2. Overall Description

## 2.1 User Classes and Characteristics
The system will serve multiple user classes, each with different roles and responsibilities:
- **Admins:** Responsible for handling the entire system, including creating users, managing roles, and overseeing all system operations. They have the highest level of access.
- **Employees:** Regular staff members who have limited access based on their specific functions in the organization (e.g., sales, finance, HR).
- **Other Roles:** Reserved for specific user groups such as Sales, Purchase, and Accounting teams, granting them access to relevant sections of the platform.

## 2.2 User Needs
- **Admins:** Need robust tools to create and manage user accounts, assign roles, and monitor overall system performance.
- **Employees:** Require access to tailored tools and modules specific to their roles (e.g., customer management systems for Sales staff, financial tools for Accountants, HR management tools for HR staff).
- **All Users:** Expect a secure sign-in and sign-out process, along with role-based dashboards that ensure proper access control over sensitive information, enhancing overall security.


## 2.3 Operating Environment
Operating environment for the ERP System is as listed below.
• Operating system: Any kind of OS which supports browsing.
• Database: PostgreSQL.
• Platform: Golang, ReactJS Framework.

## 2.4 Constraints
- **Development timeline:**:  2 months.
- **Development language:**: Golang and Javascript.
- **Operating environment:**:  Windows and Linux.


## 2.5 Assumptions
- All users will have basic proficiency in using web-based systems and adhere to their assigned roles.
- The system will integrate with external services like payment gateways (e.g., Stripe) and notification services.
- Users are expected to have stable internet access and up-to-date browsers.
- Regular maintenance and updates will occur without significant system downtime.

---

## Functional Requirements

**1. Sign Up:**  

   **As an admin**, I want to create user accounts and assign roles  
   **so that,** users can access relevant features based on their department and responsibilities.  
   **Confirmation:**
   - When I navigate to the user creation page, I should see input fields for name, email, role, and department.
   - I can assign specific roles (Employee, Sales Group, Purchase Group, Accountant, Corporate) during user creation.
   - Upon submission, the system validates the input and creates the account.
   - Users can log in with their assigned role-based access.
   - If the user’s credentials are already in the system, the admin will receive a notification to use a different name.

**2. Log In:**  

   **As a user**, I want to log in to my account  
   **so that,** I can access the modules and features assigned to my role.  
   **Confirmation:**
   - When I navigate to the login page, I should see input fields for username and password.
   - After entering credentials, the system authenticates my identity and role.
   - Based on my role, I am redirected to the relevant dashboard (e.g., Admins to the admin panel, Sales Group to sales management).
   - If credentials are incorrect, an error message appears indicating login failure.
   - If it is my first time logging in after the admin created the account, I am asked to set up a password.
   - If I forget my password, there is a "Forget Password" option. The admin can reset it, and I can set a new password during my next attempt.

**3. Dashboard (Role-Based Access):**  

   **As a user**, I want to access my dashboard based on my role (e.g., Admin, Sales Representative, Accountant, HR Manager)  
   **so that,** I can view and manage my tasks and responsibilities.  
   **Confirmation:**
   - When I log in, the system displays a dashboard tailored to my role.
   - The Admin's dashboard shows an overview of the entire system, including financial reports, sales reports, and user management.
   - A Sales Representative’s dashboard includes customer management and sales order updates.
   - An Accountant’s dashboard shows financial summaries, including accounts payable/receivable.
   - An HR Manager’s dashboard displays employee attendance and leave requests.
   - If a user tries to access sections not assigned to them, the system denies access and displays an appropriate message.

**4. General Ledger:**  

   **As a user**, I want to check all my financial transactions by account type (revenue, expenses, assets, liabilities)  
   **so that,** I can have a detailed analysis of my business’s financial conditions.  
   **Confirmation:**
   - User can input financial transactions, specifying the date, account type, and amount.
   - The system categorizes transactions and updates the general ledger automatically.
   - User can view, edit, or delete transactions.
   - The system ensures debits and credits are balanced for every transaction.
   - If the user inputs incomplete or invalid transaction details (e.g., missing amount or account type), the system prompts for corrections before saving.
   - If a transaction results in an unbalanced ledger, the system notifies the user to review the entries.

**5. Accounts Payable Management:**  

   **As a user**, I want to manage my outstanding bills and payments  
   **so that,** I can track my business's liabilities and avoid late payments.  
   **Confirmation:**
   - User can input bill details, including supplier, bill amount, due date, and reference number.
   - User marks bills as paid and specifies the payment method and date.
   - User can generate a report of paid and unpaid bills.
   - If the user inputs incomplete or incorrect bill details (e.g., wrong due date), the system alerts the user to correct the errors.

**6. Accounts Receivable Management:**  

   **As a user**, I want to manage my customer payments efficiently  
   **so that,** I can ensure my business receives all due payments on time.  
   **Confirmation:**
   - User can input details such as customer name, amount, due date, and invoice number.
   - The system tracks due payments and sends reminders to the user.
   - User marks invoices as paid and provides payment details.
   - The system updates the receivables balance and generates a receipt for the customer.
   - User can generate a report of received and pending payments.
   - If the user inputs incomplete invoice details (e.g., missing customer name), the system alerts the user.
   - If the user tries to mark an invoice as paid without entering payment details, the system requests additional input.

**7. Financial Reporting:**


  **As a user**,  I want to generate financial reports automatically  
  **so that,** I can check my company's profit and loss at any time.  
  **Confirmation:**
  - The system automatically generates financial statements.
  - User can select the reporting period (monthly, quarterly, yearly).
  - User can view or download reports in PDF format.
  - The reports include revenue, expenses, assets, etc.

**8. Product Information Management:**  

   **As a user**, I want to manage my product inventory  
   **so that,** I can maintain current and well-organized product information.  
   **Confirmation:**
   - The system shall store product information in a dedicated Products Section.
   - The system shall allow the addition of new products to the inventory.
   - The Admin and Sales Team can modify existing product information.
   - The system shall support uploading product details in bulk using CSV files.
   - Users can remove products from the database, while keeping removed product information accessible in previous purchase records and orders.

**9. Stock and Financial History Tracking:**  

   **As a user**, I want to track my stock and financial history  
   **so that,** I can manage my stock levels and review transaction records related to products.  
   **Confirmation:**
   - The system shall track purchase records for all products.
   - The system shall automatically update stock levels when a sale or purchase is made.
   - The system shall store the financial transaction history for each product.
   - Real-time notifications will be provided for stock updates.
   - The system shall generate automated notifications for low-stock products.

**10. Product Classification:**  

   **As a user**, I want to classify and arrange my products according to brand or season  
   **so that,** I can better manage my inventory.  
   **Confirmation:**
   - The system shall support product categorization by season and brand.
   - Sellers can sort products based on season or brand for easier management.

**11. Warehouse Operations Management:**  

  **As a user**, I want to oversee warehouse operations  
  **so that,** I can effectively store and distribute goods from the proper warehouse.  
  **Confirmation:**
  - The product information will be saved and categorized by the system according to the warehouse where they are kept.
  - The system shall track product capacity for each warehouse.
  - The orders will be shipped from the warehouse that is closest to the consumer, depending on their location.
  - When a customer places an order, the system will record and deliver information about the customer's and the warehouse's locations.
  - The system shall store shipment and purchase details for the company.

**12. Customer Database Management:**  

  **As a user**, I want to see a detailed customer database  
  **so that,** I can manage customer information and get order history.  
  **Confirmation:**
  - When I go to the customer management page, I should see a list of customers with options to view, add, edit, or delete customer details.
  - When adding a new customer, I can input details such as customer name, contact information, and order history.
  - Upon submission, the system validates the data and saves it in the database.
  - I can search for specific customers and view their complete profile, including past transactions and communications.
  - The system allows updating or deleting customer information with confirmation prompts.
  - If I try to enter a customer with incomplete or invalid information, the system should provide error messages and suggestions to correct the input.
  - If I attempt to delete a customer linked to existing orders or invoices, the system prompts a warning and prevents deletion until dependencies are resolved.

**13. Invoice Generation:**  

  **As a user**, I want to make invoices based on sales orders  
  **so that,** I can send them to customers for payment.  
  **Confirmation:**
  - When I go to the invoicing dashboard, I should be able to make an invoice by selecting an existing sales order from the list.
  - The system generates the customer details, order items, prices, taxes, and totals into the invoice template.
  - I can review and modify invoice details before finalizing.
  - Once finalized, the system generates a PDF or electronic invoice.
  - The system stores the invoice in the customer’s order history for future reference.
  - If I try to make an invoice for an incomplete or unpaid sales order, the system restricts the action and provides an error message.

**14. Attendance Tracking:**  

  **As a user**, I want to track employee attendance, including check-in and check-out times  
  **so that,** I can monitor employee punctuality and working hours accurately.  
  **Confirmation:**
  - User can input employee check-in and check-out times manually, or the system can automatically record them (optional).
  - The system calculates total working hours of each employee.
  - User can view the periodical attendance reports.
  - User can flag any irregularities like late arrivals or early departures.
  - A missing information prompt is shown when an employee forgets to check in or check out.
  - If an employee's working hours exceed a specific limit, a notification will be shown.

**15. Leave Management:**  

  **As a user**, I want to manage employee leave requests  
  **so that,** I can ensure proper scheduling and track available leave balances.  
  **Confirmation:**
  - User can submit leave requests specifying the type of leave (vacation, sick leave, etc.), start and end dates, and reason.
  - The system automatically updates the employee's leave count and notifies the manager for approval.
  - User can view the status of their leave requests.
  - If the manager rejects a request, the system provides a reason and notifies the employee for further action.



## Non-Functional Requirements

**1. Performance Requirement**
- Response to any user interactions should be completed within 3 seconds.
- The system should have the capability of handling up to 100 concurrent users without performance degradation.

**2. Security Requirement**
- User authentication should be enforced through a secure login process.
- Sensitive information (e.g., passwords, financial data) must be encrypted in the database.
- User roles should restrict access to confidential information based on the principle of least privilege.

 **3. Usability Requirement**
- The system should have an intuitive user interface that facilitates user interactions without extensive training.
- Help documentation should be easily accessible from any part of the application.

 **4. Scalability Requirement**
- The system should be designed to accommodate future growth in user count and feature expansion.
- The architecture should allow for easy integration of additional modules or functionalities.

--- 
# 4. Appendices

## Appendix A: Glossary

- **SRS**: A Software Requirements Specification (SRS) is a description of a software system to be developed. The SRS lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide for optimal interaction.

- **ERP**: Enterprise Resource Planning (ERP) is a software system that integrates various business processes and functions, such as finance, human resources, supply chain, and customer relationship management. ERP systems streamline operations, improve efficiency, and provide real-time data to support decision-making across an organization.
