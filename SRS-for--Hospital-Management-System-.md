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


## 3.1 User Interfaces

Login, Dashboard, Patient Forms, Appointment Page, Billing Page

Responsive design

Consistent layout and error messages

## 3.2 Hardware Interfaces

Windows 10/11, i3+, 2GB+ RAM, 1024x768 screen, keyboard, mouse

## 3.3 Software Interfaces

Languages: HTML, CSS, JS

DB: MySQL

Server: XAMPP

IDE: VS Code

## 3.4 Communications Interfaces

HTTP/HTTPS

Optional FTP for remote updates

## 4. System Features


## 4.1 Register

Patients/doctors create accounts

Role selection and email verification

## 4.2 Login

Secure login with role-based redirection

Encrypted passwords

## 4.3 Doctor Scheduling and Management

Doctors create/edit available time slots

Slots are used for patient bookings

## 4.4 Appointment Booking

Patients book by doctor or specialty

Cancel/reschedule options available

## 4.5 Medical Records Management

Doctors add diagnoses, test results

Read-only access for patients

History tracking

## 4.6 Room and Bed Allocation

Automated room assignment and release

## 4.7 Emergency Case Handling

Submit emergency form
Alerts to doctors
Timestamp tracking

## 4.8 Feedback and Complaint Management

Patients submit feedback via form
Doctors can review and respond

## 4.9 Filtered Searching Process

Search by doctor, specialty, date

## 4.10 Health History and Reports Access

View/download medical history
Read-only access for security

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