Assignment 2: Software Requirements Specification
Project: University Library Management System
Prepared by: Malaika, Wadana, Maheen
Course: Introduction to Software Engineering
1. Introduction
The University Library Management System is designed to help organise and manage the daily activities of a university library. The system will support the management of book records, student records, book searching, book issuing and book returning.
This document describes the requirements of the proposed system. It identifies the functions the system should provide, the quality requirements it should meet, the users who will interact with it and the conditions under which it will operate.
1.1 Purpose
The purpose of this Software Requirements Specification (SRS) is to describe the functional and non-functional requirements of the University Library Management System.
It will provide a clear understanding of the system's expected behaviour and serve as a reference for development, testing and project evaluation.
1.2 Scope
The University Library Management System will provide basic facilities for managing university library activities.
The proposed system will:
Maintain book records.
Maintain student records.
Allow users to search for books.
Display book availability.
Allow authorised librarians to record book issues.
Allow authorised librarians to record returned books.
Restrict library record-management functions to authorised staff.
The project focuses on basic library management functions. Additional features such as online payments and advanced reservation services are outside the current project scope.
1.3 Definitions and Abbreviations
Term
Meaning
SRS
Software Requirements Specification
FR
Functional Requirement
NFR
Non-Functional Requirement
Stakeholder
A person affected by or involved with the system
Librarian
A staff member responsible for managing library activities
User Story
A short description of a user's need
Acceptance Criteria
Conditions used to determine whether a requirement has been satisfied
System
The University Library Management System


2. Overall System Description
2.1 Product Perspective
The University Library Management System is a proposed software solution intended to support the daily operations of a university library. It will organise book and student information and help library staff manage borrowing and returning activities.
2.2 Main System Functions
The system is expected to provide the following functions:
Add, update and delete book records.
Register and update student records.
Search for books by title.
Search for books by author.
Display book availability.
Record book issues.
Record returned books.
Restrict record-management functions to authorised staff.
2.3 User Characteristics
User
Characteristics and responsibilities
Student
Searches for books and checks availability
Faculty member
Searches for academic books and learning resources
Librarian
Manages book and student records and handles book issues and returns
Library administrator
Oversees library operations and authorised access

2.4 Operating Environment
The system is intended to operate on a computer or other supported device. Users will interact with it through the interface provided by the implemented application.
The system will require suitable data storage to maintain book, student and borrowing records.
2.5 User Access
Students and faculty members will use the system for searching and viewing book information. Library management functions will be available only to authorised library staff.
3. Functional Requirements
Functional requirements describe the main operations and services that the University Library Management System must provide.
ID
Functional Requirement
Priority
FR-01
The system shall allow authorised staff to add new book records.
High
FR-02
The system shall allow authorised staff to update existing book information.
High
FR-03
The system shall allow authorised staff to delete book records.
Medium
FR-04
The system shall allow authorised staff to register new students.
High
FR-05
The system shall allow authorised staff to update student information.
Medium
FR-06
The system shall allow users to search for books by title.
High
FR-07
The system shall allow users to search for books by author name.
Medium
FR-08
The system shall display whether a book is available or issued.
High
FR-09
The system shall allow authorised librarians to record book issues.
High
FR-10
The system shall allow authorised librarians to record returned books.
High

4. Non-Functional Requirements
Non-functional requirements describe the quality standards and conditions that the University Library Management System should meet.
ID
Non-Functional Requirement
Priority
NFR-01
The system shall provide a clear and understandable interface so users can perform basic tasks without specialised technical knowledge.
High
NFR-02
The system shall restrict book and student record-management functions to authorised library staff.
High
NFR-03
The system shall display search results within 3 seconds under normal operating conditions.
Medium
NFR-04
The system shall maintain accurate and consistent book, student and borrowing records when information is added or updated.
High

5. External Interface Requirements
5.1 User Interface
The system shall provide an understandable interface for students, faculty members, librarians and library administrators.
The interface shall provide appropriate options for searching books and managing library records according to user permissions.
5.2 Hardware Interface
The system shall be accessible through a supported computer or device capable of running the implemented application.
5.3 Software Interface
The system shall use suitable software and data-storage facilities to maintain book, student and borrowing information.
5.4 Communication Interface
If implemented as a network-based application, the system shall communicate through the network connection required by its deployment environment.
6. User Stories
US-05: Record Returned Books
As a librarian, I want to record returned books, so that borrowing records remain updated.
US-06: Add New Books
As a librarian, I want to add new book records, so that newly purchased books can be included in the library system.
US-07: Register Students
As a librarian, I want to register students, so that their library records can be maintained.
US-08: Manage Staff Access
As a library administrator, I want to control access to library management functions, so that important records are protected.
7. Acceptance Criteria
US-05: Record Returned Books
AC-10: The librarian shall be able to select a book that is currently issued.
AC-11: After the return is successfully recorded, the book's availability status shall change to "Available".
US-06: Add New Books
AC-12: The librarian shall be able to enter the required book details, including title, author and book identification number.
AC-13: The system shall save the new book record and display it in the book records.
US-07: Register Students
AC-14: The librarian shall be able to enter the required student information.
AC-15: The system shall save the student record and make it available for authorised library activities.
US-08: Manage Staff Access
AC-16: The system shall allow the library administrator to manage access permissions for library staff.
AC-17: An unauthorised user attempting to access a restricted management function shall be denied access.
