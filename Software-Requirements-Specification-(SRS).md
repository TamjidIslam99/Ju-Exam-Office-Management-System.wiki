# 1. Introduction
## 1.1 Purpose
The purpose of this project is to develop an online based examination management system that streamlines the entire exam process, from user authentication to exam scheduling, exam registration, exam materials management, result creation, Remunerate teachers and many more. The system aims to provide a user-friendly and efficient platform for Exam Controllers, Exam officers, Faculty members and Students to manage and participate in exams seamlessly.
The project’s main goal is to make a hassle free digitalized system and save the time and efforts of students, teachers and exam officers connected to the system.
## 1.2 Intended Audience
### Exam Office Representative:
The exam office representative has comprehensive control over the exam office system. They are responsible for publishing exam results, providing registration forms for student exam enrollment, and posting the defined exam schedules on the website's homepage. Additionally, the exam office representative oversees teacher remuneration, distributes exam materials, and monitors the attendance of both students and teachers. The exam office representative holds full authority over the system's operations.
### Department:
The department is responsible for assigning exam committees for specific exams. Each committee is chaired by a designated teacher, appointed by the department. The department manages the organization of all exam committees within their respective discipline.
### Teacher:
Teachers are responsible for submitting in-course and final exam marks to the designated exam committee chairman. If a teacher is appointed as the chairman of an exam committee, they must submit the compiled marks to the exam office representative.
### Student:
Students can register for specific exams, collect certificates and grade sheets, and view their individual results once logged into the system. They can also track and review the details of their upcoming exams through their accounts.
### Developers: 
The development team will use this SRS to understand the functional and non-functional requirements of the system. They are responsible for implementing the system according to these specifications and ensuring that it meets the needs of all users.
### Testers/QA Team: 
The testers and quality assurance (QA) team will use this SRS to design and execute test cases to ensure that the system functions as intended, meets all specified requirements, and is free of defects. They will validate the system's performance, usability, and reliability.
## 1.3 Intended Use
The system is designed to be an efficient, centralized platform for managing all aspects of exam administration within Jahangirnagar University (JU). By automating and simplifying, the platform not only saves time and effort for administrators, faculty, and students but also ensures accuracy and consistency across all exam-related activities. This solution enhances the overall efficiency of the JU examination management, allowing stakeholders to focus on delivering quality education.
## 1.4 Product Scope
The Exam Office Management System is a comprehensive software solution designed to streamline and automate various exam-related activities within an educational institution. The system enables efficient management of exam schedules, student attendance, result publication, special accommodations for physically disabled and sick students, and student applications for marksheets and certificates. 

### Purpose:
The primary purpose of the product is to improve the accuracy, efficiency, and transparency of exam-related processes. The software serves as a centralized platform for exam offices to manage multiple tasks, such as creating and publishing exam schedules, handling student results, and approving special accommodations. It also provides students with a seamless interface to access their results, apply for marksheets and certificates, and register for upcoming exams.

### Benefits:
*  **Increased Efficiency**: Automation of administrative tasks, such as result processing and exam schedule management, reduces manual errors and saves time.
*  **Improved Accessibility**: Students can access and manage their exam-related activities from a single platform, including applications for special services like scribers and sickbeds.
*  **Transparency and Accountability**: The system ensures accurate result reporting, fair exam management, and real-time access to information, fostering trust between the exam office and students.
*  **Data Security**: The system securely handles sensitive student data and provides role-based access to ensure privacy and security.

### Objectives:
*  To automate and centralize exam management processes.
*  To reduce manual errors and improve data accuracy.
*  To provide students with easy access to their results, certificates, and marksheets.
*  To ensure timely publication of exam schedules and results.
*  To streamline the process of approving special accommodations for students in need.

### Goals:
The software aligns with the institution’s broader goals of enhancing operational efficiency, improving the student experience, and ensuring data security. By automating exam processes, the institution can allocate resources more effectively, reduce administrative workload, and focus on providing quality education.

## Risk Definition
1. **Exam Registration for a Particular Semester or Year**
* **Analysis**: Incomplete understanding of registration workflows; missed edge cases.
* **Design**: Poor UI and data validation; registration errors.
* **Implementation**: System performance issues; security vulnerabilities.

2. **Publishing Exam Schedule by the Exam Office**
* **Analysis**: Miscommunication with departments; missing holidays.
* **Design**:: Inefficient scheduling algorithm; inflexibility for updates.
* **Implementation**: Bugs in scheduling tools; system crashes during data updates.

3. **Publishing Results**
* **Analysis**: Undefined review process; no mechanism for contesting results.
* **Design**: Scalability issues; inadequate security.
* **Implementation**: Calculation errors; slow performance during peak access.

4. **Viewing the Published Results**
* **Analysis**: Misinterpretation of detail level; unclear navigation.
* **Design**: Non-intuitive UI; slow result retrieval.
* **Implementation**: Query errors; downtime during heavy traffic.

5. **Applying for Marksheet**
* **Analysis**: Misunderstanding the application process.
* **Design**: Poor UI for document submission.
* **Implementation**: Processing failures; lack of document validation.

6. **Applying for Certificates**
* **Analysis**: Unclear certificate types and processing times.
* **Design**: Poor workflow design leading to confusion.
* **Implementation**: Errors in certificate generation; delays in tracking.

7. **Managing Exam Materials**
* **Analysis**: Incomplete capture of material types and workflows.
* **Design**: Poor material management and access control.
* **Implementation**: Data loss during uploads; version control errors.

8. **Preparing Exam Calendar**
* **Analysis**: Missing input from departments; overlooked dependencies.
* **Design**: Rigid calendar design; inefficient scheduling algorithms.
* **Implementation**: Bugs in scheduling; failure to notify about changes.
   
9. **Approval Applications for Physically Disabled and Sick Students**
* **Analysis**: Misunderstanding the approval process.
* **Design**: Complicated application process; poor system integration.
* **Implementation**: Approval delays; incorrect processing of applications.

10. **Tracking Teachers' and Students' Attendance During Exams**
* **Analysis**: Incomplete tracking process definition; overlooked edge cases.
* **Design**: Faulty check-in system; lack of data validation.
* **Implementation**: System failures; inaccurate attendance reporting.

11. **Managing Answer scripts for Exams**
* **Analysis**: Incomplete understanding of script tracking; missing lifecycle details.
* **Design**: Poor physical script tracking; weak grading system integration.
* **Implementation**: Errors in script tracking; delays in digital script processing.

12. **Teachers' Billing for Exam-Related Tasks**
* **Analysis**: Incomplete billing criteria; missed exceptions.
* **Design**: Inaccurate billing calculations; lack of transparency.
* **Implementation**: Billing errors; missed payments due to task tracking issues.

# 2. Overall Description
## 2.1 User Classes and Characteristics

### Admin (Exam Controller):
The Exam Controller holds the highest level of authority within the system, granting them full control over all operations, manage user roles and permissions. With access to all features and functionalities, the Exam Controller oversees the entire exam management process, ensuring smooth operation and compliance with institutional policies.
### Department:
Responsible for managing departmental exam processes, such as coordinating with exam committee, teachers and students. Submit exam-related documents (syllabus, question papers, etc.). Track and manage departmental student progress. Facilitate communication between teachers, students and the exam office.
### Teacher:
Ensures smooth exam execution and oversees exam policies and procedures. Review and approve exam schedules, question papers, and marking schemes. Manage and oversee grading and result finalization. Address and resolve any examination-related disputes or issues.
### Students:
Students interact with the system primarily for academic purposes. They utilize the platform for online exam registration, where they can browse available exams, select their desired subjects, and complete the registration process efficiently. Students can access their exam results through the system, making it a comprehensive tool for managing their academic journey.

## 2.2 User Needs
### Students
1. Students need a user-friendly interface to easily register for upcoming examinations. This includes provide exam schedule in time and notify exam registration deadline.
2. Students require a simple interface to apply for grade sheets.
3. Students require a straightforward interface to apply for certificates.
4. Students need an intuitive interface to view their results for a specific year or semester.
5. Students need a convenient interface to check the exam schedule for a particular year or semester.
### Teachers
1. Teachers should be able to easily accept invitations to serve as an exam committee member or chairman.
2. Exam committee members need a platform to submit in-course marks, final marks, and exam schedules for a specific course and semester.
3. The exam committee chairman should be able to provide the list of first, second, and third examiners, along with the question setter and moderator, for each course in a given semester or year.
### Department
1. Departments should have a convenient method to submit exam committee lists to the exam office.
### Exam Office Representative
1. Exam office representatives need an efficient platform to publish results for a particular year or semester.
2. Exam office representatives need a system to manage exam materials effectively.
3. Exam office representatives need a platform to organize and manage answer scripts.
4. Exam office representatives need a platform to manage teacher remuneration.
5. Exam office representatives need a platform to manage student applications for grade sheets and certificates.
6. Exam office representatives need a platform to manage student registrations for upcoming exams.

## 2.3 Operating Environment
### Hardware Requirements:
* **Desktops/Laptops**: Intel Core i3 processor or equivalent model , 4GB RAM, 128GB SSD or higher.
* **Mobile Devices/Tablets**: Android (running Android 8.0 or above), iOS (iPhone 6S or above).
### Software Components and Applications
* Google Chrome (Latest Stable Version)
* Microsoft Edge (Latest Stable Version)
* Mozilla Firefox (Latest Stable Version)
* Safari (Latest Stable Version)
### Operating Systems
* Windows 7(64-bit) or higher
* Linux (Ubuntu 20.04 LTS / CentOS 8) or higher
* MacOS 12+
* Mobile: iOS 13 or above, Android 8.0 or above
### Database Compatibility
* MySQL 8.0
* PostgreSQL 13
* MongoDB (version 4)
### Network Environment
* Reliable high-speed internet connectivity for remote access.
## 2.4 Constraints
### Budget and Resource Constraint
* Limited budget for acquiring and maintaining infrastructure (servers, databases, etc.).
* Limited human resources for development, testing, and maintenance.
* Constraints on licensing costs for any third-party tools or software components.

### Time Constraints
* System must be operational before the next exam cycle.
* Deadlines for features like registration, schedule publishing, and result announcement must align with academic timelines.
* Limited time for testing and bug-fixing phases due to tight academic schedules.

### Integration with Existing Systems
* Must integrate seamlessly with existing university systems (e.g., student information systems, finance, and attendance tracking).
* Compatibility with existing authentication and access control systems to ensure secure data exchange.

### Data Security and Privacy Constraint
* Must comply with data privacy regulations (e.g., FERPA, GDPR).
* Ensure security for sensitive data like student records, exam materials, and results through encryption and secure access controls.

### Scalability and Performance Constraint
* The system should scale to handle a large number of users during peak times (e.g., exam registration, result publication).
* Ensure minimal downtime, especially during critical periods like exam registration and result viewing.

### User Accessibility Constraint
* System must be accessible to all students, including physically disabled students, and comply with accessibility standards.
* Provide mobile-friendly and cross-platform access.

## 2.5 Assumptions
1. Users (exam office representative, department, student, and teacher) will not be able
to access the system without an active internet connection.
2. Users are expected to possess basic computer literacy and have access to the internet.
3. All users are assumed to know how to connect to the internet and navigate to the
system's website.
4. The system will undergo rigorous testing and quality assurance processes to ensure
functionality, reliability, and security.
5. Users are expected to adhere to ethical and academic integrity standards while using the
system for exam-related activities.
6. It is assumed that the exam office representative, department, and teachers will
promptly update the system’s database to reflect any changes necessary for conducting
exam-related activities.
7. Students are expected to regularly check the system for published exam schedules and
results.
8. Teachers are assumed to send exam marks to the exam committee chairman promptly,
who will forward them to the exam office representative for processing.
9. The exam office representative will be responsible for tracking all registered
examinees and ensuring that the database is regularly updated and maintained.

# 3. Requirements
## 3.1 Functional Requirements

### 3.1.1 Publish Exam Schedule

**As an Exam Office representative, I want to input and publish exam schedules from different exam committees of particular departments, so that students, faculty, and staff can view, access and plan accordingly for upcoming exams.**

## Confirmation:
1. Exam office will have a notification from an exam committee of a particular department who wants to send an exam schedule.
2. The exam office will allow the exam committee of a particular department to input the following details for each exam:
   - Exam batch
   - Session of the batch
   - Exam date for each course
   - Invigilator and examiners’ names for each course
   - Question creator, moderator, and translator details
3. The exam office will store the input data from the department in an exam schedule table:
   - The exam office receives all the data from the department.
   - The exam office opens their exam table and inputs the newly received schedule.
   - After completing the input, the exam office creates a schedule for the particular department for that particular exam.
4. The exam office will allow the publication of the exam schedule in a user-friendly format.
5. The exam office sends a copy of the published schedule to the respective departments and the specific students of that department.
6. The exam office also notifies departments about the deadline for publishing results according to university rules.
7. The exam office is notified by the exam committee of a particular department to change a particular exam date.
8. The exam office changes the date in their exam table.
9. The exam office sends a copy of the modified schedule to the department.
10. The exam office will publish the modified exam schedule.

---

### 3.1.2 Register for Upcoming Exam

**As a student, I want to register for upcoming exams of a particular year or semester so that I can participate in the exam.**

## Confirmation:
1. The system provides a list of upcoming exams based on the student’s department or institute.
2. The student is able to view all the relevant details of the upcoming exams, including exam schedules and registration timelines (Start and End dates).
3. The system displays available exams for registration, and the student identifies the exam for which they need to register.
4. The student fills out the registration form based on:
   -  **Regular Students form fill-up:** Students fill up a registration form with required details such as selecting courses for regular exams, and the rest of the form will auto-fill from existing student data.
   - **Retake Students form fill-up:** Students fill up a registration form with required details such as selecting courses for retake exams, and the rest of the form will auto-fill from existing student data.
5. The completed form is submitted by the regular students or retake students for verification.
6.  The  submitted form is verified to ensure the student is eligible for the exam or not for both regular and retake students. 
      - **Verification criteria** such as "Hall clearance", "Library clearance", "If that student has been expelled from the university, "Selection of 50% course" must be considered.  
7. If verification is successful, the students are provided with available payment methods for registration.
8.  If verification is unsuccessful, the system displays the student's ineligibility, specifying the reasons clearly.
    - **Special Case:**  If hall clearance and library clearance are done by the students but the hall office or Library  didn’t update  these clearance information in their database then the system will also reject their registration process saying hall clearance or library clearance are not updated till the deadline of exam registration . If the deadline of exam registration is crossed and the student is still unregistered then that student will be requested to contact the exam office onsite to resolve his/her problem.
9. Eligible students complete the registration payment through their chosen payment method. If payment is successful, the registration is finalized. 
10. Upon successful payment, the system displays a confirmation message to the students, generates the admit card, and sends a confirmation notification via email.
11. Upon unsuccessful payment, the system redirect the payment process again saying "unsuccessful payment try again".

---
### 3.1.3 Publish Result

**As an exam office representative, I want to create and manage exam results for students, so that we can ensure accurate and timely reporting of their performance.**

## Confirmation:
1. The exam office selects the exam for which results need to be entered for publishing.
2. The system allows the administrator to input individual student results or upload results in bulk (e.g., via CSV or Excel).
3. The system validates the entered results, checking for completeness, acceptable score ranges, and duplicate entries.
4. If the difference between 1st and 2nd examiner marks is within the threshold value, the system averages the marks from both.
5. If the difference exceeds the threshold, the system flags the student’s answer script for review by a 3rd examiner.
6. After receiving the 3rd examiner’s marks, the system averages the marks with the closest mark given by the 1st and 2nd examiners.
7. The system checks the attendance sheet to ensure marks are present for all attendees and no absent students are marked.
8. The exam officer reviews the results summary, makes any necessary adjustments, and finalizes the results.
9. The system compares faculty-created results with system-generated results and checks for anomalies, prompting for human intervention if needed.
10. The exam office publishes the finalized results and maintains a record for future reference.
---
### 3.1.4 View Result

**As a student, I want to view my result of a particular semester or year so that I can know about my current result.**

## Confirmation:
1. After successfully authenticating, students will request to view their results for a particular semester or year.
2. Students will provide their respective department, year, and semester to access the results.
3. Students can view the overall batch result, which shows only the CGPA of all students, or their personal result, which includes the course-wise results.
4. For viewing personal results, students will provide their registration number and specify the type of exam (regular or retake).
5. Students will have the option to print their results for further use.
---
### 3.1.5 Apply for Marksheet

**As a student, I want to apply for my mark sheet so that I can receive an official document reflecting my academic performance.**

## Confirmation:
1. After entering the system, the student will see a section named "Apply for Marksheet".
2. After using the "Apply for Marksheet" option, the student will see a list of exams for which the results have already been published.
3. After selecting an exam, the student will be provided with a form to claim the marksheet for that particular exam.
4. The form will automatically populate with the student’s necessary information, including student ID, registration number, name, session, and department. The student will need to manually fill out additional fields including contact information, purpose of claim, and a digital signature.
5. After submitting the form, the system will verify the submitted form and check if the student meets the criteria for obtaining the marksheet.
   - If verification is successful, the system will show payment methods to the student.
   - If verification is unsuccessful, the system will show a message indicating that the student is not eligible to receive the marksheet. The message will state the cause of the failure.
6. A valid student will then select a suitable payment method and complete the payment to complete the process of claiming the marksheet.
   - Upon successful payment, the system will confirm the transaction and provide a unique token to the student and will notify them to collect the marksheet on a specified date.
   - If the payment is unsuccessful, the system will display a message to the student indicating that the transaction has failed and will prompt them to retry the payment. The message will include details such as the possible reasons for failure (e.g., insufficient funds, incorrect payment details, or network issues).
7. The student collects the marksheet on the specified date by showing the token, and the marksheet is issued to that student.
---
### 3.1.6 Apply for Certificate

**As a student, I want to apply for a certificate for a particular degree (e.g., Honours’, Regular Masters’, Professional Masters’, PhD) so that I can receive official documentation of my academic achievements.**

## Confirmation:
1. The student submits a request to withdraw a certificate for a particular degree to the exam office.
2. The exam office provides the student with a form listing the degrees for which results have already been published.
3. The student completes the form by selecting the appropriate degree and submits it to the exam office.
4. The student selects a suitable payment method and completes the payment for the certificate.
5. Upon successful payment, the system or exam office confirms the transaction and provides a unique token to the student and notifies them to collect the certificate on a specified date.
6. The student collects the certificate on the specified date by showing the token, and the certificate is issued accurately reflecting the degree and student details.
---
### 3.1.7 Remunerate Teachers

**As an exam office representative, I want to create bills for teachers according to their work so that they can take their remuneration.**

## Confirmation:
1. The exam office will receive the list of exam committee members, question setters, question modulators, question translators, invigilators, and examiners (1st, 2nd, and 3rd) for each course of a particular year from the departments/institutes.
2. The exam office will receive the marksheets of tutorial exams for different courses from the exam committee.
3. The exam office will verify invigilators based on the attendance taken during the exams.
4. The exam office will create bills for teachers according to their work and send them to the accounts section.

---
### 3.1.8 Manage Exam Materials

**As an Exam Office Representative, I want to manage exam materials so that I can ensure answer scripts and other essential supplies are provided in exam halls on time.**

## Confirmation:
1. The Exam Office Representatives are allowed to effectively maintain a real-time inventory of exam materials, tracking answer scripts quantity and other essential supplies.
2. The system monitors stock levels of answer scripts and generates an alert when the stock falls below the predefined threshold.
   - The threshold is dynamically adjusted based on historical data, reflecting the average number of students per semester or year.
3. The system accurately estimates the number of answer scripts required for upcoming exams, using both current registration data and number of valid students.
4. The system sends timely automated reminders to the Exam Office Representative with details of the number of answer scripts needed for each course of a particular year or semester.
5. The Exam Office Representative tracks the distribution of answer scripts to exam halls and ensures the correct quantity is delivered to each location before the exam starts.
   - The system raises alerts for any discrepancies in the distribution process.
6. The Exam Office Representative records all issued materials for each exam session, and the data is stored for auditing and future reference.
7. The system will support emergency reordering in case of unexpected shortages to prevent any delays in exams.

---
### 3.1.9 Publish Exam Calendar

**As an Exam Office representative, I want to create and manage an exam calendar so that departments can plan their final exams within designated time frames.**

## Confirmation:
1. The exam office successfully initiates the preparation of the exam calendar for the academic year.
2. The exam office accurately distinguishes between semester and yearly systems, assigning appropriate time frames:
   - For semester systems: Allocates 4 months for classes and activities, and 2 months for final exams, ensuring the academic year totals 12 months.
   - For yearly systems: Allocates 9 months for classes and activities, and 3 months for final exams, ensuring the academic year totals 12 months.
3. The exam office clearly defines the time frames for final exams but does not include details of other academic activities.
4. The exam calendar is prepared in line with the specified guidelines and time frames for each system.
5. The exam office submits the prepared calendar to the Pro Vice Chancellor of the Education section. The Pro Vice Chancellor reviews and approves the calendar without requiring significant revisions.
6. Upon approval, the exam office distributes the calendar to all departments in a timely manner.
7. The exam office sends a notification to all departments informing them of the new exam calendar and its guidelines.
8. The approved calendar is published in the public notice section, making it accessible to students, faculty, and staff.
9. Departments follow the calendar as outlined, and the final exams are conducted within the designated time frames.
---
### 3.1.10 Manage Answer Scripts

**As an exam office representative, I want to manage the answer scripts of students during the exam evaluation process, so that we can ensure a streamlined, accurate, and secure process for grading.**

## Confirmation:
1. The exam office can select the exam for which answer scripts need to be managed.
   - A list of students who have attended the exam, along with their corresponding answer script details (exam roll, Department, Session), is provided.
   - The exam office will hand over answer scripts to examiners (1st, 2nd, and 3rd examiners) and track their status.
2. The exam office processes the grading of all answer scripts within the defined time frame.
   - If the evaluation is incomplete or delayed, automated reminders are sent to the examiners.
   - The exam office logs which examiner evaluates each script and records their respective marks.
3. Discrepancies between examiners’ grading are notified.
   - If the difference between the 1st and 2nd examiner’s marks exceeds a predefined threshold, the script is flagged for a 3rd examiner.
   - The 3rd examiner’s marks are compared to those from the 1st and 2nd examiners, and the marks are averaged with the closest value.
   - The exam office tracks flags and discrepancies for reporting purposes.
4. The exam office reviews the evaluation status to ensure all answer scripts have been processed.
   - The exam office checks the attendance list to ensure every student’s answer script is accounted for.
   - If any student’s answer script is missing or there are mismatches, follow-up actions are taken.
5. The exam office finalizes the management of answer scripts after all scripts have been evaluated and marked appropriately.
   - The status of each answer script is updated to "Evaluated" once the final grades are recorded.
   - The exam office archives the answer script records for future reference or audits.
---
### 3.1.11 Track Students’ and Teachers’ Attendance During Exam

**As an exam office representative, I want to track and record the attendance of both students and teachers during exams, so that I can confirm the attendance of a student in the exam and process remuneration for the teachers accordingly.**

## Confirmation:
1. During the exam, an exam office officer will distribute a sheet to each student, where they will provide their exam code, answer script number, course code, course title, and the date of the exam.
2. The officer will also distribute a separate sheet to the teachers involved, where they will record their names and roles for that specific exam.
3. The officer will ensure that all students present in the exam have filled out the attendance sheet and confirm the same for the teachers.
4. The exam office will cross-check the information to ensure that the answer scripts match the details provided by the students.
5. After verifying the data, the exam office representative will record the information in the system post-exam, with all necessary details.
6. These attendance records will assist the exam office in verifying student participation in case of any disputes or issues.
7. The collected attendance of the invigilators will also facilitate bill generation to remunerate the teachers.
8. The system will automatically generate detailed statistics on exam participation, providing the total number of students registered for the exam, the number of students who attended, and the number of absentees. Additionally, it will offer insights such as the percentage of attendance and absence, helping the exam office quickly analyze participation trends.
---
### 3.1.12 Approve Application for Physically Disabled and Sick Students

**As a physically disabled or sick student, I want to apply for a scriber or sick-bed so that I can participate in the exams.**

## Confirmation:
1. After successful authentication, a student fills and submits an exam application form, including a request for a scriber or sick-bed along with the necessary medical documents.
2. The Exam Office receives and reviews the application and documents provided by the student.
3. If the Exam Office determines that the student needs a scriber or sick-bed based on the documents, it sends a notification to the department to appoint a scriber or manage a sick-bed for the student.
4. The student receives a notification confirming the approval of their application.
5. The department appoints a scriber or manages a sick-bed for the student, ensuring they can participate in the exams.


## 3.2 Non-functional Requirements
1. The system can be halted for maintenance from 10 pm to 8 am if needed.
2. The system will send notification if the number of examinees and answer sheet don’t match
3. The system will handle conflicts and overlapping exam schedules.
4. The system will show current time and date.
5. The system will show countdown timer for upcoming exam registration.
6. The system will ensure that the exam office will send exam materials 
7. There will be Frequently Asked Questions (FAQ) with the answers in the system for the users.
8. The system will have fast response time for system operations and data retrieval and will minimize response times for critical operations.
9. The system will be scalable to handle simultaneous user requests and growing data volume.
10. The system will provide high availability with minimal server downtime.
11. The system will have backup and recovery mechanisms to ensure data integrity.
12. The system will ensure secured user authentication and access control mechanisms. 
13. The system will ensure encryption of sensitive data in transition and in storage. 
14. The system will ensure protection against unauthorized access, data breaches, and system vulnerabilities.
15. The system will be compatible with different operating systems, web browsers, and devices. 
16. The system can be integrated with other larger systems and databases using standard protocols.
17. Modular and well-structured codebase for ease of maintenance and future enhancements.
18. The system will ensure optimized system performance to handle large user loads efficiently. 
