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
| 1.0      | 29-09-2024 |   Mahir Shahriar| Initial Draft                    |
| 2.0      | 30-09-2024 | Tahsinul Haque Wrudra     | Reviewed and Updated             |
| 3.0      | 02-10-2024 | Tanvir Ahmed Khan | Further Enhancements             |
| 4.0      | 02-10-2024 | Sharjil Khan  | Final Revision and Approval      |
| 5.0      | 10-11-2024 | Tahsinul Haque Wrudra | Updated Functional Requirements |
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
• Platform: Golang, HTML, Vanilla CSS, JS.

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
# 3. Requirements
## 3.1 Functional Requirements

1. **Sign Up:**
   - **As an admin**, I want to create user accounts and assign roles  
     **so that,** users can access relevant features based on their department and responsibilities.  
   - **Confirmation:**
     - When I navigate to the user creation page, I should see input fields for name, email, role, and department.
     - I can assign specific roles (Employee, Sales Group, Purchase Group, Accountant, Corporate) during user creation.
     - Upon submission, the system validates the input and creates the account.
     - Users can log in with their assigned role-based access.
     - If the user’s credentials are already in the system, the admin will receive a notification to use a different name.
     - If the email address entered is invalid (e.g., missing "@" or domain), the system will display an error message and prompt the admin to enter a valid email.
     - If the name entered already exists in the system, the system will notify the admin to choose a unique name for the user.
     - If the role selected during user creation is not valid (e.g., a non-existing role), the system will display an error message indicating the invalid role selection.
     - If the department field is left empty, the system will notify the admin to specify a department before submitting the form.
     - If the user is being created with an email already assigned to another role, the system will prompt the admin to reassign the user to a different email or modify the existing email address.
     - If any required fields (name, email, role) are left blank, the system will highlight the empty fields and prevent form submission until all mandatory information is provided.
     - If the password entered does not meet the required strength (e.g., minimum characters, a mix of letters and numbers), the system will show a password strength warning and prevent the account from being created until the requirements are met.
     - If the user has a role that conflicts with the department (e.g., Sales role in HR department), the system will warn the admin and suggest assigning a suitable department for that role.

2. **Log In:**
   - **As a user**, I want to log in to my account  
     **so that,** I can access the modules and features assigned to my role.  
   - **Confirmation:**
     - When I navigate to the login page, I should see input fields for username and password.
     - After entering credentials, the system authenticates my identity and role.
     - Based on my role, I am redirected to the relevant dashboard (e.g., Admins to the admin panel, Sales Group to sales management).
     - If credentials are incorrect, an error message appears indicating login failure.
     - If it is my first time logging in after the admin created the account, I am asked to set up a password.
     - If I forget my password, there is a "Forget Password" option. The admin can reset it, and I can set a new password during my next attempt.
     - If I enter the wrong username or password more than three times in a row, the system will lock my account temporarily and display a message advising me to try again later or contact the admin.
     - If the username is not found in the system, the system will display an error message indicating that the username is incorrect or does not exist.
     - If the password entered does not match the one associated with the account, the system will display an error message indicating an incorrect password.
     - If the account is disabled or inactive, the system will display a message stating that the account is inactive, and prompt the user to contact the admin for assistance.
     - If I attempt to log in with an account that is already logged in from another session, the system will either log out the previous session or prompt me with a warning that my login will override the previous session.
     - If the "Forget Password" option is selected, the system will prompt the user to enter the registered email address, then send a password reset link to the email if it matches an existing user.
     - If I try to log in with incomplete or empty username/password fields, the system will highlight the fields and prompt me to enter both username and password before attempting to log in again.

3. **Access Role-Based Dashboard**  
   - **User Story:**  
     As a user, I want to access my dashboard based on my role (e.g., Admin, Sales Representative, Accountant, HR Manager) so that I can view and manage my tasks and responsibilities.  
   - **Confirmation:**  
     - When a user logs in, the system identifies their role and displays a dashboard customized to that role:
       - **Admin:** Displays an overview, including financial reports, sales performance, user management, and system analytics.
       - **Sales Representative:** Shows customer management tools, sales order updates, and pending leads.
       - **Accountant:** Shows financial summaries, accounts payable/receivable, and transaction records.
       - **HR Manager:** Shows employee attendance, leave requests, and team performance analytics.
     - If a user tries to access a section not assigned to their role, the system denies access and displays a message: “You do not have permission to access this section.” An option to “Request Access” is provided, which notifies an Admin for approval.
     - If the dashboard fails to load data, the system attempts to reload up to three times and, if unsuccessful, notifies the user to try again later.

4. **Manage General Ledger**  
   - **User Story:**  
     As a user, I want to check all my financial transactions by account type (revenue, expenses, assets, liabilities) so that I can have a detailed analysis of my business’s financial condition.  
   - **Confirmation:**  
     - Users can input financial transactions by specifying the date, account type, and amount, and the system categorizes each transaction by account type, updating the general ledger automatically.
     - Users can view, edit, or delete any transaction, with each update automatically recalculating the general ledger.
     - The system ensures that every transaction has balanced debits and credits.
     - If any required fields (e.g., date, amount, account type) are missing, the system highlights the missing fields in red and prompts the user to complete the form before submission.
     - The system displays an error message if an entry results in an unbalanced ledger and provides an option for the user to review the transaction details.
     - The system prevents transactions with invalid account types and displays a list of valid options if an invalid entry is detected.
     - If the user enters a future date for a past transaction, the system prompts them to confirm the date.

5. **Manage Accounts Payable**  
   - **User Story:**  
     As a user, I want to manage my outstanding bills and payments so that I can track my business’s liabilities and avoid late payments.  
   - **Confirmation:**  
     - Users can input bill details, such as supplier, bill amount, due date, and reference number, to manage outstanding liabilities.
     - Users can mark bills as paid, specifying the payment method and date, which updates the system accordingly.
     - A report can be generated showing paid and unpaid bills for tracking purposes.
     - If the user tries to enter a bill with an existing reference number, the system displays a message: “A bill with this reference number already exists. Please review.”
     - If any required bill details (e.g., due date, supplier) are missing, the system prompts the user to enter the missing information.
     - The system prevents submission of bills with due dates that are in the past and prompts the user to confirm the date.

6. **Manage Accounts Receivable**  
   - **User Story:**  
     As a user, I want to manage my customer payments efficiently so that I can ensure my business receives all due payments on time.  
   - **Confirmation:**  
     - Users can input customer payment details, including customer name, amount, due date, and invoice number.
     - The system tracks due payments, notifying the user of upcoming due dates and overdue payments.
     - Users can mark invoices as paid, providing payment details. This updates the receivables balance and generates a receipt for the customer.
     - Users can generate a report displaying received and pending payments.
     - If any required details (e.g., customer name, amount) are missing when entering an invoice, the system prompts the user to complete the missing information.
     - If the user attempts to mark an invoice as paid without entering payment details, the system prompts for the missing payment information.
     - The system displays a message if an invoice with the same invoice number already exists and prevents duplicate entries.
     - The system prompts the user to confirm if an incorrect due date is detected (e.g., a due date before the invoice date).

7. **Generate Financial Reports**  
   - **User Story:**  
     As a user, I want to generate financial reports automatically so that I can check my company’s profit and loss at any time.  
   - **Confirmation:**  
     - The system generates financial reports, including profit and loss statements, balance sheets, and cash flow summaries.
     - Users can select a reporting period (e.g., monthly, quarterly, yearly) to customize their report.
     - Reports are available for viewing and download in PDF format.
     - Reports include revenue, expenses, assets, and liabilities for the selected period.
     - If no financial data is available for the selected period, the system displays a message indicating the absence of data.
     - If the report covers an extensive period and is too large to process, the system suggests either narrowing the timeframe or generating a summary version.
     - If the PDF download fails, the system provides options to retry or have the report sent via email.
     - If a formatting error is detected in the report, the system regenerates the report and displays it correctly.

8. **Product Information Management**  
   - **User Story:**  
     As a user, I want to manage my product inventory so that I can maintain current and well-organized product information.  
   - **Confirmation:**  
     - The system shall store product information in a dedicated Products Section.
     - The system shall allow the addition of new products to the inventory.
     - The Admin and Sales Team can modify existing product information.
     - The system shall support uploading product details in bulk using CSV files.
     - Users can remove products from the database, while keeping removed product information accessible in previous purchase records and orders.
     - If a new product is added, the system will prompt the user to fill in required fields (e.g., product name, description, price, stock quantity, and category) before saving the product details.
     - If a user attempts to add a product with missing or invalid data (e.g., missing product name or invalid price), the system will alert the user to correct the errors before submission.
     - If an existing product is modified, the system will update all relevant records (e.g., inventory, orders, product listings) to reflect the changes.
     - If the user uploads a CSV file with invalid data (e.g., missing columns or incorrect formats), the system will reject the file and prompt the user with an error message, indicating the specific issue.
     - If a product is removed, the system will ask for confirmation before deleting it and provide an option to archive the product information for future reference (e.g., for reporting or auditing purposes).
     - If a product is removed from the database, the system will ensure that all associated orders, sales, or inventory records retain the product’s details for historical reference.
     - If a product is out of stock, the system will automatically update the product status to "Out of Stock" and notify the relevant departments (e.g., Sales, Procurement).
     - If the product’s price or details are changed, the system will notify users who have active orders for that product, so they can review the updated pricing or details before proceeding.
     - If the user uploads product data in bulk and encounters any issues (e.g., missing fields, invalid data), the system will generate a report with the errors to guide the user in correcting the issues.
     - If the user tries to delete a product that is associated with active orders or purchase histories, the system will alert the user to handle dependencies before deletion is allowed.

9. **Stock and Financial History Tracking**  
   - **User Story:**  
     As a user, I want to track my stock and financial history so that I can manage my stock levels and review transaction records related to products.  
   - **Confirmation:**  
     - The system shall track purchase records for all products.
     - The system shall automatically update stock levels when a sale or purchase is made.
     - The system shall store the financial transaction history for each product.
     - Real-time notifications will be provided for stock updates.
     - The system shall generate automated notifications for low-stock products.
     - If a sale or purchase transaction is recorded, the system will automatically adjust the stock levels based on the quantity bought or sold.
     - If the stock level for a product reaches a predefined threshold (e.g., minimum stock level), the system will send an automatic low-stock notification to the relevant users (e.g., inventory manager).
     - If a user attempts to manually update stock levels, the system will prompt for confirmation before making the changes and ensure the new stock levels do not conflict with recorded transactions.
     - If a purchase or sale transaction is invalid (e.g., insufficient stock for sale), the system will reject the transaction and provide an error message indicating the issue.
     - If a product is marked as discontinued or out of stock, the system will ensure that no further sales are processed for that product, but will retain purchase and transaction history for future reference.
     - If the financial transaction history for a product is updated (e.g., price change, cost adjustment), the system will automatically log the change and update the financial records accordingly.
     - If a user searches for product history, the system will retrieve the full transaction history (sales, purchases, returns, etc.) and display it in a detailed, chronological order.
     - If the stock update causes a discrepancy in financial records (e.g., mismatch between stock levels and transaction history), the system will flag the issue and prompt the user to review the relevant entries.
     - If a product’s transaction history is modified (e.g., correction to an invoice), the system will ensure that the changes are reflected in both the stock levels and financial records, maintaining consistency across all records.
     - If the system detects low stock levels, it will provide real-time notifications to the inventory manager or relevant staff to prompt restocking actions.
     - If a product has multiple transactions (sales, purchases, returns), the system will provide a comprehensive history that includes the date, quantity, transaction type (sale, purchase, return), and financial details (price, cost).
     - If stock levels are updated due to manual entry, the system will automatically log the user's action and store the reason for the change (e.g., stock correction, manual override).

10. **Product Classification**  
    - **User Story:**  
      As a user, I want to classify and arrange my products according to brand or season so that I can better manage my inventory.  
    - **Confirmation:**  
      - The system shall support product categorization by season and brand.
      - Sellers can sort products based on season or brand for easier management.
      - The system shall support season and brand-wise retrieval of product and order information.
      - If a product does not belong to any specific season or brand, the system will prompt the user to assign it to a category or flag it as uncategorized.
      - If a product is categorized under multiple seasons or brands, the system will allow for multiple classifications and will ensure proper tracking for both.
      - If the seller tries to filter or sort products by an invalid season or brand (e.g., non-existing category), the system will display an error message and prompt the user to select valid options.
      - If a product's season or brand is updated, the system will automatically update the product’s classification across all relevant modules (e.g., inventory, sales orders) to maintain consistency.
      - If a new season or brand is added to the system, the system will allow the user to assign products to the new category without disrupting existing data.
      - If a seller attempts to delete a season or brand that is currently in use (e.g., has associated products or orders), the system will prevent the deletion and notify the user that the category is in use.
      - If a product's season or brand information is left blank during product creation or update, the system will prompt the user to specify a season or brand before saving the product details.
      - If a user retrieves products by season or brand, the system will display a message showing the number of products retrieved, ensuring the user understands how many products fall under the selected category.

11. **Warehouse Operations Management**  
   - **User Story:**  
     As a user, I want to oversee warehouse operations so that I can effectively store and distribute goods from the proper warehouse.  
   - **Confirmation:**  
     - The product information will be saved and categorized by the system according to the warehouse where they are kept.
     - The system shall track product capacity for each warehouse.
     - When a customer places an order, the system will record and deliver information about the customer's and the warehouse's locations.
     - The system shall store shipment and purchase details for the company.
     - If a product is out of stock in a specific warehouse, the system will notify the warehouse manager and suggest checking other warehouse locations for availability.
     - If the warehouse capacity is exceeded (e.g., maximum stock threshold), the system will alert the admin or warehouse manager to either clear space or order more storage.
     - If a product is transferred from one warehouse to another, the system will update both the source and destination warehouse records and track the transfer details.
     - If the product information in the warehouse (e.g., price or description) is updated, the system will notify all relevant departments (e.g., Sales, Procurement) to reflect the changes in their respective areas.
     - If a product is nearing its expiration date (in case of perishable goods), the system will flag the product and notify the warehouse manager for prioritization or clearance.
     - If there is a discrepancy in the recorded stock quantity (e.g., during an inventory audit), the system will prompt the user to conduct a physical inventory check and update the stock levels accordingly.
     - If a shipment or purchase is delayed, the system will alert the warehouse manager and update the order status for the affected customer.
     - If an incorrect or damaged product is detected during the order fulfillment process, the system will prompt the warehouse staff to initiate a return or exchange procedure.

12. **Customer Database Management**  
   - **User Story:**  
     As a user, I want to see a detailed customer database so that I can manage customer information and get order history.  
   - **Confirmation:**  
     - When I go to the customer management page, I should see a list of customers with options to view, add, edit, or delete customer details.
     - When adding a new customer, I can input details such as customer name, contact information, and optional fields like a unique Customer ID or Membership ID.
     - Upon submission, the system validates the data to ensure all required fields are completed and that contact information is correctly formatted. If valid, the data is saved in the database.
     - I can search for specific customers and view their complete profile, including basic information, past transactions, and communication history.
     - The system allows updating or deleting customer information with confirmation prompts to prevent accidental changes.
     - If I try to enter a customer with incomplete or invalid information, the system should provide error messages indicating the incorrect fields and suggestions to correct the input.
     - If I attempt to delete a customer linked to existing orders or invoices, the system should prompt a warning and prevent deletion until dependencies are resolved, offering options such as archiving the profile instead.
     - When editing a customer’s profile, I should be able to modify any field, including name, contact information, and membership ID, with data validation checks applied on submission to ensure data accuracy.
     - If I try to enter duplicate customer information (e.g., same name and contact details as an existing customer), the system should prompt me to confirm if I wish to create a new profile or merge with the existing one.
     - When viewing a customer’s order history, I should see details for each transaction, including order date, items purchased, total amount, and order status. I should be able to click on each order to view comprehensive details.
     - If I attempt to update the contact information to an invalid format (e.g., incorrect email or phone number format), the system should display an error message and prevent saving until the information is corrected.
     - When searching for a customer, I should have options to filter by criteria such as name, Customer ID, or contact information. The results should update dynamically based on the search criteria.
     - If I perform a bulk deletion of multiple customer records, the system should confirm the action for each customer and check for any dependencies before allowing deletion.
     - The system should log each action taken on a customer profile, such as creation, updates, or deletion, and allow authorized users to view this action history.
     - When updating sensitive information, such as a customer’s membership status or loyalty points, the system should prompt a confirmation to ensure the changes are intentional.
     - If I attempt to add a customer profile without an order history, the system should allow it, but if there’s an attempt to delete a customer without any orders, it should prompt to confirm if I want to remove this record permanently.
     - If I try to access restricted customer information or perform an unauthorized action (e.g., deleting a customer without permission), the system should display an access error message and prevent the action.
     - I should receive a confirmation message every time a new customer is added successfully, a profile is updated, or a deletion is completed, summarizing the action taken.
     - If I make changes to an order within a customer's profile, such as adjusting the order status or total amount, the system should prompt for confirmation and require a reason for the adjustment, which is then logged for future reference.
     - When viewing communication history within a customer profile, I should be able to see the type of communication (e.g., email, phone call, SMS), date, and content summary, with a confirmation option to archive or delete individual records.
     - When archiving a customer instead of deleting them, the system should prompt a confirmation and explain that archiving will restrict their profile from appearing in standard searches but retain their data for record-keeping.
     - If the system encounters an error while processing customer data (e.g., database issue), it should display an error message and provide options for troubleshooting or retrying the action.

13. **Invoice Generation**  
   - **User Story:**  
     As a user, I want to make invoices based on sales orders so that I can send them to customers for payment.  
   - **Confirmation:**  
     - When I go to the invoicing dashboard, I should be able to make an invoice by selecting an existing sales order from the list.
     - The system generates the customer details, order items, item prices, taxes, and totals into the invoice template automatically.
     - I can review and modify invoice details, such as adding discounts or adjusting quantities, before finalizing the invoice.
     - Once finalized, the system generates a PDF or electronic invoice with a unique invoice number for tracking purposes.
     - The system stores the invoice in the customer’s order history and marks the associated sales order as "invoiced" for future reference.
     - If I try to make an invoice for an incomplete or unpaid sales order, the system restricts the action and provides an error message explaining the reason.
     - The system should display a preview of the invoice before finalization, allowing me to verify the details visually.
     - If I attempt to make multiple invoices for the same sales order, the system should prompt a warning and prevent duplicate invoices unless specifically allowed for adjustments.
     - I should be able to select and apply different tax rates or exemptions based on customer location or order type within the invoice template.
     - When generating the PDF or electronic invoice, the system should ensure all fields, including customer information, item details, totals, and payment terms, are formatted correctly.
     - I should have an option to send the finalized invoice directly to the customer’s email from within the system, with a customizable email message template.
     - The system should allow me to set a due date and payment terms (e.g., Net 30, COD) on the invoice, and display these terms clearly in the generated PDF.
     - The system should log the invoice creation date and any modifications made, allowing for an audit trail in case of future disputes or adjustments.
     - If I attempt to generate an invoice in a currency different from the customer’s preferred currency, the system should provide a warning and suggest a currency conversion if applicable.
     - If the total amount in the invoice is below a minimum threshold or exceeds a set limit, the system should prompt a confirmation before finalizing to ensure accuracy.
     - I should be able to apply partial payments to the invoice if required, with the system updating the outstanding balance and storing payment history.
     - If I cancel or delete an invoice after it has been generated, the system should prompt me for confirmation and record the action in the customer’s order history with the cancellation reason.
     - When finalizing the invoice, the system should validate that all mandatory fields (e.g., customer address, item descriptions, tax rates) are completed; if any fields are missing, the system should provide error messages and prevent finalization.
     - The system should support multiple templates for invoice formatting, allowing me to select a format that suits specific business requirements.
     - If the invoice is overdue, the system should provide options to send automated reminders to the customer or flag the invoice as overdue in the customer’s profile.
     - The system should allow exporting the invoice data to a CSV or other file format for reporting and accounting purposes.

14. **Attendance Tracking**  
   - **User Story:**  
     As a user, I want to track employee attendance, including check-in and check-out times, so that I can monitor employee punctuality and working hours accurately.  
   - **Confirmation:**  
     - When I go to the attendance tracking page, I should see options to manually input or view employee check-in and check-out times.
     - The system should have the option to automatically record check-in and check-out based on configured settings, such as biometric scanners or employee badges.
     - The system calculates total working hours for each employee and highlights any discrepancies or missing entries.
     - If I try to submit attendance data with missing or incorrect information, the system should provide an error message indicating the problem.
     - I should be able to view attendance reports filtered by criteria such as employee name, department, or specific time periods.
     - If an employee arrives late or leaves early, the system flags the record and provides a notification to the manager.
     - The system should show a prompt if an employee forgets to check in or check out, reminding them to complete their attendance record.
     - If an employee’s total working hours exceed a preset limit, the system should send a notification to the manager for review.
     - The system should provide detailed logs of all attendance data changes, including who made the change and when.
     - I should have an option to correct or amend attendance records, with a reason logged for audit purposes.

15. **Leave Management**  
   - **User Story:**  
     As a user, I want to manage employee leave requests so that I can ensure proper scheduling and track available leave balances.  
   - **Confirmation:**  
     - When I go to the leave management page, I should be able to view and manage all pending, approved, and rejected leave requests.
     - Employees can submit a leave request specifying the type (e.g., vacation, sick leave), dates, and a reason for leave.
     - Upon submission, the system validates the request and updates the employee’s available leave count.
     - If the manager rejects the leave request, the system sends a notification to the employee, including the reason for rejection.
     - The system allows employees to check the status of their leave requests and view a history of all previous leaves taken.
     - Managers can view all leave requests, filter them by status or employee, and approve or reject them.
     - If an employee’s leave balance is insufficient for the requested dates, the system should display an error message and prevent submission.
     - The system should generate reports on leave usage, including trends and remaining balances for each employee.
     - If I attempt to delete or modify a leave request after approval, the system should prompt a warning and log the reason for the change.
     - The system should notify employees and managers of upcoming leaves and provide reminders as the leave date approaches.
     - I should be able to define leave policies, such as maximum consecutive leave days and carry-over rules, which the system enforces automatically.
     - If there is a conflict, such as multiple employees in the same department requesting overlapping leave, the system should flag this and notify the manager.


## 3.2 Non-Functional Requirements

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
