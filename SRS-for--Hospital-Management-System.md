## 1. Introduction


## 1.1 Purpose

This document describes the software requirements for the Hospital Management System (HMS), a stand-alone program designed to efficiently manage hospital operations including medical record processing, patient registration, doctor and appointment scheduling, and emergency care services.

## 1.2 Document Conventions

Bold font is used to highlight important information.
Features are listed with bullet points (-).
Numbering follows IEEE SRS format (e.g., 2.1, 2.2).
Technical terms are used consistently.

## 1.3 Intended Audience and Reading Suggestions

**Developers:** for system design and planning.

**Project Managers:** to monitor progress.
Testers: to design test cases.
End Users: such as doctors and patients.
Documentation Authors: to write manuals.

Start with Sections 1 & 2 for context, then review the rest.

## 1.4 Product Scope

Automates hospital tasks (appointments, records, emergencies, data tracking)
Improves communication, reduces human error
Designed for both web and mobile platforms

## 1.5 References

IEEE Std 830-1998: Link
OpenMRS: Link
MySQL: Link
Google Wallet API: Link
Dropbox for Developers: Link

## 2. Overall Description


## 2.1 Product Perspective

HMS is a self-contained software to automate hospital operations such as patient data, appointments, billing, and inventory.

## 2.2 Product Functions

Register

Login

Doctor Scheduling and Management

Appointment Booking

Medical Records Management

Room and Bed Allocation

Emergency Care Handling

Feedback and Complaint Management

Filtered Searching

Health History and Report Access

## 2.3 User Classes and Characteristics

**Doctors:** moderate technical skills, manage appointments and records

**Patients:** basic users, book and view appointments

## 2.4 Operating Environment

**Hardware:** Core i5, 8GB RAM+, mobile support

**OS:** Windows 10/11, Android, iOS

**Browsers:** Chrome, Firefox, Edge

**Database:** MySQL

## 2.5 Design and Implementation Constraints

Real-time database access

Simultaneous multi-user access may slow updates

## 2.6 User Documentation

User Manual

Quick Start Guide

Online Help System

## 2.7 Assumptions and Dependencies

Stable internet connection

Reliable SQL/database functionality

Regulatory changes may affect compliance

## 3. External Interface Requirements


### 3.1 User Interfaces

_The user-friendly graphical interface of the Hospital Management System will make it easy for all users (patients, doctors, admin staff) and everyone: standard iconography, appropriately named navigation buttons (Home, Doctor, Patient, Appointments etc. ) as well as tooltips that make it easier for the user for guidance._

_All screens have other common interface elements (the logo header, search bars and a easy to use navigation sidebar); standard buttons such as Submit, Cancel, Back, Help and everything else that’s provided on the screen are found consistently on related screens. Error messages are displayed in pop-up alerts and the directions provided are clearly described. For over time, the font styles and colors are chosen to be visually appealing and easy to read._

_Some sample user interface components include:_

* _Login screen with username and password fields_
* _Dashboard displaying daily reports and system stats_
* _Patient Record Form with dropdowns, checkboxes, and calendar input_
* _Appointment Booking Page with calendar view and doctor selection_
* _Billing Page showing charges and payment summary in tabular form_

_It 's responsive in that it will fit on screen sizes different from your monitor and will be usable on your desktops / laptops or tablets._


### 3.2 Hardware Interfaces

_This system is intended to run on general-purpose computing devices such as:_

* _**Operating System:** Windows 10 or Windows 11_
* _**Processor:** Intel Core i3 or above (1.7 GHz minimum speed recommended)_
* _**RAM:** Minimum 2 GB (4 GB or more recommended for smooth performance)_
* _**Storage:** At least 500 MB of free disk space for application and local database files_
* _**Input Devices:** Keyboard and mouse/touchpad_
* _**Display:** Any standard monitor with 1024x768 resolution or higher_

_No special hardware components are required beyond common office equipment._


### 3.3 Software Interfaces

The system is developed using widely adopted web technologies and tools:

**Languages Used:** HTML, CSS, JavaScript
**Database:** MySQL
**Server Environment:** XAMPP
**IDE:** Visual Studio Code
**Platform Compatibility:** Windows 10/11

The application interacts with the MySQL database to store and retrieve information such as doctor
details, patient details, login, register, appointment records and reports. SQL queries are used to
perform CRUD (Create, Read, Update, Delete) operations.

Although it's a standalone web-based application hosted on a local server via XAMPP, it can be extended in the future to connect with cloud services or APIs (e.g., for SMS/email notifications, online payments, or third-party lab results).


### 3.4 Communications Interfaces

_Since the system is running on a local server set-up (using XAMPP), communication is almost exclusively on the local machine or network. It is compatible with standard internet protocols such as:_

_**HTTP/HTTPS:** For accessing the application via a browser_
_**FTP **(optional: backups / updates): Uploading files to / from remote servers (if required in future_
_updates)_

_If it is extended to online use, the use of secure communication ( HTTPS and encrypted connections)_
_will be recommended in data protection perspective (no browser-specific dependencies — the_
_system is tested on common browsers such as Chrome and Firefox._

## 4. System Features
This chapter provides an overview of the core functionalities of the hospital management system, which are detailed here. Within every healthcare industry section, a unique feature is described as improving physician and patient productivity. Regarding system setup, administrator status is not required for intuitive user interaction. The features smoothly allow users to experience doing hospital-related tasks, starting from registering to accessing health reports. [1][2]

## 4.1 Register
**Description:** New users (patients and doctors) may create accounts.

**Functional Requirements:**
* Name, email, phone, as well as password, enable user registration.
* Email verification or password verification activates accounts.
* At registration time users are able to choose just what their role will be. The role can be as a doctor or as a patient.
* There is a unique identifier for each account that exists.

## 4.2 Login
**Description:** Current users can access their accounts securely.

**Functional Requirements:**
* Users can enter using a password plus email/username.
* Dashboards for use with role-based redirection, either by doctor or by patient.
* Passwords are encrypted.

## 4.3 Doctor Scheduling and Management
**Description:** Doctors may set when they are free for scheduled meetings, so management knows.

**Functional Requirements:**
* Time slots that are available can be created by the doctors.
* People can change slots or remove them.
* Patient booking depends solely on available slots.

## 4.4 Appointment Booking
**Description:** Allows patients to schedule appointments with doctors.

**Functional Requirements:**
* Patients select doctors through name or specialty.
* People see dates and times available when they request appointments.
* Patients can cancel appointments.

## 4.5 Medical Records Management
**Description:** Maintains and manages health-related data of patients.

**Functional Requirements:**
* Doctors input diagnoses and also input prescriptions and test results.
* They can view patients' records, but they cannot modify them.
* Stored securely, records can be downloaded as well.
* A record of history is kept.

## 4.6 Room and Bed Allocation
**Description:** Inpatients are assigned to hospital rooms in addition to beds.

**Functional Requirements:**
* Rooms are assigned to patients depending on availability.
* Records comprise the duration of stay and also the room type.
* Rooms are released automatically upon their discharge.

## 4.7 Emergency Case Handling
**Description:** A form deals with the description of emergency requests.

**Functional Requirements:**
* Patients can submit emergency forms with the required information.
* Alerts reach doctors immediately. It is possible because of the system.
* Timestamps are indicators of when forms get stored and then prioritized.

## 4.8 Feedback and Complaint Management
**Description:** Patients can submit suggestions or complaints using this option.
 
**Functional Requirements:**
* A form that patients can access is available. They can submit feedback or issues via it.
* Doctors can view the complaints and address those complaints.

## 4.9 Filtered Searching Process
**Description:** System data is searchable by users. System data is also filterable by users.

**Functional Requirements:**
The availability is checked for you while you are filtering options like the doctor name and the specialty and the date.

## 4.10 Health History and Reports Access
**Description:** Patients are given access that is for their full health records.

**Functional Requirements:**
* Visits plus diagnoses are shown. This display is chronological.
* Reports can be viewed and downloaded by the users.
* Access is read-only for security.


## 5. Other Nonfunctional Requirements


## 5.1 Performance Requirements

Real-time database updates
Handle multiple users

## 5.2 Safety Requirements

Rollback on failure to avoid data loss

## 5.3 Security Requirements

User authentication
Data encryption and access control
Regular audits

## 5.4 Software Quality Attributes

**Availability:** 99.5% uptime
**Usability:** Easy UI for all users
**Maintainability:** Modular and documented code
**Flexibility:** Easy to update
**Robustness:** Handles errors gracefully
**Correctness:** Accurate real-time results
**Search Efficiency:** Fast filtering

## 5.5 Business Rules

Only registered users can access features

Role-based access: doctors vs patients

Appointments with available doctors only
Read-only patient record access
Emergency cases prioritized
Complaints must come from registered users
Search returns role-specific data only