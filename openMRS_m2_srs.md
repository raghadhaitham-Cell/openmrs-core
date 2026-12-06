OpenMRS Core – Software Requirements Specification (SRS)

1. Introduction

1.1 Purpose

This document specifies the functional and non-functional requirements for selected user management and administration services in OpenMRS Core.

1.2 Scope

The project focuses on AdministrationService and UserService, including user management, roles, privileges, passwords, account security, global properties, and system configuration.

1.3 Intended Audience

This document is intended for developers, testers, software engineering students, and project reviewers.

1.4 References

* OpenMRS Core source code repository: https://github.com/openmrs/openmrs-core
* OpenMRS official documentation: https://openmrs.org/

2. Overall Description

2.1 Product Perspective

OpenMRS is an open-source medical record system. The services covered in this document support system administration and user account management.

2.2 Product Functions

The selected services provide:

* User creation, editing, searching, and retirement.
* Password validation and password changes.
* Role and privilege management.
* Account lockout and unlocking.
* Global property management.
* Locale and system configuration.
* Security-state management.

2.3 User Classes

* System Administrators
* Authorized Healthcare Staff
* Software Developers
* System Testers

2.4 Operating Environment

The system is part of OpenMRS Core and uses Java, Maven, Hibernate, and a relational database.

2.5 Constraints

* Access is controlled through privileges and security annotations.
* Password operations must follow the service’s security rules.
* Existing core roles and privileges are protected from deletion.
* User deletion with cascade enabled is rejected by the reviewed API.

3. Functional Requirements

3.1 User Management

* FR-01: The system shall allow authorized users to create user accounts.
* FR-02: The system shall reject duplicate usernames.
* FR-03: The system shall reject duplicate system identifiers.
* FR-04: The system shall validate password strength when creating users.
* FR-05: The system shall allow authorized users to edit user information.
* FR-06: The system shall allow users’ roles to be updated and saved.
* FR-07: The system shall verify privileges before assigning roles.
* FR-08: The system shall verify the current password before changing it.
* FR-09: The system shall allow authorized users to unlock user accounts.
* FR-10: The system shall provide a way to check whether an account is locked.
* FR-11: The system shall allow user deletion when cascade is disabled.
* FR-12: The system shall reject user deletion when cascade is enabled.
* FR-13: The system shall support role management.
* FR-14: The system shall prevent deletion of protected core roles.
* FR-15: The system shall support adding and removing user properties.
* FR-16: The system shall support searching for users using available search criteria.
* FR-17: The system shall support retiring and unretiring users.

3.2 Administration Services

* FR-18: The system shall allow authorized users to retrieve global properties.
* FR-19: The system shall allow authorized users to create and update global properties.
* FR-20: The system shall support searching global properties by prefix and suffix.
* FR-21: The system shall support retrieving and setting the implementation identifier.
* FR-22: The system shall provide allowed and presentation locale information.
* FR-23: The system shall enforce privileges when accessing protected administration functions.
* FR-24: The system shall provide system information and system variables.
* FR-25: The system shall support serializer whitelist configuration.

3.3 Security State

* FR-26: The system shall support storing and retrieving user security-state values.
* FR-27: The system shall support conditional updates and deletion of security-state values.
* FR-28: The system shall restrict security-state operations to authorized execution contexts.

4. Non-Functional Requirements

* NFR-01 Security: The system shall restrict sensitive operations according to user privileges.
* NFR-02 Security: Passwords shall be stored as salted hashes rather than plain text.
* NFR-03 Reliability: The system shall reject invalid user and role operations.
* NFR-04 Data Integrity: User and security-state updates shall preserve database consistency.
* NFR-05 Performance: Cached global-property reads should avoid unnecessary database access.
* NFR-06 Maintainability: The services shall follow the existing OpenMRS architecture.
* NFR-07 Usability: Service methods shall provide clear validation errors for invalid operations.
* NFR-08 Compatibility: The services shall operate within the supported OpenMRS Core environment.

5. Use Cases

UC-01 Create User

Actor: System Administrator
Precondition: The administrator has permission to add users.
Main Flow:

1. The administrator provides user information.
2. The system validates required information and password strength.
3. The system checks for duplicate username and system identifier.
4. The system saves the user.
    Postcondition: A new user account is stored.

UC-02 Change Password

Actor: User
Precondition: The user account exists.
Main Flow:

1. The user submits the current and new passwords.
2. The system verifies the current password.
3. The system validates the new password.
4. The system updates the password.
    Postcondition: The new password is stored securely.

UC-03 Unlock User

Actor: System Administrator
Precondition: The administrator has the required permission.
Main Flow:

1. The administrator requests account unlocking.
2. The system checks authorization.
3. The system clears lockout information and login attempts.
    Postcondition: The account is no longer locked.

UC-04 Manage Global Properties

Actor: System Administrator
Precondition: The administrator has the required administration privileges.
Main Flow:

1. The administrator requests a global property.
2. The system checks access permissions.
3. The system retrieves or updates the property.
    Postcondition: The requested property is returned or updated.

6. Verification and Testing

The reviewed test classes include:

* api/src/test/java/org/openmrs/api/AdministrationServiceTest.java
* api/src/test/java/org/openmrs/api/UserServiceTest.java

The reported test execution result was:

* Tests run: 317
* Failures: 0
* Errors: 0
* Skipped: 5
* Build status: BUILD SUCCESS

These results describe the reported test run and do not imply that every requirement has an individual test.

7. Source Code Baseline

Repository: https://github.com/openmrs/openmrs-core
Commit: 9119330f2d6fe27c7ca4a2881f749093a26efdbc

Main reviewed implementation files:

* api/src/main/java/org/openmrs/api/AdministrationService.java
* api/src/main/java/org/openmrs/api/impl/UserServiceImpl.java
* api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserDAO.java
* api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserSecurityStateDAO.java

8. Team Information

The team contribution table is provided in a separate document.

9. Traceability

The Requirements Traceability Matrix (RTM), containing at least 20 requirements and their related implementation and test references, is provided as a separate Word document.