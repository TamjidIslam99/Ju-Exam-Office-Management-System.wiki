# 1. Introduction
## 1.1 Purpose
The purpose of this project is to develop an online based examination management system that streamlines the entire exam process, from user authentication to exam scheduling, exam registration, exam materials management, result creation, Remunerate teachers and many more. The system aims to provide a user-friendly and efficient platform for Exam Controllers, Exam officers, Faculty members and Students to manage and participate in exams seamlessly. The project’s main goal is to make a hassle free digitalized system and save the time and efforts of students, teachers and exam officers connected to the system.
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

### 3.1.2 Register for Upcoming Exam

**As a student**,  
I want to register for upcoming exams of a particular year or semester  
so that I can participate in exams.


####   Success:

1. The system provides a list of upcoming exams based on the student’s department or institute.
   
2. The students are able to view all the relevant details of each upcoming exam, including exam schedules and registration timelines (start and end dates).

3. The system displays available exams for registration, and the student identifies the exam for which they need to register.

4. The student fills out the registration form based on,
	* **Regular Students form fill-up:**
Students fill up a registration form with required details such as select courses which they will give regular exam and the rest of the form will auto fill up from existing student data.
	* **Retake Students form fill-up:**
Students fill up a registration form with required details such as select courses which they will give retake exam and the rest of the form will auto fill up from existing student data.

5. The form is submitted from the regular students or retake students and the system verifies the student's eligibility based on hall clearance, library clearance, selection of 50% of courses or if that student has been expelled from the university or not.

6. After successful verification, the student will be provided with available payment methods.

7. The student completes payment through the selected payment method, and the registration is finalized.

8. Upon successful payment, the system displays a confirmation message, generates the admit card, and sends a confirmation notification via email.



#### Failure:

1. The students fail to view and retrieve the list of upcoming exams of a particular department or institute and no upcoming exam’s information is displayed.

2. The system does not display relevant upcoming exam details like schedules or registration timelines, or provides incorrect information.

3. The system fails to display available exams for registration, preventing the student from selecting the desired exam.

4. The form submission process fails, or the system does not auto-fill the required fields, resulting in incomplete submissions.

5. The submitted registration form is rejected due to failure in the verification process (e.g., missing hall clearance, library clearance, incomplete course selection, or expelled from the university).

6. If hall clearance and library clearance are done by the students but the hall office or Library  didn’t update  these clearance information in their database then the system will also reject their registration process saying hall clearance or library clearance are not updated till the deadline of exam registration . If the deadline of exam registration is crossed and the student is still unregistered then that student will be requested to contact the exam office onsite to resolve his/her problem.
7. The student is unable to proceed with registration because payment methods are not displayed after verification.
8. The payment process fails, preventing the student from finalizing the registration.
9. Upon successful payment, the system fails to send a confirmation message, generate an admit card, or send a confirmation notification via email.

---

### 3.1.8 Manage Exam Materials

**As an Exam Office Representative,**  
I want to manage exam materials so that I can ensure answer scripts and other essential supplies are provided in exam halls on time.

#### Success:

1. The Exam Office Representatives are allowed to effectively maintain a real-time inventory of exam materials, tracking answer scripts quantity and other essential supplies.

   
2. The system monitors stock levels of answer scripts and generates an alert when the stock falls below the predefined threshold.
    - 2.1 The threshold is dynamically adjusted based on historical data, reflecting the average number of students per semester or year.

3. The system accurately estimates the number of answer scripts required for upcoming exams, using both current registration data and number of valid students.

4. The system sends timely automated reminders to the Exam Office Representative with details of the number of answer scripts needed for each course of a particular year or semester.

5. The Exam Office Representative  tracks the distribution of answer scripts to exam halls and ensures the correct quantity is delivered to each location before the exam starts.
     - 5.1 The system raises alerts for any discrepancies in the distribution process.


6. The Exam Office Representative records all issued materials for each exam session, and the data is stored for auditing and future reference.

#### Failure:

1. The Exam Office Representative is unable to maintain a real-time inventory of exam materials, causing errors in tracking the quantity of answer scripts and other supplies.

2. The system does not generate an alert when the stock of answer scripts falls below the threshold, or the threshold is incorrectly adjusted, leading to potential shortages.

3. Automated reminders are not sent in time, or incorrect details are provided in the reminders, leading to insufficient materials for scheduled exams.

4.  The tracking of answer scripts distributed to exam halls fails, resulting in discrepancies in the number of scripts delivered.

5. The Exam Office Representative fails to record the details of issued materials, making it difficult for the Exam Office Representative to audit or refer to past data.
---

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
