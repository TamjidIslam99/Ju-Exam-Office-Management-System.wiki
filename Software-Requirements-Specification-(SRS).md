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
