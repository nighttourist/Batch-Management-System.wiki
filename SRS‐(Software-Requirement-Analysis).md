# Department Management System
Created by `SA` `AS` `NR` `RH` `SH` `TL`

September 2024

# **Chapter 1: Introduction**
 ## 1.1 Purpose 

The purpose of the Batch Management System project is to streamline batch-related operations and communication within the Department of Computer Science and Engineering at Jahangirnagar University. It aims to facilitate efficient management of student batches, including the distribution of notices, resource sharing, and communication between Class Representatives (CRs), faculty, and students. The system will ensure timely dissemination of important information, improving overall coordination and collaboration within the department. Additionally, it enhances user management and provides tools for department-specific resource sharing. The system is designed to be user-friendly and secure, addressing the department's operational needs.

## 1.2 Intended Audience
#


## 1.3 Intended Use
#
### 1.3.1 Administrators
#
## 1.4 Product Scope
#
# **Chapter 2: Overall Description**
#
## 2.1 User Classes and Characteristics
#
## 2.2 Operating Environment
#
# Chapter 3: Requirements
#
##  3.1 Functional Requirements
#
###  3.1.1 Send Notices for Batch Updates

As a Class Representative (CR) or Admin,
I want to send notices about batch updates, such as exams, class leaves, and other important information
so that the relevant batch members are informed about these updates promptly.
 ### Successful  attempt:
- The system verifies that the user is authorized (CR/Admin) using role-based access control (RBAC).
- The system validates the required inputs (title, content, batch identifier).
- The notice details (title, content, batch identifier, created_by, timestamp) are stored in the Notices table.
- The system maps the batch identifier to the batch members using the relevant foreign key
- A confirmation response is returned to the user (e.g., "Notice sent successfully").
- The notice is visible for relevant batch members in the notice board or batch-specific section.

### Final Outcome :

- The notice is successfully sent and stored in the system.
- Batch members (students) receive the notice either through an email, ensuring that they are informed about important updates (such as exams, class leaves, etc.).
- The system confirms the successful posting of the notice to the Class Representative (CR) or Admin, ensuring that the batch update process is completed without errors.
- All relevant users (students and faculty) are informed promptly, promoting clear communication within the batch.

 ### Unsuccessful Attempt:
- If the user is not authorized (not a CR/Admin):
  - The system returns an error response (e.g., "You are not authorized to send notices").
- If required fields (title, content, batch identifier) are missing or invalid:
  - The system returns a validation error message (e.g., "Notice title, content, and batch identifier are required").
- If the database operation (inserting the notice) fails due to connectivity or internal error:
  -The system logs the error for further investigation.
- The user receives a failure message (e.g., "Failed to send the notice. Please try again later").
  -No notice is created or sent.
- Any unexpected errors during the process are caught.
  -The user receives a generic error message (e.g., "An error occurred. Please try again later").
- The error is logged for further debugging.

 ###  3.1.2 Title: Handle Job and Internship Information

As an Admin or Designated Staff,
I want to post, view, and manage job and internship opportunities related to the department,
so that relevant users can access available opportunities and apply for them.

 ### Successful Attempt:
- The system verifies that the user is authorized (Admin or designated staff) using role-based access control (RBAC).
- The system validates the required inputs (Job/Internship Title, Description, Application Deadline, Contact Information).
- The job or internship details (title, description, deadline, contact information) are stored in the system.
- A confirmation response is sent back to the user (e.g., "Job/Internship opportunity posted successfully").
- The system updates the list of available job/internship opportunities, making it visible to all relevant users.

### Final Outcome:
- Users can view the posted job/internship opportunities in the job listings section.
- Job or internship opportunities are displayed with all relevant details, and users can access them to apply.
- The system ensures timely updates for the available opportunities, keeping the list current for department members.
### Unsuccessful Attempt:
- If the user is not authorized (not an Admin or designated staff):
  - The system returns an error response (e.g., "You are not authorized to post job or internship opportunities").
- If required fields (e.g., title, description, deadline, contact information) are missing or invalid:
  - The system returns a validation error message (e.g., "Job/Internship title, description, deadline, and contact information are required").
- If the database operation (inserting the job/internship details) fails due to connectivity or internal error:
  - The system logs the error for further investigation.
- The user receives a failure message (e.g., "Failed to post the job/internship opportunity. Please try again later").
  -No job or internship is created or posted.
- Any unexpected errors during the process are caught:
  - The user receives a generic error message (e.g., "An error occurred. Please try again later").
The error is logged for further debugging.




