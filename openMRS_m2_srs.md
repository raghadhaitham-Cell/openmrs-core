# OPENMRS CORE
## Software Requirements Specification (SRS)
### M2 – Requirements Analysis

**Course:** Software Documentation  
**Instructor:** Dr. Ali Khreisat

| Student | Major | University ID |
|---|---|---|
| Raghad Haitham Abu Afifeh | Software Engineering | 202510569 |
| Ghina Mohammad Maher Nazmi Sadeq | Software Engineering | 202310276 |

**Version:** 1.4 – Updated Draft  
**Date:** 6 December 2026  
**Repository:** https://github.com/openmrs/openmrs-core

---

## Document Control

| Item | Details |
|---|---|
| Document title | OpenMRS Core – Software Requirements Specification |
| Project scope | AdministrationService and UserService |
| Repository | https://github.com/openmrs/openmrs-core |
| Verified source commit | `9119330f2d6fe27c7ca4a2881f749093a26efdbc` |
| Version | 1.4 – Updated working draft |
| Date | 6 December 2026 |

### Revision History

| Version | Description |
|---|---|
| 1.0 | Initial requirements analysis |
| 1.3 | Expanded user-management and security requirements |
| 1.4 | Updated source revision, implementation review, and test results |

## Contents

1. Introduction
2. Overall Description
3. System Scope and Boundaries
4. Functional Requirements
5. Non-Functional Requirements
6. Use Case Specifications
7. Requirements Traceability Matrix
8. External Interface Requirements
9. Acceptance and Verification Plan
10. Assumptions, Constraints and Limitations
11. Team Contributions
12. References
- Appendix A – Source Revision and Test Evidence

---

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) describes selected administrative, user-management, and security capabilities of OpenMRS Core. It identifies functional requirements, non-functional requirements, use cases, interfaces, traceability relationships, and verification activities. The document supports the M2 requirements-analysis deliverable.

## 1.2 Project Background

OpenMRS is an open-source medical record platform. OpenMRS Core provides shared platform functionality and services used by healthcare information systems. This project focuses on administration services and user-management/security services.

## 1.3 Scope

The analysis covers the service contracts, implementations, tests, and supporting persistence components listed below.

- AdministrationService and AdministrationServiceImpl.
- UserService and UserServiceImpl.
- AdministrationServiceTest and UserServiceTest.
- HibernateUserDAO and HibernateUserSecurityStateDAO.

## 1.4 Intended Audience

- Course instructor and teaching staff.
- Student project team.
- OpenMRS developers and maintainers.
- Software testers reviewing the selected requirements.

## 1.5 Definitions and Acronyms

| Term | Meaning |
|---|---|
| API | Application Programming Interface |
| DAO | Data Access Object |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| RTM | Requirements Traceability Matrix |
| SRS | Software Requirements Specification |
| UUID | Universally Unique Identifier |
| Global Property | A named configuration value managed by OpenMRS |
| Privilege | Permission granted to an OpenMRS user or role |

# 2. Overall Description

## 2.1 Product Perspective

OpenMRS Core is a Java-based platform organized into logical layers. The selected components interact through the service layer, data-access layer, relational database, and security framework.

## 2.2 Selected Components

| Component | Responsibility |
|---|---|
| AdministrationService | Defines administrative API operations |
| AdministrationServiceImpl | Implements administrative service behavior |
| UserService | Defines user-management API operations |
| UserServiceImpl | Implements user-management and security behavior |
| HibernateUserDAO | Persists and retrieves user-related data |
| HibernateUserSecurityStateDAO | Stores user security-state information |
| AdministrationServiceTest | Tests selected administration operations |
| UserServiceTest | Tests selected user-management operations |

## 2.3 User Classes

| User class | Description |
|---|---|
| Administrator | Performs authorized administrative operations |
| User manager | Creates and manages user accounts and roles |
| Authenticated user | Uses permitted account and password operations |
| Technical maintainer | Maintains and reviews OpenMRS Core |
| Tester | Verifies expected service behavior |

## 2.4 Operating Environment

The selected components operate within the OpenMRS Java application environment and depend on Spring-managed services, Hibernate persistence, and a relational database. Exact runtime versions should be recorded from the build environment used for final submission.

# 3. System Scope and Boundaries

## 3.1 In Scope

- Global-property retrieval, creation, update, and deletion.
- System information and system-variable retrieval.
- SQL execution subject to authorization and restrictions.
- Implementation identifier management.
- Locale configuration and retrieval.
- User creation, modification, search, retirement, and removal.
- Password changes, password recovery, and credential persistence.
- Role and privilege management.
- Account lockout, unlocking, and security-state management.

## 3.2 Out of Scope

- Developing new clinical workflows.
- Modifying the original OpenMRS source code.
- Designing a new graphical user interface.
- Performing a complete security audit.
- Conducting a full performance benchmark.
- Claiming that unexecuted tests have passed.

## 3.3 System Boundary

The project analyzes selected Core API services and their supporting persistence and security components. External modules, deployment infrastructure, and user-interface applications are considered surrounding systems.

## 3.4 Architectural Overview

| Layer | Role in the selected scope |
|---|---|
| Service layer | Exposes application services and applies business rules |
| DAO layer | Performs database operations |
| Database | Stores users, roles, privileges, credentials, and configuration |
| Security layer | Checks permissions and privileges before protected operations |

# 4. Functional Requirements

The following requirements describe selected expected behaviors based on the reviewed service contracts and implementation files. Priority indicates relative importance within this project scope.

## 4.1 Administration Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall retrieve a global property by name for an authorized caller. | High |
| FR-02 | The system shall return a supplied default when a requested property is not found, where supported. | Medium |
| FR-03 | The system shall retrieve a GlobalProperty object by property name. | High |
| FR-04 | The system shall retrieve a global property by UUID. | Medium |
| FR-05 | The system shall retrieve global properties whose names begin with a supplied prefix. | Medium |
| FR-06 | The system shall retrieve global properties whose names end with a supplied suffix. | Medium |
| FR-07 | The system shall retrieve all global properties for an authorized caller. | High |
| FR-08 | The system shall save a global property using its name and value. | High |
| FR-09 | The system shall update an existing global property and reject an update when it does not exist. | High |
| FR-10 | The system shall save a GlobalProperty object and return the saved object. | High |
| FR-11 | The system shall remove a specified global property when the caller has the required privilege. | High |
| FR-12 | The system shall retrieve registered system variables for an authorized administrator. | Medium |
| FR-13 | The system shall retrieve system information, including relevant runtime and environment information. | Medium |
| FR-14 | The system shall execute SQL for callers with the required privilege and apply SELECT-only restrictions when requested. | High |
| FR-15 | The system shall retrieve the implementation identifier, or return null if none is configured. | Medium |
| FR-16 | The system shall save or update a valid implementation identifier for an authorized caller. | Medium |
| FR-17 | The system shall retrieve the locales allowed for system use. | Medium |
| FR-18 | The system shall retrieve presentation locales available for the user interface. | Medium |

## 4.2 User Management and Security Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-19 | The system shall create a user account when required information is valid and the caller has permission. | High |
| FR-20 | The system shall reject duplicate usernames and conflicting system identifiers. | High |
| FR-21 | The system shall validate passwords according to configured password rules. | High |
| FR-22 | The system shall allow authorized callers to update user information. | High |
| FR-23 | The system shall allow authorized retrieval using supported identifiers such as username and UUID. | Medium |
| FR-24 | The system shall support user searches by name and role. | Medium |
| FR-25 | The system shall allow a user to change their password after required checks. | High |
| FR-26 | The system shall support password-reset operations using an activation key. | High |
| FR-27 | The system shall store password credentials in hashed form with a salt. | High |
| FR-28 | The system shall support secret-question and secret-answer operations where available. | Medium |
| FR-29 | The system shall allow authorized operations to unlock a user account. | High |
| FR-30 | The system shall determine current lockout status according to the configured waiting time. | High |
| FR-31 | The system shall allow authorized users to manage roles and privileges. | High |
| FR-32 | The system shall prevent prohibited deletion of core roles and privileges. | High |
| FR-33 | The system shall prevent invalid role inheritance cycles. | High |
| FR-34 | The system shall support user retirement and unretirement. | Medium |
| FR-35 | The system shall support user-property creation, modification, and removal subject to authorization. | Medium |
| FR-36 | The system shall provide security-state operations for authorized callers or permitted daemon operations. | High |
| FR-37 | The system shall remove associated security-state records when a user is deleted. | High |
| FR-38 | The system shall reject cascading user deletion when the service contract prohibits it. | High |

# 5. Non-Functional Requirements

The following quality requirements describe security, reliability, maintainability, and verification expectations. Proposed quality goals are not presented as measured guarantees.

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| NFR-01 | Protected service operations shall enforce required privileges and permissions. | High | Authorization tests |
| NFR-02 | Password changes shall be restricted to supported UserService operations. | High | Inspect password guard and test DAO access |
| NFR-03 | Passwords shall not be stored as plain-text values. | High | Inspect credential persistence and tests |
| NFR-04 | User security-state updates shall handle concurrent modifications safely. | High | Inspect database locking and conditional updates |
| NFR-05 | Database operations shall preserve consistent user and credential records. | High | Persistence and integration tests |
| NFR-06 | The system shall prevent unauthorized modification of roles and privileges. | High | Authorization and role tests |
| NFR-07 | User search shall support documented criteria and filtering options. | Medium | Search tests |
| NFR-08 | Diagnostic output shall not expose passwords or sensitive production information. | High | Security review using synthetic data |
| NFR-09 | Locale retrieval shall respect configured allowed locales and presentation resources. | Medium | Locale tests |
| NFR-10 | Requirements and test records shall distinguish implementation, proposed criteria, and executed tests. | High | Document review |

## 5.1 Security Considerations

The reviewed service layer applies authorization checks to protected operations. Password-related DAO operations include a service-layer guard, while security-state operations are restricted to permitted proxy-privilege or daemon contexts. These observations describe reviewed code paths and do not replace a full security audit.

## 5.2 Reliability Considerations

The reviewed security-state DAO uses native SQL, locks the corresponding user row before writes, and uses conditional comparisons for update operations. These mechanisms are intended to coordinate concurrent writes for an individual user.

# 6. Use Case Specifications

## UC-01: Manage Global Properties

**Primary actor:** Authorized administrator.

**Preconditions:** The application is running; the administrator is authenticated and has the required privilege.

**Main flow:**
1. The administrator requests a property.
2. The system checks authorization.
3. The system retrieves the property.
4. The system returns the value or documented default.
5. The administrator may create, update, or remove the property if authorized.

**Alternative flows:** A missing property produces the documented missing/default result; an unauthorized caller is denied.

**Postcondition:** The property is returned or the authorized modification is persisted.

## UC-02: Manage User Accounts

**Primary actor:** Authorized user manager.

**Preconditions:** The caller is authenticated and has the required user-management privilege.

**Main flow:**
1. The manager supplies user information.
2. The system validates username and system identifier.
3. The system validates the password for account creation.
4. The system checks assigned roles.
5. The system saves the user and returns the result.

**Alternative flows:** Duplicate identifiers, invalid passwords, or unauthorized role assignments are rejected.

**Postcondition:** A valid account is created or updated.

## UC-03: Change Password

**Primary actor:** Authenticated user.

**Preconditions:** The user has an account and can provide the required current password.

**Main flow:**
1. The user requests a password change.
2. The system checks the current password.
3. The system validates the new password.
4. The system generates a salted password hash.
5. The credential record is updated and applicable lockout state is cleared.

**Alternative flows:** Incorrect current passwords and invalid new passwords are rejected.

**Postcondition:** The password credential is updated.

## UC-04: Unlock User Account

**Primary actor:** Authorized administrator.

**Preconditions:** The target user exists and the caller has the required permission.

**Main flow:**
1. The administrator selects a user.
2. The system checks authorization.
3. The system removes the login-attempt counter and lockout timestamp.

**Postcondition:** The stored lockout state is cleared.

## UC-05: Manage User Roles and Privileges

**Primary actor:** Authorized administrator.

**Preconditions:** The administrator has the required role-management privileges.

**Main flow:**
1. The administrator selects a role or user.
2. The system retrieves stored role and privilege information.
3. The administrator requests a change.
4. The system validates the change.
5. The system prevents prohibited core-role or privilege deletion.
6. The system saves valid changes.

**Alternative flows:** Invalid inheritance cycles and unauthorized privilege assignments are rejected.

**Postcondition:** Valid role and privilege changes are persisted.

## UC-06: Manage User Security State

**Primary actor:** Authorized service caller or permitted daemon operation.

**Preconditions:** The target user exists and the caller satisfies security-state access conditions.

**Main flow:**
1. The caller requests a security-state operation.
2. The system checks authorization.
3. The system locks the corresponding user row.
4. The system reads or updates the requested value.
5. The system records the modification.

**Postcondition:** The security-state operation completes consistently.

## 6.1 Use Case Relationships

UC-02, UC-03, UC-04, UC-05, and UC-06 depend on the user-management and security services. UC-01 is handled by the administration service. Authorization checks are common preconditions for protected operations.

## 6.2 Exception Handling

- Unauthorized requests are rejected by the applicable security checks.
- Invalid input is rejected by validation logic.
- Missing user records produce an appropriate service or DAO error.
- Unsupported cascading user deletion is rejected.
- Invalid security-state numeric values cannot be incremented and produce a DAO exception.

# 7. Requirements Traceability Matrix

The matrix links selected requirements to source components and verification evidence. A source implementation or test method is evidence of behavior or coverage; it does not automatically prove that every related requirement is fully verified.

| Requirement(s) | Source component(s) | Verification evidence |
|---|---|---|
| FR-01 to FR-18 | AdministrationService / AdministrationServiceImpl | AdministrationServiceTest |
| FR-19 to FR-36 | UserService / UserServiceImpl | UserServiceTest |
| FR-27 | HibernateUserDAO | Credential persistence and password tests |
| FR-29 to FR-30 | UserServiceImpl / HibernateUserDAO | Unlock and lockout tests |
| FR-36 | UserServiceImpl / UserSecurityStateDAO | Security-state implementation review |
| FR-37 | HibernateUserDAO / HibernateUserSecurityStateDAO | User deletion implementation review |
| FR-38 | UserService / UserServiceImpl | Cascade deletion test |
| NFR-01 | Service authorization declarations | Authorization tests |
| NFR-02 | UserServiceImpl / HibernateUserDAO | UserPasswordGuard implementation |
| NFR-03 | HibernateUserDAO / LoginCredential | Password hashing and salt implementation |
| NFR-04 | HibernateUserSecurityStateDAO | Row locking and conditional update review |
| NFR-05 | DAO implementations | Persistence tests and code review |
| NFR-06 | UserServiceImpl | Role and privilege validation tests |
| NFR-07 | HibernateUserDAO | User search tests |
| NFR-08 | Security-related implementation | Security review required |
| NFR-09 | AdministrationServiceImpl | Locale implementation and tests |
| NFR-10 | This SRS and test records | Document review |

## 7.1 Verification Status Definitions

| Status | Meaning |
|---|---|
| Executed | The relevant test or check was run and its result was recorded. |
| Reviewed | The relevant source code or design was inspected. |
| Not yet tested | No execution evidence is currently recorded. |
| Skipped | The test was not executed by the test runner and is not counted as passed. |

# 8. External Interface Requirements

## 8.1 User Interface

This project does not introduce a new graphical user interface. The analysis focuses on OpenMRS Core API services.

## 8.2 Internal Software Interfaces

| Interface | Purpose |
|---|---|
| AdministrationService | Exposes administrative operations |
| UserService | Exposes user-management operations |
| AdministrationDAO | Provides administration persistence operations |
| UserDAO | Provides user persistence operations |
| UserSecurityStateDAO | Provides security-state persistence operations |
| Spring authorization | Enforces selected service access rules |
| Hibernate | Supports object-relational persistence |

## 8.3 Database Interface

The selected DAO implementations interact with the relational database through Hibernate and, for user security-state operations, native SQL. The reviewed security-state DAO uses database row locking and conditional updates to coordinate writes for an individual user.

## 8.4 Security Interface

Selected operations require OpenMRS privileges or permissions. Security-state operations require the permitted proxy privilege or daemon context as described by the service contract.

## 8.5 Error and Exception Interface

Invalid inputs, missing records, unauthorized operations, and prohibited actions are rejected through service- or DAO-level exceptions. Exact exception types depend on the individual API operation.

# 9. Acceptance and Verification Plan

## 9.1 Verification Approach

- Source-code inspection.
- Unit and integration test execution.
- Authorization tests.
- Database persistence review.
- Requirements traceability review.

## 9.2 Test Execution Evidence

**Executed command:**

```bash
mvn -pl api -Dtest=AdministrationServiceTest,UserServiceTest test
```

| Metric | Reported result |
|---|---:|
| Tests run | 317 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 5 |
| Maven build result | BUILD SUCCESS |

The reported execution completed with BUILD SUCCESS. The test summary contains zero failures and zero errors. Five tests were skipped and must not be classified as passed.

## 9.3 Test Result Interpretation

The result provides evidence that the selected Maven test execution completed successfully for the two named test classes. It does not establish that every functional and non-functional requirement in this SRS has been independently verified. Requirements without direct test coverage or separate evidence remain subject to further verification.

## 9.4 Skipped Tests

Five tests were reported as skipped. The reviewed source files include disabled tests, including tests related to implementation identifier persistence and presentation-locale behavior. The exact five skipped test names should be taken from the detailed Maven test reports before listing them individually.

## 9.5 Verification Status

| Verification item | Status |
|---|---|
| AdministrationServiceTest execution | Included in reported successful run |
| UserServiceTest execution | Included in reported successful run |
| Combined Maven build | BUILD SUCCESS |
| Reported failures / errors | 0/0 |
| Reported skipped tests | 5 |
| Every SRS requirement independently verified | Not yet established |
| Performance benchmark | Not yet tested |
| Full security audit | Out of scope |

# 10. Assumptions, Constraints and Limitations

## 10.1 Assumptions

- The selected repository commit is the source revision used for this analysis.
- The selected API methods represent a limited study scope rather than all OpenMRS functionality.
- Authorization behavior depends on the applicable OpenMRS security configuration.
- The reported test summary corresponds to the Maven command recorded in this document.

## 10.2 Constraints

- The original OpenMRS Core source code is not modified by this assignment.
- Requirements must be traceable to source code, official documentation, or clearly identified project criteria.
- Both team members should use the same source revision.

## 10.3 Limitations

- This is a focused requirements and implementation review, not a complete source-code audit.
- A successful test run does not prove that every requirement is satisfied.
- Five tests were skipped.
- No performance benchmark results are included.
- Exact Java, Maven, and database version details should be recorded from the execution environment if required by the instructor.

## 10.4 Risks

| Risk | Potential impact | Mitigation |
|---|---|---|
| Different source revisions | Inconsistent review results | Use the recorded commit hash |
| Skipped tests | Incomplete verification evidence | Identify skipped tests and document their status |
| Incomplete requirement coverage | Unverified behavior may be overlooked | Maintain and review the RTM |
| Environment differences | Tests may behave differently elsewhere | Record runtime and database versions |

# 11. Team Contributions

| Team member | Responsibility |
|---|---|
| Raghad Haitham Abu Afifeh (202510569) | Review AdministrationService and UserServiceImpl; extract functional requirements; prepare use cases; consolidate the SRS. |
| Ghina Mohammad Maher Nazmi Sadeq (202310276) | Review DAO and supporting security/password behavior; contribute non-functional requirements; review RTM and references. |
| Both team members | Agree on the source commit; cross-review requirements; execute relevant tests; record results; approve the final document. |

The contribution descriptions should be confirmed by both students before submission.

## 11.1 Final Review Responsibilities

- Confirm that the source commit matches the reviewed repository.
- Review requirement wording and priority assignments.
- Check that every test result is supported by actual execution evidence.
- Confirm the course and instructor details on the cover page.
- Approve the final PDF before submission.

# 12. References

1. OpenMRS Core Repository. https://github.com/openmrs/openmrs-core
2. OpenMRS Core – AdministrationService.java. https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/AdministrationService.java
3. OpenMRS Core – UserService.java. https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/UserService.java
4. OpenMRS Core – UserServiceImpl.java. https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/impl/UserServiceImpl.java
5. OpenMRS Core – HibernateUserDAO.java. https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserDAO.java
6. OpenMRS Core – HibernateUserSecurityStateDAO.java. https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserSecurityStateDAO.java
7. OpenMRS Wiki – Architecture. https://openmrs.atlassian.net/wiki/spaces/docs/pages/539361372/Architecture
8. OpenMRS REST API Documentation. https://rest.openmrs.org/

## 12.1 Source Revision

**Repository:** https://github.com/openmrs/openmrs-core.git

**Commit:** `9119330f2d6fe27c7ca4a2881f749093a26efdbc`

The full commit hash identifies the source revision used for this project review.

# Appendix A – Source Revision and Test Evidence

## A.1 Source Revision

**Repository:** https://github.com/openmrs/openmrs-core.git

**Commit:** `9119330f2d6fe27c7ca4a2881f749093a26efdbc`

## A.2 Test Command

```bash
mvn -pl api -Dtest=AdministrationServiceTest,UserServiceTest test
```

## A.3 Test Summary

| Test metric | Value |
|---|---:|
| Tests run | 317 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 5 |
| Build status | BUILD SUCCESS |

## A.4 Final Submission Checklist

- Record the full Git commit hash.
- Review AdministrationService.java and AdministrationServiceImpl.java.
- Review UserService.java and UserServiceImpl.java.
- Review HibernateUserDAO.java and HibernateUserSecurityStateDAO.java.
- Locate AdministrationServiceTest.java and UserServiceTest.java.
- Execute the selected Maven tests and record the reported results.
- Confirm the five skipped test names from the detailed Maven reports.
- Confirm course name, instructor name, and student details.
- Update the table of contents and page numbers after formatting.
- Confirm that the final PDF meets the required page limit.
- Commit the final Markdown document to the team repository.
- Both team members review and approve the final submission.

## A.5 Important Verification Note

The test execution reported 317 tests, zero failures, zero errors, and five skipped tests. Skipped tests are not passed tests. The successful Maven build is evidence of successful completion of this test command, not proof that every requirement in this SRS has been fully verified.
