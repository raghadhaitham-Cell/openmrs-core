# OPENMRS CORE

## Software Requirements Specification (SRS)

### M2 -- Requirements Analysis

**Course:** Software Documentation\
**Instructor:** Dr. Ali Khreisat

  Student Name                       Major                  University ID
  ---------------------------------- ---------------------- ---------------
  Raghad Haitham Abu Afifeh          Software Engineering   202510569
  Ghina Mohammad Maher Nazmi Sadeq   Software Engineering   202310276

**Document Version:** 2.0 -- Merged and Expanded Draft\
**Date:** 7 December 2026\
**Project Repository:** https://github.com/openmrs/openmrs-core\
**Documentation Repository:**
https://github.com/raghadhaitham-Cell/OpenMRS-Documentation

------------------------------------------------------------------------

## Document Control

  --------------------------------------------------------------------------------
  Item                                Details
  ----------------------------------- --------------------------------------------
  Document Title                      OpenMRS Core -- Software Requirements
                                      Specification

  Project                             OpenMRS Core Documentation

  Project Scope                       Administration, User Management, and
                                      Security Services

  Source Repository                   https://github.com/openmrs/openmrs-core

  Reviewed Source Commit              `9119330f2d6fe27c7ca4a2881f749093a26efdbc`

  Document Version                    2.0 -- Merged and Expanded Draft

  Prepared By                         Raghad Haitham Abu Afifeh and Ghina Mohammad
                                      Maher Nazmi Sadeq

  Course                              Software Documentation

  Instructor                          Dr. Ali Khreisat
  --------------------------------------------------------------------------------

## Revision History

  -----------------------------------------------------------------------
  Version                             Description
  ----------------------------------- -----------------------------------
  1.0                                 Initial requirements analysis

  1.3                                 Expanded user-management and
                                      security requirements

  1.4                                 Updated source revision,
                                      implementation review, and test
                                      results

  2.0                                 Consolidated and expanded SRS,
                                      requirements, use cases,
                                      traceability, and verification
                                      documentation
  -----------------------------------------------------------------------

## Table of Contents

1.  Introduction
2.  Overall Description
3.  System Scope and Boundaries
4.  Functional Requirements
5.  Non-Functional Requirements
6.  Use Case Specifications
7.  Requirements Traceability Matrix
8.  External Interface Requirements
9.  Acceptance and Verification Plan
10. Assumptions, Constraints, Risks, and Limitations
11. Team Contributions
12. References
13. Appendix A -- Source Revision and Test Evidence
14. Appendix B -- Verification Status and Final Checklist

------------------------------------------------------------------------

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines and documents
selected functional and non-functional requirements of OpenMRS Core,
focusing on administrative operations, user management, and account
security.

The document identifies the expected system behavior, relevant service
interfaces, supporting implementation components, use cases, external
interfaces, and verification activities.

The main purpose is to provide a structured and traceable description of
the selected OpenMRS Core functionality. It also establishes a basis for
reviewing whether the documented requirements are supported by the
source code and whether appropriate verification evidence is available.

This SRS is prepared as part of the M2 Requirements Analysis deliverable
for the Software Documentation course.

## 1.2 Project Background

OpenMRS is an open-source medical record platform designed to support
healthcare information systems. OpenMRS Core provides common platform
services and reusable functionality that can be used by different
healthcare applications and implementations.

The selected project area focuses on two major service domains:

-   **Administration services**, which provide configuration management,
    system information retrieval, global-property operations,
    implementation identification, SQL execution, and locale-related
    functionality.
-   **User-management and security services**, which provide user
    account management, authentication-related operations, password
    management, role and privilege administration, account lockout
    handling, and security-state management.

These services form an important part of the platform because they
support configuration, access control, and the management of user
identities.

## 1.3 Project Scope

The analysis covers selected service contracts, implementations, tests,
and supporting persistence components.

The selected components include:

-   `AdministrationService`
-   `AdministrationServiceImpl`
-   `AdministrationServiceTest`
-   `UserService`
-   `UserServiceImpl`
-   `UserServiceTest`
-   `HibernateUserDAO`
-   `HibernateUserSecurityStateDAO`
-   Relevant password, credential, role, privilege, and security-state
    supporting classes.

The project examines the relationships between service methods,
implementation behavior, database operations, authorization rules, and
verification evidence.

The analysis does not attempt to document every feature of OpenMRS Core.

## 1.4 Intended Audience

This document is intended for:

-   Course instructor and teaching staff.
-   Student project team.
-   Software engineers reviewing OpenMRS Core.
-   Software testers responsible for verification.
-   Developers and maintainers interested in the selected service
    components.
-   Readers studying requirements engineering and software
    documentation.

## 1.5 Definitions and Acronyms

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  API                                 Application Programming Interface

  DAO                                 Data Access Object

  FR                                  Functional Requirement

  NFR                                 Non-Functional Requirement

  RTM                                 Requirements Traceability Matrix

  SRS                                 Software Requirements Specification

  UUID                                Universally Unique Identifier

  ORM                                 Object-Relational Mapping

  SQL                                 Structured Query Language

  UI                                  User Interface

  REST                                Representational State Transfer

  Global Property                     A named configuration value managed
                                      by OpenMRS

  Privilege                           A permission that controls access
                                      to a protected operation

  Role                                A collection of privileges assigned
                                      to a user

  Security State                      Information associated with a
                                      user's security-related status

  Activation Key                      A value used by supported account
                                      activation or recovery operations
  -----------------------------------------------------------------------

# 2. Overall Description

## 2.1 Product Perspective

OpenMRS Core is a Java-based application platform organized into logical
architectural layers.

The selected functionality operates through service interfaces, service
implementations, data-access objects, persistence mechanisms, and
authorization controls.

The service layer exposes application operations and applies business
rules. The DAO layer provides database access and persistence
functionality. The security framework controls access to protected
operations.

The selected services are part of the broader OpenMRS platform and may
be used by other application modules and interfaces.

## 2.2 Selected System Components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  `AdministrationService`             Defines administrative API
                                      operations

  `AdministrationServiceImpl`         Implements administrative service
                                      behavior

  `AdministrationServiceTest`         Provides automated tests for
                                      selected administration operations

  `UserService`                       Defines user-management and
                                      security API operations

  `UserServiceImpl`                   Implements user-management and
                                      security behavior

  `UserServiceTest`                   Provides automated tests for
                                      selected user-service operations

  `HibernateUserDAO`                  Handles user-related database
                                      persistence

  `HibernateUserSecurityStateDAO`     Handles security-state persistence
                                      and related database operations

  Spring Security                     Supports authorization and
                                      access-control mechanisms

  Hibernate                           Supports object-relational
                                      persistence
  -----------------------------------------------------------------------

## 2.3 User Classes

  -----------------------------------------------------------------------
  User Class                          Description
  ----------------------------------- -----------------------------------
  Administrator                       Performs permitted administrative
                                      operations

  User Manager                        Creates, updates, retrieves, and
                                      manages user accounts

  Authenticated User                  Uses permitted account-related
                                      operations

  Technical Maintainer                Maintains and reviews the OpenMRS
                                      Core platform

  Tester                              Verifies expected system behavior

  Application Component               Invokes service operations as part
                                      of an application workflow
  -----------------------------------------------------------------------

## 2.4 Operating Environment

The selected components operate within the OpenMRS Java application
environment.

The environment includes:

-   Java-based application components.
-   Spring-managed services and security declarations.
-   Hibernate-based persistence.
-   A relational database.
-   OpenMRS service and DAO interfaces.
-   Automated unit and integration tests.
-   Maven-based build and test execution.

The exact Java, Maven, and database versions should be recorded from the
environment used for the final test execution.

## 2.5 Design and Implementation Constraints

The selected functionality is constrained by:

-   Existing OpenMRS service contracts.
-   Authorization requirements declared by the application.
-   Existing database structures and persistence behavior.
-   Password-validation and credential-management rules.
-   Existing role and privilege relationships.
-   The selected source-code revision.
-   Compatibility with the OpenMRS architecture.

The project documents existing functionality and does not introduce
changes to the original OpenMRS source code.

# 3. System Scope and Boundaries

## 3.1 In-Scope Functionality

The project includes the following functionality.

**Administrative Functionality**

-   Retrieve global properties.
-   Retrieve properties using names, UUIDs, prefixes, and suffixes.
-   Create and update global properties.
-   Remove global properties.
-   Retrieve system variables.
-   Retrieve system information.
-   Execute SQL through the supported administrative interface.
-   Retrieve and set the implementation identifier.
-   Retrieve allowed and presentation locales.

**User Management Functionality**

-   Create and save user accounts.
-   Retrieve users using supported identifiers.
-   Search for users.
-   Detect duplicate usernames.
-   Retire and restore users.
-   Purge users subject to service constraints.
-   Manage user properties.
-   Retrieve user-related information.

**Security Functionality**

-   Change passwords.
-   Support documented password-recovery operations.
-   Validate password requirements.
-   Manage secret questions and answers.
-   Manage activation keys.
-   Unlock accounts.
-   Determine account lockout status.
-   Manage roles and privileges.
-   Retrieve and modify user security state.
-   Apply conditional security-state updates.
-   Support applicable credential-protection mechanisms.

## 3.2 Out-of-Scope Functionality

The following areas are outside the scope of this SRS:

-   Development of new clinical workflows.
-   Creation of a new graphical user interface.
-   Modification of the original OpenMRS source code.
-   Full deployment and infrastructure documentation.
-   Complete security or compliance auditing.
-   Full performance benchmarking.
-   Documentation of every OpenMRS module.
-   Verification of behavior that has not been tested or supported by
    source evidence.

## 3.3 System Boundary

The system boundary includes the selected OpenMRS Core service
interfaces, implementations, related DAO components, and relevant
security and persistence interactions.

External modules, presentation applications, deployment infrastructure,
and client-side interfaces are considered surrounding systems.

## 3.4 Architectural Overview

  -----------------------------------------------------------------------
  Architectural Layer                 Responsibility
  ----------------------------------- -----------------------------------
  Service Layer                       Exposes operations and applies
                                      business rules

  Implementation Layer                Implements the behavior defined by
                                      service contracts

  DAO Layer                           Provides database access and
                                      persistence operations

  Database Layer                      Stores users, roles, privileges,
                                      credentials, and configuration data

  Security Layer                      Enforces authorization and
                                      privilege restrictions

  Testing Layer                       Verifies selected system behavior
                                      through automated tests
  -----------------------------------------------------------------------

## 3.5 Main System Workflow

A typical operation follows this general sequence:

1.  A user or application component requests an operation.
2.  The service receives the request.
3.  Authorization rules are applied where required.
4.  The service validates the supplied information.
5.  The service invokes the relevant implementation or DAO operation.
6.  The DAO interacts with the database when persistence is required.
7.  The service returns the operation result or an appropriate
    exception.

This workflow represents the general architecture and does not imply
that every individual method follows identical internal steps.

# 4. Functional Requirements

The functional requirements are organized into administrative operations
and user-management/security operations.

Priority levels indicate the relative importance of each requirement
within the selected project scope.

## 4.1 Administrative Functional Requirements

  -----------------------------------------------------------------------
  ID                      Functional Requirement  Priority
  ----------------------- ----------------------- -----------------------
  FR-01                   The system shall        High
                          retrieve a global       
                          property by its name    
                          for a caller satisfying 
                          the applicable          
                          authorization           
                          requirements.           

  FR-02                   The system shall return Medium
                          a supplied default      
                          value when a requested  
                          global property is not  
                          found, where supported  
                          by the service          
                          contract.               

  FR-03                   The system shall        High
                          retrieve a              
                          GlobalProperty object   
                          using its property      
                          name.                   

  FR-04                   The system shall        Medium
                          retrieve a global       
                          property using its      
                          UUID.                   

  FR-05                   The system shall        Medium
                          retrieve global         
                          properties whose names  
                          begin with a specified  
                          prefix.                 

  FR-06                   The system shall        Medium
                          retrieve global         
                          properties whose names  
                          end with a specified    
                          suffix.                 

  FR-07                   The system shall        High
                          retrieve all global     
                          properties through the  
                          supported               
                          administrative service  
                          operation.              

  FR-08                   The system shall create High
                          or save a global        
                          property using its name 
                          and value.              

  FR-09                   The system shall update High
                          an existing global      
                          property and reject the 
                          operation when the      
                          target property does    
                          not exist, according to 
                          the service contract.   

  FR-10                   The system shall save a High
                          GlobalProperty object   
                          through the supported   
                          persistence operation.  

  FR-11                   The system shall remove High
                          a specified global      
                          property when the       
                          caller satisfies the    
                          required authorization  
                          conditions.             

  FR-12                   The system shall        Medium
                          retrieve registered     
                          system variables        
                          through the             
                          administrative service. 

  FR-13                   The system shall        Medium
                          retrieve system         
                          information containing  
                          relevant application    
                          and environment         
                          information.            

  FR-14                   The system shall        High
                          execute SQL through the 
                          supported               
                          administrative          
                          operation, applying the 
                          requested SELECT-only   
                          restrictions where      
                          applicable.             

  FR-15                   The system shall        Medium
                          retrieve the configured 
                          implementation          
                          identifier and return   
                          the documented result   
                          when no identifier is   
                          configured.             

  FR-16                   The system shall save   Medium
                          or update a valid       
                          implementation          
                          identifier through the  
                          supported operation.    

  FR-17                   The system shall        Medium
                          retrieve the locales    
                          allowed for system use. 

  FR-18                   The system shall        Medium
                          retrieve presentation   
                          locales available       
                          through the supported   
                          locale operation.       
  -----------------------------------------------------------------------

## 4.2 User Management Functional Requirements

  -----------------------------------------------------------------------
  ID                      Functional Requirement  Priority
  ----------------------- ----------------------- -----------------------
  FR-19                   The system shall create High
                          a user account when     
                          valid user information  
                          is supplied through the 
                          supported user-service  
                          operation.              

  FR-20                   The system shall save   High
                          or update user          
                          information and persist 
                          the supported changes.  

  FR-21                   The system shall        High
                          retrieve a user using   
                          the user's numeric      
                          identifier.             

  FR-22                   The system shall        High
                          retrieve a user using   
                          the supported username  
                          lookup operation.       

  FR-23                   The system shall        Medium
                          retrieve a user using a 
                          UUID.                   

  FR-24                   The system shall        Medium
                          support user searches   
                          using the supported     
                          name, user, person, and 
                          role criteria.          

  FR-25                   The system shall        Medium
                          retrieve a user using a 
                          username or email       
                          address where supported 
                          by the relevant method  
                          contract.               

  FR-26                   The system shall        High
                          support retiring a user 
                          and recording the       
                          supplied retirement     
                          information.            

  FR-27                   The system shall        Medium
                          support restoring a     
                          retired user through    
                          the unretirement        
                          operation.              

  FR-28                   The system shall        High
                          support permanent user  
                          removal through the     
                          purge operation,        
                          subject to the          
                          documented cascade      
                          restrictions.           

  FR-29                   The system shall detect High
                          duplicate usernames     
                          according to the        
                          supported               
                          duplicate-checking      
                          rules.                  

  FR-30                   The system shall        Medium
                          generate a system       
                          identifier using the    
                          configured              
                          identifier-generation   
                          functionality.          

  FR-31                   The system shall        Medium
                          retrieve all available  
                          roles through the       
                          user-management         
                          service.                

  FR-32                   The system shall        Medium
                          retrieve a role using   
                          its supported           
                          identifier or UUID.     

  FR-33                   The system shall save   High
                          role information and    
                          supported role          
                          associations.           

  FR-34                   The system shall purge  Medium
                          a role when the         
                          operation is permitted  
                          and the applicable      
                          constraints are         
                          satisfied.              

  FR-35                   The system shall        Medium
                          retrieve all available  
                          privileges.             

  FR-36                   The system shall        Medium
                          retrieve a privilege    
                          using its supported     
                          identifier or UUID.     

  FR-37                   The system shall save   High
                          privilege information   
                          through the supported   
                          service operation.      

  FR-38                   The system shall purge  Medium
                          a privilege when the    
                          operation is permitted  
                          and the applicable      
                          constraints are         
                          satisfied.              
  -----------------------------------------------------------------------

## 4.3 Authentication and Account Security Requirements

  -----------------------------------------------------------------------
  ID                      Functional Requirement  Priority
  ----------------------- ----------------------- -----------------------
  FR-39                   The system shall        High
                          evaluate whether the    
                          current user has the    
                          requested privileges.   

  FR-40                   The system shall        High
                          support password        
                          changes after applying  
                          the required password   
                          and authorization       
                          checks.                 

  FR-41                   The system shall        High
                          support the dedicated   
                          hashed-password         
                          operation subject to    
                          its documented          
                          safeguards.             

  FR-42                   The system shall        Medium
                          retrieve a user's       
                          configured secret       
                          question where one is   
                          available.              

  FR-43                   The system shall        Medium
                          support updating a      
                          user's secret question  
                          and answer.             

  FR-44                   The system shall verify High
                          a supplied secret       
                          answer through the      
                          supported verification  
                          operation.              

  FR-45                   The system shall        High
                          support password        
                          changes using a         
                          verified secret answer  
                          where the corresponding 
                          workflow is available.  

  FR-46                   The system shall        High
                          generate or set a user  
                          activation key through  
                          the supported           
                          operation.              

  FR-47                   The system shall        High
                          retrieve a user         
                          associated with an      
                          activation key through  
                          the supported lookup    
                          operation.              

  FR-48                   The system shall        High
                          support password        
                          changes using a valid   
                          activation key where    
                          the corresponding       
                          operation is available. 

  FR-49                   The system shall unlock High
                          a user account through  
                          the supported unlock    
                          operation.              

  FR-50                   The system shall        High
                          determine whether a     
                          user is currently       
                          locked out according to 
                          the available           
                          security-state          
                          information and method  
                          behavior.               

  FR-51                   The system shall        Low
                          retrieve the last-login 
                          time for a user when    
                          such information is     
                          available.              
  -----------------------------------------------------------------------

## 4.4 User Properties and Security-State Requirements

  -----------------------------------------------------------------------
  ID                      Functional Requirement  Priority
  ----------------------- ----------------------- -----------------------
  FR-52                   The system shall set or Medium
                          update a named user     
                          property through the    
                          supported operation.    

  FR-53                   The system shall remove Medium
                          a named user property   
                          through the supported   
                          operation.              

  FR-54                   The system shall save   Medium
                          an individual user      
                          property through the    
                          dedicated persistence   
                          operation.              

  FR-55                   The system shall save a Medium
                          collection of user      
                          properties through the  
                          supported bulk          
                          operation.              

  FR-56                   The system shall        High
                          retrieve the security   
                          state associated with a 
                          user and a specified    
                          state key.              

  FR-57                   The system shall save a High
                          user's security-state   
                          value through the       
                          supported operation.    

  FR-58                   The system shall update High
                          security state only     
                          when the current value  
                          matches the supplied    
                          expected value.         

  FR-59                   The system shall delete Medium
                          a user's security-state 
                          entry for the specified 
                          key.                    

  FR-60                   The system shall delete Medium
                          a security-state entry  
                          only when its current   
                          value matches the       
                          supplied expected       
                          value.                  

  FR-61                   The system shall        Medium
                          increment a selected    
                          security-state value    
                          through the supported   
                          increment operation.    

  FR-62                   The system shall        Low
                          determine a user's      
                          default locale using    
                          the supported           
                          user-property and       
                          locale fallback         
                          behavior.               
  -----------------------------------------------------------------------

**Functional requirement evidence note:** The requirements above
consolidate the two drafts. Before assigning a final Verified status,
each requirement must be checked against the exact source revision. In
particular, requirements concerning email lookup, activation-key
workflows, hashed-password operations, user-property persistence, and
security-state cleanup require confirmation against the relevant
implementation and supporting classes.

# 5. Non-Functional Requirements

Non-functional requirements describe quality attributes, security
expectations, reliability, and documentation standards.

The requirements below distinguish source-backed constraints from
proposed quality criteria. Proposed criteria require agreed acceptance
thresholds and actual verification before they can be considered
satisfied.

## 5.1 Original Quality Requirements

  -----------------------------------------------------------------------------
  ID                Non-Functional          Priority          Verification
                    Requirement                               Method
  ----------------- ----------------------- ----------------- -----------------
  NFR-01            Protected service       High              Authorization
                    operations shall                          tests and source
                    enforce the applicable                    review
                    privileges and                            
                    permissions declared or                   
                    invoked by the                            
                    implementation.                           

  NFR-02            Password changes shall  High              Password guard
                    follow the supported                      and service
                    service and                               implementation
                    credential-protection                     review
                    mechanisms.                               

  NFR-03            Password credentials    High              Credential
                    shall not be stored as                    persistence and
                    plain-text values.                        password
                                                              implementation
                                                              review

  NFR-04            User security-state     High              DAO review and
                    updates shall handle                      controlled
                    concurrent                                concurrency tests
                    modifications through                     
                    the applicable database                   
                    mechanisms.                               

  NFR-05            Database operations     High              Persistence and
                    shall preserve                            integration tests
                    consistent user and                       
                    credential records.                       

  NFR-06            Unauthorized callers    High              Authorization and
                    shall not be allowed to                   role-management
                    modify protected roles                    tests
                    and privileges.                           

  NFR-07            User search operations  Medium            Search tests
                    shall support the                         
                    criteria and filtering                    
                    options documented by                     
                    the service contract.                     

  NFR-08            Diagnostic output shall High              Security review
                    avoid exposing                            using synthetic
                    passwords and sensitive                   data
                    production information.                   

  NFR-09            Locale retrieval shall  Medium            Locale tests and
                    follow the supported                      source review
                    locale configuration                      
                    and                                       
                    presentation-resource                     
                    behavior.                                 

  NFR-10            Requirements and        High              Documentation
                    verification records                      review
                    shall distinguish                         
                    implemented behavior,                     
                    proposed criteria, and                    
                    executed tests.                           
  -----------------------------------------------------------------------------

## 5.2 Additional Security and Quality Requirements

  -----------------------------------------------------------------------
  ID                      Non-Functional          Evidence / Verification
                          Requirement             
  ----------------------- ----------------------- -----------------------
  NFR-11                  Sensitive user and      Inspect authorization
                          password operations     declarations and test
                          shall enforce the       authorized and
                          authorization           unauthorized callers.
                          restrictions declared   
                          or invoked by the       
                          service, including      
                          restrictions affecting  
                          protected accounts.     

  NFR-12                  Password changes shall  Inspect password
                          apply the               validation and test
                          password-validation     valid and invalid
                          rules invoked by the    password cases.
                          implementation.         

  NFR-13                  Activation and recovery Inspect the
                          tokens shall use the    token-generation path
                          secure generation       and verify behavior
                          mechanism provided by   using controlled tests.
                          the implementation.     

  NFR-14                  Activation keys shall   Inspect the expiry
                          be accepted according   mechanism and test
                          to the validity rules   valid, unknown, and
                          configured by the       expired keys.
                          implementation.         

  NFR-15                  Sensitive method        Inspect logging
                          arguments shall not be  configuration and test
                          exposed in diagnostic   with synthetic
                          logs where logging      credentials.
                          annotations or          
                          configuration suppress  
                          them.                   

  NFR-16                  Operations requiring    Inspect transaction
                          transactional           declarations and
                          consistency shall       perform controlled
                          execute within the      persistence tests.
                          applicable transaction  
                          configuration.          

  NFR-17                  Security-state          Inspect transaction
                          operations requiring    metadata and test
                          isolation shall use the concurrent updates.
                          isolation configuration 
                          declared by the         
                          implementation.         

  NFR-18                  Role and privilege      Inspect cache-eviction
                          changes shall apply the behavior and verify
                          relevant cache          subsequent
                          invalidation or refresh authorization results.
                          behavior where required 
                          by the implementation.  

  NFR-19                  Credential mutation     Inspect guard
                          through DAO operations  integration and test
                          shall be subject to the permitted and blocked
                          UserPasswordGuard       operations.
                          mechanism where         
                          configured.             
  -----------------------------------------------------------------------

## 5.3 Security Considerations

The selected service components include authorization requirements for
protected operations.

Administrative operations may require particular OpenMRS privileges.
User-management and password-related operations are subject to
service-level and supporting implementation checks.

Password-related persistence operations must be reviewed together with
the relevant password guard and credential implementation.

Security-state operations must be reviewed with their service
declarations, DAO behavior, and applicable proxy or daemon authorization
requirements.

The documented security mechanisms are limited to the selected source
components. They do not constitute a complete security audit of OpenMRS.

## 5.4 Reliability Considerations

The selected security-state DAO uses database operations intended to
coordinate updates for individual users.

The reviewed design includes row locking and conditional update behavior
for relevant operations.

These mechanisms should be verified using controlled tests before making
broader claims about system-wide concurrency or reliability.

## 5.5 Maintainability Considerations

The service interfaces separate application operations from their
implementation and persistence details.

This separation supports maintainability by allowing service contracts,
implementation logic, and database operations to be reviewed
independently.

Source revision identification and requirement traceability are
important for maintaining accurate documentation across different
OpenMRS versions.

# 6. Use Case Specifications

The following use cases describe the main interactions within the
selected system scope.

## UC-01 -- Manage Global Properties

**Primary Actor:** Authorized administrator.

**Preconditions:** - The application is running. - The administrator is
authenticated. - The administrator has the required privilege.

**Main Flow:** 1. The administrator requests a global property. 2. The
service applies the applicable authorization requirements. 3. The
service retrieves the property. 4. The system returns the property value
or the supported default result. 5. If modification is requested, the
administrator supplies the required information. 6. The service
validates and performs the requested operation. 7. The operation result
is returned.

**Alternative Flows:** - If the property does not exist, the documented
missing-property or default behavior is applied. - If the caller lacks
authorization, the operation is denied. - If an update targets a missing
property, the documented update restriction applies.

**Postcondition:** The property is returned or an authorized
modification is persisted.

## UC-02 -- Manage User Accounts

**Primary Actor:** Authorized user manager.

**Preconditions:** - The caller is authenticated. - The caller has the
required user-management privileges. - Valid user information is
available.

**Main Flow:** 1. The manager supplies user information. 2. The system
validates the supplied information. 3. The system checks for duplicate
usernames and conflicting identifiers where applicable. 4. The service
performs the requested create or update operation. 5. The relevant
persistence operation is invoked. 6. The system returns the result.

**Alternative Flows:** - Duplicate usernames are rejected according to
the service contract. - Invalid information is rejected. - Unauthorized
operations are denied. - Persistence errors are reported through the
applicable exception mechanism.

**Postcondition:** The user account is created or updated when the
operation succeeds.

## UC-03 -- Change Password

**Primary Actor:** Authenticated user.

**Preconditions:** - The user has an account. - The user provides the
required current-password information. - The operation satisfies the
applicable authorization conditions.

**Main Flow:** 1. The user requests a password change. 2. The service
validates the supplied information. 3. The service applies the
password-validation rules. 4. The service performs the supported
password-change operation. 5. The credential change is persisted through
the relevant implementation. 6. The system returns the operation result.

**Alternative Flows:** - An incorrect current password is rejected. - An
invalid new password is rejected. - An unauthorized operation is denied.

**Postcondition:** The password is changed only when the required checks
succeed.

## UC-04 -- Manage Account Recovery

**Primary Actor:** User or authorized recovery workflow.

**Preconditions:** - The user account exists. - The relevant recovery
mechanism is available. - The required activation key or secret-answer
information is supplied.

**Main Flow:** 1. The user begins the supported recovery process. 2. The
system identifies the relevant user. 3. The service validates the
supplied recovery information. 4. The service applies the applicable
validity and password rules. 5. The password is changed if all required
checks succeed. 6. The system returns the result.

**Alternative Flows:** - Invalid secret answers are rejected. - Unknown
or invalid activation keys are rejected. - Expired activation keys are
rejected where expiry is enforced. - Invalid new passwords are rejected.

**Postcondition:** The password is changed only after successful
recovery validation.

## UC-05 -- Manage Roles and Privileges

**Primary Actor:** Authorized administrator.

**Preconditions:** - The administrator has the required role-management
privileges. - The relevant role or privilege exists, or valid new
information is supplied.

**Main Flow:** 1. The administrator requests role or privilege
information. 2. The system retrieves the relevant information. 3. The
administrator requests a change. 4. The service validates the requested
operation. 5. The service applies the supported save or purge operation.
6. Relevant cache behavior is applied where required. 7. The operation
result is returned.

**Alternative Flows:** - Unauthorized privilege assignments are
rejected. - Protected core roles or privileges cannot be purged where
prohibited. - Invalid role inheritance is rejected according to the
implementation.

**Postcondition:** Valid role and privilege changes are persisted.

## UC-06 -- Manage User Security State

**Primary Actor:** Authorized service caller or permitted daemon
operation.

**Preconditions:** - The target user exists. - The caller satisfies the
applicable security-state access conditions. - The requested
security-state operation is supported.

**Main Flow:** 1. The caller requests a security-state operation. 2. The
service applies the applicable authorization checks. 3. The DAO accesses
the corresponding security-state information. 4. The service or DAO
reads or updates the requested value. 5. Conditional operations compare
the current value with the expected value where required. 6. The result
is returned.

**Alternative Flows:** - A mismatched expected value prevents the
corresponding conditional operation. - Missing information follows the
relevant method behavior. - Invalid numeric values are rejected where
applicable.

**Postcondition:** The security-state operation completes according to
its documented behavior.

## UC-07 -- Retrieve System Variables and System Information

**Primary Actor:** Administrator with the required administrative
privilege.

**Preconditions:** - The caller is authenticated. - The caller has the
required View Admin Functions privilege.

**Main Flow:** 1. The caller requests system variables or system
information. 2. The service applies the applicable authorization check.
3. The service retrieves the requested information. 4. The result is
returned.

**Alternative Flow:** Unauthorized requests are rejected.

**Postcondition:** The requested administrative information is returned
to an authorized caller.

## UC-08 -- Retrieve or Set Implementation Identifier

**Primary Actor:** Authorized administrator or service client.

**Preconditions:** - For retrieval, the service is available. - For
setting, the caller satisfies the required permission and supplies a
valid implementation identifier.

**Main Flow:** 1. The caller requests the current identifier or supplies
a new one. 2. The service applies the applicable permission rule. 3. The
service retrieves or stores the identifier. 4. The operation result is
returned.

**Alternative Flows:** - Retrieval may return null when no identifier is
configured. - Invalid input or missing authorization is handled
according to the implementation.

**Postcondition:** The current identifier is returned or the supplied
identifier is stored.

## UC-09 -- Retrieve Allowed and Presentation Locales

**Primary Actor:** Application component or service client.

**Preconditions:** - The application has locale configuration. -
Relevant presentation resources are available.

**Main Flow:** 1. The caller requests allowed locales or presentation
locales. 2. The service evaluates the relevant locale information. 3.
The service returns the supported locale collection.

**Alternative Flow:** Missing or unsupported locale information follows
the relevant method behavior.

**Postcondition:** The caller receives the requested locale information.

## UC-10 -- Create, Retrieve, and Update User

**Primary Actor:** Administrator or authorized service client.

**Preconditions:** - Required user details are available. - The caller
has the applicable privileges.

**Main Flow:** 1. The caller supplies user information or a retrieval
criterion. 2. The service validates the request. 3. The service performs
the requested create, retrieve, or update operation. 4. The relevant
persistence operation is invoked where necessary. 5. The result is
returned.

**Alternative Flows:** Invalid information, duplicate usernames, missing
records, and unauthorized requests are handled according to the relevant
service contract.

**Postcondition:** The requested user operation succeeds or an
appropriate error is returned.

## UC-11 -- Retire, Restore, or Purge User

**Primary Actor:** Authorized administrator.

**Preconditions:** - The target user exists. - The caller satisfies the
applicable permission and operation constraints.

**Main Flow:** 1. The caller selects the user. 2. The caller requests
retirement, restoration, or purge. 3. The service validates the
requested operation. 4. The service performs the supported action. 5.
The result is returned.

**Alternative Flow:** Unsupported cascade behavior or prohibited
deletion is rejected.

**Postcondition:** The user status or persistence state reflects the
accepted operation.

## UC-12 -- Manage User Roles and Privileges

**Primary Actor:** Authorized administrator.

**Preconditions:** - The required role or privilege information exists
or valid new information is supplied. - The caller has the required
permissions.

**Main Flow:** 1. The administrator retrieves role or privilege
information. 2. The administrator requests a change. 3. The service
validates the change. 4. The service saves or purges the relevant
object. 5. Relevant cache behavior is applied where implemented.

**Alternative Flow:** Invalid references, protected objects, and
unauthorized operations are rejected.

**Postcondition:** Role and privilege information reflects the accepted
operation.

## UC-13 -- Change or Recover Password

**Primary Actor:** User or authorized administrator.

**Preconditions:** - The user's identity is established. - The relevant
password-change or recovery mechanism is available.

**Main Flow:** 1. The caller requests a password change or recovery. 2.
The service validates the required credentials, secret answer, or
activation key. 3. The service validates the new password. 4. The
service performs the supported password operation. 5. The result is
returned.

**Alternative Flow:** Incorrect credentials, invalid or expired
activation keys, and invalid passwords are rejected.

**Postcondition:** The password changes only after the required checks
succeed.

## UC-14 -- Manage Account Lockout and Security State

**Primary Actor:** Authorized service workflow or administrator.

**Preconditions:** - User security-state information is available. - The
caller satisfies the required access conditions.

**Main Flow:** 1. The service retrieves or modifies security-state
information. 2. Conditional operations compare expected and current
values. 3. The service evaluates lockout status or performs an
authorized unlock. 4. The DAO applies the corresponding persistence
behavior. 5. The operation result is returned.

**Alternative Flow:** Conditional updates or deletions do not proceed
when the expected value does not match.

**Postcondition:** Security-state and lockout information reflects the
accepted operation.

## UC-15 -- Manage User Properties and Locale

**Primary Actor:** User or application component.

**Preconditions:** - The user exists. - The relevant property or locale
information is available.

**Main Flow:** 1. The caller requests retrieval, creation, modification,
or removal of a user property. 2. The service performs the supported
property operation. 3. If locale information is requested, the service
determines the applicable default locale. 4. The result is returned.

**Alternative Flow:** Missing properties or locale information follow
the documented method and fallback behavior.

**Postcondition:** User properties are updated or the applicable locale
result is returned.

# 7. Requirements Traceability Matrix

## 7.1 Purpose

The Requirements Traceability Matrix (RTM) connects each documented
requirement to its source code, relevant method, and verification
evidence.

The matrix is used to:

-   Confirm that requirements are based on identifiable sources.
-   Connect requirements to specific service methods.
-   Identify the relevant implementation or DAO component.
-   Record verification activities.
-   Distinguish source review from executed tests.
-   Identify requirements that still require additional verification.

## 7.2 Verification Status Definitions

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  Source Reviewed                     The relevant source declaration or
                                      implementation has been inspected.

  Executed                            The relevant test or verification
                                      activity was actually executed and
                                      recorded.

  Not Yet Tested                      No execution evidence is currently
                                      recorded for the requirement.

  Pending Source Verification         The exact source method or
                                      implementation mapping still
                                      requires confirmation.

  Skipped                             The relevant test was skipped by
                                      the test runner and is not counted
                                      as passed.

  Proposed                            A project verification criterion
                                      has been defined but has not yet
                                      been executed.
  -----------------------------------------------------------------------

## 7.3 Functional Requirements Traceability

  -----------------------------------------------------------------------------------------------------------------------------
  Requirement ID Source File / Component      Source Method                              Verification Evidence   Status
  -------------- ---------------------------- ------------------------------------------ ----------------------- --------------
  FR-01          AdministrationService.java   `getGlobalProperty(String)`                Service contract and    Source
                                                                                         relevant test mapping   Reviewed

  FR-02          AdministrationService.java   `getGlobalProperty(String, String)`        Default-value behavior  Source
                                                                                         review                  Reviewed

  FR-03          AdministrationService.java   `getGlobalPropertyObject(String)`          Method contract review  Source
                                                                                                                 Reviewed

  FR-04          AdministrationService.java   `getGlobalPropertyByUuid(String)`          UUID retrieval review   Source
                                                                                                                 Reviewed

  FR-05          AdministrationService.java   `getGlobalPropertiesByPrefix(String)`      Prefix retrieval review Source
                                                                                                                 Reviewed

  FR-06          AdministrationService.java   `getGlobalPropertiesBySuffix(String)`      Suffix retrieval review Source
                                                                                                                 Reviewed

  FR-07          AdministrationService.java   `getAllGlobalProperties()`                 Service contract review Source
                                                                                                                 Reviewed

  FR-08          AdministrationService.java   `setGlobalProperty(String, String)`        Save behavior review    Source
                                                                                                                 Reviewed

  FR-09          AdministrationService.java   `updateGlobalProperty(String, String)`     Existing-property       Source
                                                                                         update review           Reviewed

  FR-10          AdministrationService.java   `saveGlobalProperty(GlobalProperty)`       Object persistence      Source
                                                                                         review                  Reviewed

  FR-11          AdministrationService.java   `purgeGlobalProperty(GlobalProperty)`      Authorization and       Source
                                                                                         removal review          Reviewed

  FR-12          AdministrationService.java   `getSystemVariables()`                     Service contract review Source
                                                                                                                 Reviewed

  FR-13          AdministrationService.java   `getSystemInformation()`                   Service contract review Source
                                                                                                                 Reviewed

  FR-14          AdministrationService.java   `executeSQL(String, boolean)`              SQL restrictions and    Source
                 and DatabaseUtil.java                                                   authorization review    Reviewed

  FR-15          AdministrationService.java   `getImplementationId()`                    Method contract review  Source
                                                                                                                 Reviewed

  FR-16          AdministrationService.java   `setImplementationId(ImplementationId)`    Save/update behavior    Source
                                                                                         review                  Reviewed

  FR-17          AdministrationService.java   `getAllowedLocales()`                      Locale method review    Source
                                                                                                                 Reviewed

  FR-18          AdministrationService.java   `getPresentationLocales()`                 Presentation locale     Source
                                                                                         review                  Reviewed

  FR-19          UserService.java /           `createUser(...)`                          User creation           Pending Test
                 UserServiceImpl.java                                                    implementation review   Mapping

  FR-20          UserService.java /           `saveUser(User)`                           User persistence review Pending Test
                 UserServiceImpl.java                                                                            Mapping

  FR-21          UserService.java             `getUser(Integer)`                         User ID retrieval       Source
                                                                                         review                  Reviewed

  FR-22          UserService.java             `getUserByUsername(String)`                Username retrieval      Source
                                                                                         review                  Reviewed

  FR-23          UserService.java             `getUserByUuid(String)`                    UUID retrieval review   Source
                                                                                                                 Reviewed

  FR-24          UserService.java             `getUsers(...)`, `getUsersByRole(...)`     Search and role-filter  Source
                                                                                         review                  Reviewed

  FR-25          UserService.java /           `getUserByUsernameOrEmail(...)`            Exact signature and     Pending Source
                 UserServiceImpl.java                                                    implementation          Verification
                                                                                         confirmation            

  FR-26          UserService.java             `retireUser(User, String)`                 Retirement behavior     Source
                                                                                         review                  Reviewed

  FR-27          UserService.java             `unretireUser(User)`                       Restoration behavior    Source
                                                                                         review                  Reviewed

  FR-28          UserService.java /           `purgeUser(...)`                           Purge and cascade       Source
                 UserServiceImpl.java                                                    restriction review      Reviewed

  FR-29          UserService.java             `hasDuplicateUsername(...)`                Duplicate-check         Source
                                                                                         behavior review         Reviewed

  FR-30          UserService.java /           `generateSystemId()`                       Identifier-generation   Pending Test
                 UserServiceImpl.java                                                    review                  Mapping

  FR-31          UserService.java             `getAllRoles()`                            Role retrieval review   Source
                                                                                                                 Reviewed

  FR-32          UserService.java             `getRole(...)`, `getRoleByUuid(...)`       Role retrieval review   Pending Exact
                                                                                                                 Mapping

  FR-33          UserService.java             `saveRole(Role)`                           Role persistence review Source
                                                                                                                 Reviewed

  FR-34          UserService.java             `purgeRole(Role)`                          Role removal            Source
                                                                                         constraints review      Reviewed

  FR-35          UserService.java             `getAllPrivileges()`                       Privilege retrieval     Source
                                                                                         review                  Reviewed

  FR-36          UserService.java             `getPrivilege(...)`,                       Privilege retrieval     Pending Exact
                                              `getPrivilegeByUuid(...)`                  review                  Mapping

  FR-37          UserService.java             `savePrivilege(Privilege)`                 Privilege persistence   Source
                                                                                         review                  Reviewed

  FR-38          UserService.java             `purgePrivilege(Privilege)`                Privilege removal       Source
                                                                                         constraints review      Reviewed

  FR-39          UserService.java             `checkPrivileges(...)`                     Authorization review    Pending Exact
                                                                                                                 Mapping

  FR-40          UserService.java             `changePassword(...)`                      Password validation and Source
                                                                                         service review          Reviewed

  FR-41          UserService.java             `changeHashedPassword(...)`                Credential and          Pending
                                                                                         safeguard review        Supporting
                                                                                                                 Review

  FR-42          UserService.java             `getSecretQuestion(User)`                  Secret-question         Source
                                                                                         retrieval review        Reviewed

  FR-43          UserService.java             `changeQuestionAnswer(...)`                Secret-question update  Source
                                                                                         review                  Reviewed

  FR-44          UserService.java             `isSecretAnswer(...)`                      Secret-answer           Source
                                                                                         verification review     Reviewed

  FR-45          UserService.java /           `changePasswordUsingSecretAnswer(...)`     Recovery workflow       Pending Exact
                 UserServiceImpl.java                                                    review                  Mapping

  FR-46          UserService.java /           `setUserActivationKey(...)`                Activation-key          Pending
                 UserServiceImpl.java                                                    generation review       Supporting
                                                                                                                 Review

  FR-47          UserService.java             `getUserByActivationKey(...)`              Activation-key lookup   Source
                                                                                         review                  Reviewed

  FR-48          UserService.java /           `changePasswordUsingActivationKey(...)`    Full recovery workflow  Pending Exact
                 UserServiceImpl.java                                                    review                  Mapping

  FR-49          UserService.java             `unlockUser(User)`                         Account unlock review   Source
                                                                                                                 Reviewed

  FR-50          UserService.java             `isLockedOut(User)`                        Lockout status review   Source
                                                                                                                 Reviewed

  FR-51          UserService.java             `getLastLoginTime(User)`                   Last-login retrieval    Pending Exact
                                                                                         review                  Mapping

  FR-52          UserService.java             `setUserProperty(...)`                     User-property update    Pending Exact
                                                                                         review                  Mapping

  FR-53          UserService.java             `removeUserProperty(...)`                  User-property removal   Pending Exact
                                                                                         review                  Mapping

  FR-54          UserService.java             `saveUserProperty(...)`                    Property persistence    Pending Exact
                                                                                         review                  Mapping

  FR-55          UserService.java             `saveUserProperties(...)`                  Bulk property           Pending Exact
                                                                                         persistence review      Mapping

  FR-56          UserService.java             `getSecurityState(...)`                    Security-state          Source
                                                                                         retrieval review        Reviewed

  FR-57          UserService.java             `saveSecurityState(...)`                   Security-state save     Source
                                                                                         review                  Reviewed

  FR-58          UserService.java             `saveSecurityStateIfValueMatches(...)`     Conditional update      Source
                                                                                         review                  Reviewed

  FR-59          UserService.java             `deleteSecurityState(...)`                 Security-state deletion Source
                                                                                         review                  Reviewed

  FR-60          UserService.java             `deleteSecurityStateIfValueMatches(...)`   Conditional deletion    Source
                                                                                         review                  Reviewed

  FR-61          UserService.java             `incrementSecurityState(...)`              Increment behavior      Source
                                                                                         review                  Reviewed

  FR-62          UserService.java             `getDefaultLocaleForUser(...)`             Default locale behavior Pending Exact
                                                                                         review                  Mapping
  -----------------------------------------------------------------------------------------------------------------------------

**Important:** The RTM above is a consolidated mapping. Any entry marked
Pending must remain pending until the exact method signature and
supporting implementation are confirmed against the pinned commit. A
source declaration alone is not proof that a test passed.

## 7.4 Non-Functional Requirements Traceability

  --------------------------------------------------------------------------------------
  Requirement ID    Source / Evidence               Verification       Status
                                                    Method             
  ----------------- ------------------------------- ------------------ -----------------
  NFR-01            Service authorization           Authorized and     Not Yet Tested
                    declarations                    unauthorized       
                                                    caller tests       

  NFR-02            UserService and password guard  Password operation Not Yet Tested
                    implementation                  review             

  NFR-03            Credential persistence and      Confirm password   Not Yet Tested
                    LoginCredential-related         storage protection 
                    implementation                                     

  NFR-04            HibernateUserSecurityStateDAO   Controlled         Not Yet Tested
                                                    concurrent update  
                                                    tests              

  NFR-05            DAO implementations             Persistence and    Not Yet Tested
                                                    consistency tests  

  NFR-06            UserServiceImpl role and        Authorization      Not Yet Tested
                    privilege operations            tests              

  NFR-07            User search implementation      Search and         Not Yet Tested
                                                    filtering tests    

  NFR-08            Logging and security-related    Review diagnostic  Proposed
                    implementation                  output using       
                                                    synthetic data     

  NFR-09            AdministrationService locale    Locale retrieval   Not Yet Tested
                    methods                         tests              

  NFR-10            SRS and verification records    Documentation      Proposed
                                                    review             

  NFR-11            UserService authorization and   Authorized and     Not Yet Tested
                    protected-account checks        unauthorized       
                                                    operation tests    

  NFR-12            Password validation             Valid and invalid  Not Yet Tested
                    implementation                  password tests     

  NFR-13            Activation and recovery token   Token-generation   Not Yet Tested
                    implementation                  review             

  NFR-14            Activation-key validation       Validity and       Not Yet Tested
                    implementation                  expiry tests       

  NFR-15            Logging annotations and         Synthetic          Not Yet Tested
                    configuration                   credential logging 
                                                    review             

  NFR-16            Transaction declarations        Transaction and    Not Yet Tested
                                                    persistence tests  

  NFR-17            Security-state transaction      Isolation and      Not Yet Tested
                    configuration                   concurrency tests  

  NFR-18            Role and privilege cache        Cache invalidation Not Yet Tested
                    behavior                        tests              

  NFR-19            UserPasswordGuard integration   Credential         Not Yet Tested
                                                    mutation tests     
  --------------------------------------------------------------------------------------

# 8. External Interface Requirements

## 8.1 User Interface

This SRS does not introduce a new graphical user interface.

The selected project focuses on OpenMRS Core API services. Other OpenMRS
distributions or modules may provide presentation interfaces that use
these services.

Visual layout, navigation, and screen-level behavior are outside the
verified scope of this document.

## 8.2 Internal Software Interfaces

  -----------------------------------------------------------------------
  Interface                           Purpose
  ----------------------------------- -----------------------------------
  AdministrationService               Exposes administrative service
                                      operations

  AdministrationServiceImpl           Implements administrative service
                                      behavior

  UserService                         Exposes user-management and
                                      security operations

  UserServiceImpl                     Implements user-management and
                                      security behavior

  AdministrationDAO                   Provides administration persistence
                                      abstraction

  UserDAO                             Provides user persistence
                                      abstraction

  UserSecurityStateDAO                Provides security-state persistence
                                      abstraction

  Spring Authorization                Applies the relevant access-control
                                      rules

  Hibernate                           Supports object-relational
                                      persistence
  -----------------------------------------------------------------------

## 8.3 External REST Interface

OpenMRS provides REST Web Services documentation describing the REST
API.

The REST interface belongs to the broader OpenMRS application ecosystem
and should not be confused with the Java AdministrationService or
UserService interfaces.

REST clients interact with supported endpoints and use the
authentication mechanisms documented by the REST API.

## 8.4 Database Interface

The selected DAO implementations interact with a relational database
through Hibernate and relevant database operations.

The DAO layer provides persistence operations for user information and
security-state data.

The reviewed security-state implementation includes database operations
intended to coordinate updates and conditional changes.

## 8.5 Security Interface

Protected service operations are subject to the relevant OpenMRS
privileges and permissions.

The security requirements may be expressed through service-level
authorization declarations and supporting implementation checks.

Operations must be reviewed according to the exact authorization
conditions associated with each method.

## 8.6 Error and Exception Interface

Invalid input, missing records, unauthorized requests, and prohibited
operations may result in service-level or DAO-level exceptions.

The exact exception type depends on the individual operation and its
implementation.

The SRS does not assume that all failures produce the same exception.

# 9. Acceptance and Verification Plan

## 9.1 Verification Objectives

The verification process aims to determine whether:

-   Requirements are supported by the selected source code.
-   Service methods implement the documented operations.
-   Authorization restrictions are applied where required.
-   Persistence operations behave according to the service contract.
-   Security-state operations preserve the expected behavior.
-   The documentation accurately represents test results.
-   Requirements with missing evidence are clearly identified.

## 9.2 Verification Methods

The project uses the following verification methods:

-   Source-code inspection.
-   Service-contract review.
-   Implementation review.
-   Unit-test execution.
-   Integration-test execution where available.
-   Authorization testing.
-   Database persistence review.
-   Requirements traceability review.
-   Documentation consistency review.

## 9.3 Test Execution Evidence

The recorded Maven command is:

``` bash
mvn -pl api -Dtest=AdministrationServiceTest,UserServiceTest test
```

The reported results are:

  Metric                        Result
  -------------------- ---------------
  Tests Run                        317
  Failures                           0
  Errors                             0
  Skipped                            5
  Maven Build Result     BUILD SUCCESS

The execution completed successfully with zero failures and zero errors.

Five tests were skipped and must not be counted as passed tests.

The results provide evidence for the execution of the two selected test
classes. They do not prove that all 62 functional requirements and 19
non-functional requirements have been independently verified.

## 9.4 Test Result Interpretation

The Maven result confirms that the recorded test command completed with
a successful build result.

The test report indicates:

-   No reported test failures.
-   No reported test errors.
-   Five skipped tests.
-   Successful Maven build completion.

The successful build should not be interpreted as proof that every
documented requirement is satisfied.

Requirements that do not have direct test evidence must remain marked as
not yet tested or pending verification.

## 9.5 Skipped Test Handling

The five skipped tests must be documented as skipped rather than passed.

The detailed test report should be retained as supporting evidence.

The final submission should include the exact skipped test names only
after confirming them against the Surefire XML reports.

## 9.6 Proposed Verification Scenarios

The following scenarios are proposed verification activities. They are
not presented as completed tests.

  -----------------------------------------------------------------------
  Test ID                 Related Requirement     Proposed Verification
  ----------------------- ----------------------- -----------------------
  TC-01                   FR-01                   Retrieve an existing
                                                  global property by
                                                  name.

  TC-02                   FR-02                   Request a missing
                                                  property with a
                                                  supplied default value.

  TC-03                   FR-03                   Retrieve a
                                                  GlobalProperty object
                                                  by name.

  TC-04                   FR-04                   Retrieve a property
                                                  using a valid UUID and
                                                  test an unknown UUID.

  TC-05                   FR-05                   Retrieve properties
                                                  using a known prefix.

  TC-06                   FR-06                   Retrieve properties
                                                  using a known suffix.

  TC-07                   FR-07                   Retrieve all global
                                                  properties using an
                                                  authorized caller.

  TC-08                   FR-08                   Save a global property
                                                  and retrieve its value.

  TC-09                   FR-09                   Update an existing
                                                  property and test the
                                                  missing-property case.

  TC-10                   FR-10                   Save a GlobalProperty
                                                  object and verify
                                                  persistence.

  TC-11                   FR-11                   Test authorized and
                                                  unauthorized property
                                                  removal.

  TC-12                   FR-12                   Retrieve registered
                                                  system variables.

  TC-13                   FR-13                   Retrieve system
                                                  information using an
                                                  authorized caller.

  TC-14                   FR-14                   Verify SQL execution
                                                  restrictions and
                                                  authorization behavior.

  TC-15                   FR-15                   Retrieve the
                                                  implementation
                                                  identifier when
                                                  configured and when
                                                  absent.

  TC-16                   FR-16                   Set or update a valid
                                                  implementation
                                                  identifier.

  TC-17                   FR-17                   Retrieve configured
                                                  allowed locales.

  TC-18                   FR-18                   Retrieve presentation
                                                  locales.

  TC-19                   FR-19                   Create a user with
                                                  valid information.

  TC-20                   FR-20                   Save a user and verify
                                                  persisted information.

  TC-21                   FR-21                   Retrieve a known user
                                                  by numeric identifier.

  TC-22                   FR-22                   Retrieve a user by
                                                  username.

  TC-23                   FR-23                   Retrieve a user by
                                                  UUID.

  TC-24                   FR-24                   Search users using
                                                  supported criteria and
                                                  role filters.

  TC-25                   FR-25                   Verify username or
                                                  email retrieval where
                                                  supported.

  TC-26                   FR-26                   Retire a test user and
                                                  verify the resulting
                                                  status.

  TC-27                   FR-27                   Restore a retired user
                                                  and verify the
                                                  resulting status.

  TC-28                   FR-28                   Purge a test user and
                                                  verify cascade
                                                  restrictions.

  TC-29                   FR-29                   Compare duplicate and
                                                  unused usernames.

  TC-30                   FR-30                   Verify system
                                                  identifier generation
                                                  behavior.

  TC-31                   FR-31                   Retrieve all roles.

  TC-32                   FR-32                   Retrieve a role by its
                                                  supported identifier.

  TC-33                   FR-33                   Save a role and verify
                                                  its persisted
                                                  information.

  TC-34                   FR-34                   Purge an eligible role
                                                  and verify
                                                  protected-role
                                                  restrictions.

  TC-35                   FR-35                   Retrieve all
                                                  privileges.

  TC-36                   FR-36                   Retrieve a privilege by
                                                  its supported
                                                  identifier.

  TC-37                   FR-37                   Save a privilege and
                                                  verify persistence.

  TC-38                   FR-38                   Purge an eligible
                                                  privilege and verify
                                                  applicable constraints.

  TC-39                   FR-39                   Test privilege
                                                  evaluation for
                                                  permitted and
                                                  non-permitted callers.

  TC-40                   FR-40                   Change a password using
                                                  valid and invalid
                                                  supplied credentials.

  TC-41                   FR-41                   Review the
                                                  hashed-password
                                                  operation using
                                                  controlled test data.

  TC-42                   FR-42                   Retrieve a configured
                                                  secret question.

  TC-43                   FR-43                   Update a secret
                                                  question and answer.

  TC-44                   FR-44                   Verify correct and
                                                  incorrect secret
                                                  answers.

  TC-45                   FR-45                   Test the supported
                                                  secret-answer
                                                  password-change
                                                  workflow.

  TC-46                   FR-46                   Review activation-key
                                                  generation and
                                                  association with the
                                                  intended user.

  TC-47                   FR-47                   Retrieve a user using a
                                                  valid activation key
                                                  and test unknown keys.

  TC-48                   FR-48                   Test the supported
                                                  activation-key
                                                  password-change
                                                  workflow.

  TC-49                   FR-49                   Unlock a locked test
                                                  account.

  TC-50                   FR-50                   Evaluate lockout status
                                                  for locked and unlocked
                                                  test accounts.

  TC-51                   FR-51                   Retrieve last-login
                                                  information where
                                                  available.

  TC-52                   FR-52                   Set or update a user
                                                  property.

  TC-53                   FR-53                   Remove a user property
                                                  and verify its absence.

  TC-54                   FR-54                   Save an individual user
                                                  property and verify
                                                  persistence.

  TC-55                   FR-55                   Save multiple user
                                                  properties and verify
                                                  the expected values.

  TC-56                   FR-56                   Retrieve existing and
                                                  missing security-state
                                                  entries.

  TC-57                   FR-57                   Save a security-state
                                                  value and retrieve it.

  TC-58                   FR-58                   Test conditional
                                                  security-state updates
                                                  with matching and
                                                  non-matching values.

  TC-59                   FR-59                   Delete a security-state
                                                  entry and verify its
                                                  absence.

  TC-60                   FR-60                   Test conditional
                                                  deletion using matching
                                                  and non-matching
                                                  values.

  TC-61                   FR-61                   Increment a
                                                  security-state value
                                                  and verify the
                                                  resulting value.

  TC-62                   FR-62                   Test default locale
                                                  retrieval with and
                                                  without an explicit
                                                  user locale property.
  -----------------------------------------------------------------------

## 9.7 Verification Acceptance Criteria

A requirement may be marked as verified only when:

1.  Its source method or documented project criterion is identified.
2.  The relevant implementation behavior has been reviewed.
3.  A suitable verification method has been selected.
4.  The relevant test or review has actually been completed.
5.  The result has been recorded.
6.  The evidence is consistent with the pinned source revision.

A proposed test case must remain marked Not Yet Tested until it has
actually been executed.

# 10. Assumptions, Constraints, Risks, and Limitations

## 10.1 Assumptions

-   The selected OpenMRS source commit represents the version used for
    this project analysis.
-   The selected services represent a limited study area within OpenMRS
    Core.
-   Authorization behavior depends on the applicable OpenMRS
    configuration.
-   The recorded Maven results correspond to the command listed in this
    document.
-   Both team members use the same source revision when reviewing
    requirements.
-   Supporting implementation details must be checked against the same
    source revision.

## 10.2 Constraints

-   The original OpenMRS source code is not modified by this
    documentation project.
-   Requirements must be traceable to source code, official
    documentation, or explicitly identified project criteria.
-   Source-specific behavior must not be generalized to all OpenMRS
    releases.
-   Test results must reflect actual execution evidence.
-   Proposed verification activities must not be reported as completed
    tests.

## 10.3 Risks

  -----------------------------------------------------------------------
  Risk                    Potential Impact        Mitigation
  ----------------------- ----------------------- -----------------------
  Different source        Inconsistent analysis   Use one recorded commit
  revisions               results                 hash

  Skipped tests           Incomplete verification Record skipped tests
                          evidence                separately

  Incomplete requirement  Some behaviors may      Maintain and review the
  coverage                remain unverified       RTM

  Incorrect method        Requirements may be     Verify exact method
  mapping                 linked to unrelated     signatures
                          source code             

  Environment differences Test behavior may       Record relevant runtime
                          differ between          and database versions
                          environments            

  Unsupported assumptions Incorrect system        Separate source facts
                          behavior may be         from assumptions
                          documented              

  Incomplete              Important interfaces or Conduct a final
  documentation           constraints may be      document review
                          omitted                 
  -----------------------------------------------------------------------

## 10.4 Limitations

This SRS is based on a focused analysis of selected OpenMRS Core
components.

It is not:

-   A complete OpenMRS specification.
-   A complete source-code audit.
-   A full security assessment.
-   A complete performance evaluation.
-   Proof that every documented requirement has passed an independent
    test.

Some quality requirements represent proposed verification criteria and
require further testing before acceptance.

## 10.5 Items Requiring Final Confirmation

Before final submission, the team should confirm:

-   The exact source commit.
-   The method signatures used in the RTM.
-   Supporting DAO and security implementation details.
-   Exact test class names and execution reports.
-   The course and instructor details.
-   The accuracy of team contribution descriptions.
-   The final document formatting and page count.

# 11. Team Contributions

  -----------------------------------------------------------------------
  Team Member             Student ID              Responsibilities
  ----------------------- ----------------------- -----------------------
  Raghad Haitham Abu      202510569               Review
  Afifeh                                          AdministrationService
                                                  and UserServiceImpl;
                                                  extract and document
                                                  functional
                                                  requirements; prepare
                                                  use cases; consolidate
                                                  and organize the SRS.

  Ghina Mohammad Maher    202310276               Review DAO and
  Nazmi Sadeq                                     supporting
                                                  security/password
                                                  behavior; contribute
                                                  non-functional and
                                                  security requirements;
                                                  review RTM mappings,
                                                  references, and
                                                  document consistency.

  Both Team Members       ---                     Agree on the source
                                                  revision; cross-review
                                                  requirements; review
                                                  verification evidence;
                                                  record test results;
                                                  approve the final
                                                  document.
  -----------------------------------------------------------------------

The contribution descriptions should be confirmed by both students
before submission to ensure they accurately represent the work
completed.

## 11.1 Joint Review Responsibilities

Both team members are responsible for:

-   Confirming the selected source revision.
-   Reviewing the functional and non-functional requirements.
-   Checking requirement-to-source traceability.
-   Distinguishing completed tests from proposed tests.
-   Reviewing the use cases and external interfaces.
-   Checking references and source links.
-   Reviewing the final exported PDF.
-   Approving the final submission.

# 12. References

1.  OpenMRS Core Repository. https://github.com/openmrs/openmrs-core
2.  OpenMRS Core -- AdministrationService.java.
    https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/AdministrationService.java
3.  OpenMRS Core -- UserService.java.
    https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/UserService.java
4.  OpenMRS Core -- UserServiceImpl.java.
    https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/impl/UserServiceImpl.java
5.  OpenMRS Core -- HibernateUserDAO.java.
    https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserDAO.java
6.  OpenMRS Core -- HibernateUserSecurityStateDAO.java.
    https://github.com/openmrs/openmrs-core/blob/9119330f2d6fe27c7ca4a2881f749093a26efdbc/api/src/main/java/org/openmrs/api/db/hibernate/HibernateUserSecurityStateDAO.java
7.  OpenMRS Wiki -- Architecture.
    https://openmrs.atlassian.net/wiki/spaces/docs/pages/539361372/Architecture
8.  OpenMRS REST API Documentation. https://rest.openmrs.org/
9.  OpenMRS Core Repository -- Source Revision. Commit:
    `9119330f2d6fe27c7ca4a2881f749093a26efdbc`

# 13. Appendix A -- Source Revision and Test Evidence

## A.1 Source Repository

**Repository:** https://github.com/openmrs/openmrs-core.git

**Reviewed Commit:**

`9119330f2d6fe27c7ca4a2881f749093a26efdbc`

The commit hash identifies the source revision selected for this project
analysis.

## A.2 Test Execution Command

The recorded command is:

``` bash
mvn -pl api -Dtest=AdministrationServiceTest,UserServiceTest test
```

## A.3 Test Summary

  Test Metric             Result
  -------------- ---------------
  Tests Run                  317
  Failures                     0
  Errors                       0
  Skipped                      5
  Build Status     BUILD SUCCESS

## A.4 Test Interpretation

The recorded test execution completed successfully.

The result confirms that the selected test execution reported zero
failures and zero errors. Five tests were skipped and are not counted as
passed.

The result is limited to the test classes and execution command recorded
above. It does not establish that all functional and non-functional
requirements have been independently verified.

## A.5 Source Review Checklist

-   Review `AdministrationService.java`.
-   Review `AdministrationServiceImpl.java`.
-   Review `UserService.java`.
-   Review `UserServiceImpl.java`.
-   Review `HibernateUserDAO.java`.
-   Review `HibernateUserSecurityStateDAO.java`.
-   Review supporting password and credential classes.
-   Review the relevant automated test classes.
-   Confirm method signatures against the selected commit.

# 14. Appendix B -- Verification Status and Final Submission Checklist

## B.1 Verification Status

  Item                                        Status
  ------------------------------------------- -----------------------
  Source repository identified                Recorded
  Source commit identified                    Recorded
  Administration requirements documented      Documented
  User-management requirements documented     Documented
  Security requirements documented            Documented
  Use cases documented                        Documented
  Requirements traceability matrix included   Included
  Proposed verification scenarios included    Included
  Selected Maven tests executed               Reported
  Test failures                               0
  Test errors                                 0
  Skipped tests                               5
  All requirements independently verified     Not yet established
  Full security audit                         Outside project scope
  Performance benchmark                       Not yet performed

## B.2 Final Submission Checklist

Before submitting the final document:

-   [ ] Confirm the student names and university IDs.
-   [ ] Confirm the course and instructor information.
-   [ ] Confirm that the source commit is correct.
-   [ ] Check the exact source method names and signatures in the RTM.
-   [ ] Confirm that pending requirements remain clearly identified.
-   [ ] Confirm that test results match the Surefire reports.
-   [ ] Confirm that skipped tests are not counted as passed.
-   [ ] Review all use cases for consistency.
-   [ ] Update the automatic table of contents in Word.
-   [ ] Add page numbers.
-   [ ] Check table formatting and page breaks.
-   [ ] Export the document to PDF.
-   [ ] Review the exported PDF from beginning to end.
-   [ ] Confirm that both team members approve the final document.
-   [ ] Commit the final documentation files to the project repository.

------------------------------------------------------------------------

**End of Document**
