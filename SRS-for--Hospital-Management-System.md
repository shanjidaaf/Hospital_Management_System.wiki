## 1. Introduction

### 1.1 Purpose

_This document describes the software requirements for the Hospital Management System (HMS), a stand-alone program designed to efficiently manage hospital operations including medical record processing, patient registration, doctor and appointment scheduling, and emergency care services._

### 1.2 Document Conventions

_Bold font is used to highlight important information._
_Features are listed with bullet points (-)._
_Numbering follows IEEE SRS format (e.g., 2.1, 2.2)._
_Technical terms are used consistently._

### 1.3 Intended Audience and Reading Suggestions

_**Developers:** for system design and planning._

_**Project Managers:** to monitor progress._
_Testers: to design test cases._
_End Users: such as doctors and patients._
_Documentation Authors: to write manuals._

_Start with Sections 1 & 2 for context, then review the rest._

### 1.4 Product Scope

_Automates hospital tasks (appointments, records, emergencies, data tracking)_
_Improves communication, reduces human error_
_Designed for both web and mobile platforms_

### 1.5 References

_IEEE Std 830-1998: Link_
_OpenMRS: Link_
_MySQL: Link_
_Google Wallet API: Link_
_Dropbox for Developers: Link_

## 2. Overall Description

### 2.1 Product Perspective

**The Hospital Management System (HMS)** is a self-contained software application developed to
streamline and automate key hospital operations such as patient data management, appointment
scheduling, billing, and inventory control. It is designed to replace traditional manual processes,
improve efficiency, reduce human error, and ensure better coordination among hospital
departments
### 2.2 Product Functions

The major functions of the HMS include:
● Register
● Login
● Doctor Scheduling and Management
● Appointment booking
● Medical records management
● Room and bed allocation management
● Emergency care handling (form submission)
● Feedback and complaint management
● Filtered searching process
● Health history and reports access (for patients)

###  2.3 User Classes and Characteristics_

**Doctors: **Can view and update patient records, add prescriptions, view schedules, create available
slots, cancel appointments. Moderate technical skills.
**Patients:** Can access appointment booking and medical history, cancel already booked
appointments General users, minimal technical knowledge.
###  2.4 Operating Environment_

**Hardware: **Desktop PCs (minimum Core i5, 8GB RAM), tablets, smartphones.
**Operating Systems:** Windows 10/11, Android/iOS for mobile apps.
**Browser Support:** Chrome, Firefox, Edge (latest versions).[3]
**Database:** MySQL .[4]

### 2.5 Design and Implementation Constraints_
There will be two major constraints in developing this product:
1. Making real-time updates to the database and allowing access at the same time.
2. Number of users accessing the online database at the same time might affect database
updation speed.

### 2.6 User Documentation_

The following user documentation components will be delivered along with the Hospital
Management System (HMS)
●** User Manual:** A comprehensive guide detailing how to use each module, including
registration, appointment booking, medical record access, and more.
● **Quick Start Guide:** A brief, user-friendly guide for new users to get started quickly with the
main functions.
● **Online Help System:** Context-sensitive help available within the application interface to
guide users through features as they use them.


### 2.7 Assumptions and Dependencies_

● It is assumed that the hospital infrastructure includes reliable internet connectivity to
support real-time updates and cloud database access.
● The system assumes that external components like SQL databases work without critical
bugs/[3][4][5]
● Any change in regulatory policies (e.g., patient data protection laws) might affect system
requirements and compliance modules.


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

_## 4. System Features_
_This chapter provides an overview of the core functionalities of the hospital management system, which are detailed here. Within every healthcare industry section, a unique feature is described as improving physician and patient productivity. Regarding system setup, administrator status is not required for intuitive user interaction. The features smoothly allow users to experience doing hospital-related tasks, starting from registering to accessing health reports. [1][2]_

_## 4.1 Register_
_**Description:** New users (patients and doctors) may create accounts._

_**Functional Requirements:**_
_* Name, email, phone, as well as password, enable user registration._
_* Email verification or password verification activates accounts._
_* At registration time users are able to choose just what their role will be. The role can be as a doctor or as a patient._
_* There is a unique identifier for each account that exists._

_## 4.2 Login_
_**Description:** Current users can access their accounts securely._

_**Functional Requirements:**_
_* Users can enter using a password plus email/username._
_* Dashboards for use with role-based redirection, either by doctor or by patient._
_* Passwords are encrypted._

_## 4.3 Doctor Scheduling and Management_
_**Description:** Doctors may set when they are free for scheduled meetings, so management knows._

_**Functional Requirements:**_
_* Time slots that are available can be created by the doctors._
_* People can change slots or remove them._
_* Patient booking depends solely on available slots._

_## 4.4 Appointment Booking_
_**Description:** Allows patients to schedule appointments with doctors._

_**Functional Requirements:**_
_* Patients select doctors through name or specialty._
_* People see dates and times available when they request appointments._
_* Patients can cancel appointments._

_## 4.5 Medical Records Management_
_**Description:** Maintains and manages health-related data of patients._

_**Functional Requirements:**_
_* Doctors input diagnoses and also input prescriptions and test results._
_* They can view patients' records, but they cannot modify them._
_* Stored securely, records can be downloaded as well._
_* A record of history is kept._

_## 4.6 Room and Bed Allocation_
_**Description:** Inpatients are assigned to hospital rooms in addition to beds._

_**Functional Requirements:**_
_* Rooms are assigned to patients depending on availability._
_* Records comprise the duration of stay and also the room type._
_* Rooms are released automatically upon their discharge._

_## 4.7 Emergency Case Handling_
_**Description:** A form deals with the description of emergency requests._

_**Functional Requirements:**_
_* Patients can submit emergency forms with the required information._
_* Alerts reach doctors immediately. It is possible because of the system._
_* Timestamps are indicators of when forms get stored and then prioritized._

_## 4.8 Feedback and Complaint Management_
_**Description:** Patients can submit suggestions or complaints using this option._
 
_**Functional Requirements:**_
_* A form that patients can access is available. They can submit feedback or issues via it._
_* Doctors can view the complaints and address those complaints._

_## 4.9 Filtered Searching Process_
_**Description:** System data is searchable by users. System data is also filterable by users._

_**Functional Requirements:**_
_The availability is checked for you while you are filtering options like the doctor name and the specialty and the date._

_## 4.10 Health History and Reports Access_
_**Description:** Patients are given access that is for their full health records._

_**Functional Requirements:**_
_* Visits plus diagnoses are shown. This display is chronological._
_* Reports can be viewed and downloaded by the users._
_* Access is read-only for security._


_## 5. Other Nonfunctional Requirements_


_## 5.1 Performance Requirements_

_Real-time database updates_
_Handle multiple users_

_## 5.2 Safety Requirements_

_Rollback on failure to avoid data loss_

_## 5.3 Security Requirements_

_User authentication_
_Data encryption and access control_
_Regular audits_

_## 5.4 Software Quality Attributes_

_**Availability:** 99.5% uptime_
_**Usability:** Easy UI for all users_
_**Maintainability:** Modular and documented code_
_**Flexibility:** Easy to update_
_**Robustness:** Handles errors gracefully_
_**Correctness:** Accurate real-time results_
_**Search Efficiency:** Fast filtering_

_## 5.5 Business Rules_

_Only registered users can access features_

_Role-based access: doctors vs patients_

_Appointments with available doctors only_
_Read-only patient record access_
_Emergency cases prioritized_
_Complaints must come from registered users_
_Search returns role-specific data only_