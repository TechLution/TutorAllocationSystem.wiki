# Sprint 4

## Logical View (Module/Subsystem Views)

### State Diagram

![State Diagram](https://user-images.githubusercontent.com/66670747/117550728-20d39780-b042-11eb-8a99-ef8a5893e787.png)

### Class Diagram

![Class Diagram (1)](https://user-images.githubusercontent.com/66670747/119256353-91d98a00-bbc0-11eb-882f-89dbecd0a927.png)


## Development View

### Component Diagram

![Component Diagram](https://user-images.githubusercontent.com/66670747/117551442-4ebadb00-b046-11eb-9066-f7420c7faea1.png)



## Process View (Component and Connector Views)

### Activity Diagram

![Activity Diagram Admin](https://user-images.githubusercontent.com/66670747/117552080-b292d300-b049-11eb-8c61-7b8681ddd662.png)


![Activity Diagram (1)](https://user-images.githubusercontent.com/66670747/117552081-b4f52d00-b049-11eb-8bac-a8693b7a3bfd.png)


### Sequence Diagram

![Sequence Diagram Applicant](https://user-images.githubusercontent.com/66670747/117553133-00aad500-b050-11eb-99b2-af843b17f9bc.png)

Create Application Diagram

![Sequence Diagram Admin](https://user-images.githubusercontent.com/66670747/117553312-22588c00-b051-11eb-8011-af83876b533a.png)

Dashboard Diagram


## Physical View (Allocation Views)

### Deployment Diagram

<img width="618" alt="Screenshot 2021-05-08 at 23 07 44" src="https://user-images.githubusercontent.com/66670747/117553488-3a7cdb00-b052-11eb-9fe0-f1b94e4956d5.png">

## Software Design

### 1. Functional Requirements

An admin may create many courses.
A course may have many applications.
An applicant may make many applications.
Bulk emails to be sent for offers and general communication.
The dashboard must allow the dragging and dropping of applications.
Acceptance of an offer must be done via the link on the email.
No more than 2 courses per semester for the applicant.
The system must allocate the top applications into the appropriate courses.
The system will indicate the applicant's acceptance with green, pending applications in orange, all in grey if not selected or before offers sent and declined applications in red.
A thick black line will indicate the separation of successful applications from unsuccessful applications.

### 2. Non-functional requirements according to URPS+

**Usability**: Users are assumed to have a fair knowledge of how to use an interface such as this, however tips and popups will be provided to further aid them. The average time required to complete user goals, how many tasks the user can complete without any help, and the number of error-free transactions completed. It helps users to understand the system interface, buttons and heading. Understand the simplicity of the interface, buttons, titles, etc. The number of attempts a user needs to complete a particular task. Untrained and non-English speakers should be able to use the product.

**Reliability**: Recoverability; when any updates fail, the database update process must roll back all related updates. Passwords to be encrypted and application results to be communicated via university email to avoid malicious actions by others.

**Performance**: A website should have enough capacity to handle at least 100,000 users to affect its performance. If users using LTE mobile connection to visit the website should not load the homepage for more than 2 seconds.

**Supportability**: Adaptability; the software should be portable. So moving from one operating system to another doesn't cause any problems. The support for the project may only be valid for the year, 2021, unless otherwise agreed upon at a future date.

**Constraints**:

 Implementation
* Web Application
* Programming Languages: CSS, HTML, JavaScript, Php
* Functional as a web page on mobile phones, tablets and computers
* Time, in general, is a constraint to every project as there are deadlines to meet. Approaching deadlines need to be adhered 
to. The amount of time available in delivering the desired solution is currently under scrutiny due to the state of the 
nation.

 Operational
* Hardware: Processor (CPU) with 2 gigahertz (GHz) frequency or above. A minimum of 2 GB of RAM. Monitor Resolution 1024 X 768 or higher. Internet Connection Broadband (high-speed) Internet connection with a speed of 4 Mbps or higher
* Software
* Legal: The University of the Witwatersrand owns the intellectual property of whatever we make during this project. Our Client will get a free license to use the software, but we may not sell it according to the agreement with Wits.

### 3. On-screen appearance requirements

**Login**

![login](https://user-images.githubusercontent.com/66670747/117553820-effc5e00-b053-11eb-961d-2d621bfacbd4.jpeg)

**Create Application**

![create-application](https://user-images.githubusercontent.com/66670747/117553818-ee329a80-b053-11eb-824a-4783f5b5cffe.jpeg)

**Dashboard**

<img width="957" alt="Screenshot 2021-05-08 at 23 30 30" src="https://user-images.githubusercontent.com/66670747/117554039-677ebd00-b055-11eb-8330-d79588e8d727.png">

**Create Course**

<img width="670" alt="Screenshot 2021-05-23 at 11 48 05" src="https://user-images.githubusercontent.com/66670747/119255576-d95e1700-bbbc-11eb-97fc-b06362cf8c82.png">

**Edit Course**

<img width="675" alt="Screenshot 2021-05-23 at 11 49 40" src="https://user-images.githubusercontent.com/66670747/119255603-fb579980-bbbc-11eb-8d5f-eef4587f0c83.png">

**View Applicant**

<img width="669" alt="Screenshot 2021-05-23 at 11 52 55" src="https://user-images.githubusercontent.com/66670747/119255687-6e611000-bbbd-11eb-9420-abc4136ba134.png">


### 4. Acceptance tests

 * Create Course

_(As an admin, I want to create courses, so that I can receive tutor applications for the course.)_

 _When the course name, course code, minimum mark required and tutors required is entered then the application will be submitted on the click of submit._
 _When an input field is left empty an error message will be displayed._

 * View Applicant

_(As an admin, I want to view details about applicants, so that I am able to make changes according to the details.)_

 _When a valid application status is selected then the application can be updated._

 * Dashboard Dropdown

_(As an admin, I want to have a dropdown option available for each course, so that I am able to update the applications according to the needs at the time.)_

 _When I select the three dots above the course a dropdown menu appears displaying the option to edit course, email applicants and to send an offer._

 * Accept/Reject Offer

_(As an applicant, I want to accept or reject an offer, so that the admin knows whether or not I will become a tutor.)_

 _When I click on the accept link I am redirected to a page displaying successful._
 _When I click on the reject link I am redirected to a page displaying successful._
 _When I click a link after the due date an error is displayed._
 
 * Edit Course

_(As an admin, I want to edit the course, so that I am able to accommodate an increase in students by increasing the number of tutors._)

 _When the course name, course code, minimum mark required and tutors required is entered then the application will be submitted on the click of submit._
 _When an input field is left empty an error message will be displayed._






# Sprint 3

## Logical View (Module/Subsystem Views)

### State Diagram

![State Diagram](https://user-images.githubusercontent.com/66670747/117550728-20d39780-b042-11eb-8a99-ef8a5893e787.png)

### Class Diagram

![Class Diagram (1)](https://user-images.githubusercontent.com/66670747/119256353-91d98a00-bbc0-11eb-882f-89dbecd0a927.png)


## Development View

### Component Diagram

![Component Diagram](https://user-images.githubusercontent.com/66670747/117551442-4ebadb00-b046-11eb-9066-f7420c7faea1.png)



## Process View (Component and Connector Views)

### Activity Diagram

![Activity Diagram Admin](https://user-images.githubusercontent.com/66670747/117552080-b292d300-b049-11eb-8c61-7b8681ddd662.png)


![Activity Diagram (1)](https://user-images.githubusercontent.com/66670747/117552081-b4f52d00-b049-11eb-8bac-a8693b7a3bfd.png)


### Sequence Diagram

![Sequence Diagram Applicant](https://user-images.githubusercontent.com/66670747/117553133-00aad500-b050-11eb-99b2-af843b17f9bc.png)

Create Application Diagram

![Sequence Diagram Admin](https://user-images.githubusercontent.com/66670747/117553312-22588c00-b051-11eb-8011-af83876b533a.png)

Dashboard Diagram


## Physical View (Allocation Views)

### Deployment Diagram

<img width="618" alt="Screenshot 2021-05-08 at 23 07 44" src="https://user-images.githubusercontent.com/66670747/117553488-3a7cdb00-b052-11eb-9fe0-f1b94e4956d5.png">

## Software Design

### 1. Functional Requirements

An admin may create many courses.
A course may have many applications.
An applicant may make many applications.
Bulk emails to be sent for offers and general communication.
The dashboard must allow the dragging and dropping of applications.
Acceptance of an offer must be done via the link on the email.
No more than 2 courses per semester for the applicant.
The system must allocate the top applications into the appropriate courses.
The system will indicate the applicant's acceptance with green, pending applications in orange, all in grey if not selected or before offers sent and declined applications in red.
A thick black line will indicate the separation of successful applications from unsuccessful applications.

### 2. Non-functional requirements according to URPS+

**Usability**: Users are assumed to have a fair knowledge of how to use an interface such as this, however tips and popups will be provided to further aid them. The average time required to complete user goals, how many tasks the user can complete without any help, and the number of error-free transactions completed. It helps users to understand the system interface, buttons and heading. Understand the simplicity of the interface, buttons, titles, etc. The number of attempts a user needs to complete a particular task. Untrained and non-English speakers should be able to use the product.

**Reliability**: Recoverability; when any updates fail, the database update process must roll back all related updates. Passwords to be encrypted and application results to be communicated via university email to avoid malicious actions by others.

**Performance**: A website should have enough capacity to handle at least 100,000 users to affect its performance. If users using LTE mobile connection to visit the website should not load the homepage for more than 2 seconds.

**Supportability**: Adaptability; the software should be portable. So moving from one operating system to another doesn't cause any problems. The support for the project may only be valid for the year, 2021, unless otherwise agreed upon at a future date.

**Constraints**:

 Implementation
* Web Application
* Programming Languages: CSS, HTML, JavaScript, Php
* Functional as a web page on mobile phones, tablets and computers
* Time, in general, is a constraint to every project as there are deadlines to meet. Approaching deadlines need to be adhered 
to. The amount of time available in delivering the desired solution is currently under scrutiny due to the state of the 
nation.

 Operational
* Hardware: Processor (CPU) with 2 gigahertz (GHz) frequency or above. A minimum of 2 GB of RAM. Monitor Resolution 1024 X 768 or higher. Internet Connection Broadband (high-speed) Internet connection with a speed of 4 Mbps or higher
* Software
* Legal: The University of the Witwatersrand owns the intellectual property of whatever we make during this project. Our Client will get a free license to use the software, but we may not sell it according to the agreement with Wits.

### 3. On-screen appearance requirements

**Login**

![login](https://user-images.githubusercontent.com/66670747/117553820-effc5e00-b053-11eb-961d-2d621bfacbd4.jpeg)

**Create Application**

![create-application](https://user-images.githubusercontent.com/66670747/117553818-ee329a80-b053-11eb-824a-4783f5b5cffe.jpeg)

**Dashboard**

<img width="957" alt="Screenshot 2021-05-08 at 23 30 30" src="https://user-images.githubusercontent.com/66670747/117554039-677ebd00-b055-11eb-8330-d79588e8d727.png">

**Create Course**

<img width="670" alt="Screenshot 2021-05-23 at 11 48 05" src="https://user-images.githubusercontent.com/66670747/119255576-d95e1700-bbbc-11eb-97fc-b06362cf8c82.png">

**Edit Course**

<img width="675" alt="Screenshot 2021-05-23 at 11 49 40" src="https://user-images.githubusercontent.com/66670747/119255603-fb579980-bbbc-11eb-8d5f-eef4587f0c83.png">

**View Applicant**

<img width="669" alt="Screenshot 2021-05-23 at 11 52 55" src="https://user-images.githubusercontent.com/66670747/119255687-6e611000-bbbd-11eb-9420-abc4136ba134.png">


### 4. Acceptance tests

 * Create Course

_(As an admin, I want to create courses, so that I can receive tutor applications for the course.)_

 _When the course name, course code, minimum mark required and tutors required is entered then the application will be submitted on the click of submit._
 _When an input field is left empty an error message will be displayed._

 * View Applicant

_(As an admin, I want to view details about applicants, so that I am able to make changes according to the details.)_

 _When a valid application status is selected then the application can be updated._

 * Dashboard Dropdown

_(As an admin, I want to have a dropdown option available for each course, so that I am able to update the applications according to the needs at the time.)_

 _When I select the three dots above the course a dropdown menu appears displaying the option to edit course, email applicants and to send an offer._

 * Accept/Reject Offer

_(As an applicant, I want to accept or reject an offer, so that the admin knows whether or not I will become a tutor.)_

 _When I click on the accept link I am redirected to a page displaying successful._
 _When I click on the reject link I am redirected to a page displaying successful._
 _When I click a link after the due date an error is displayed._
 
 * Edit Course

_(As an admin, I want to edit the course, so that I am able to accommodate an increase in students by increasing the number of tutors._)

 _When the course name, course code, minimum mark required and tutors required is entered then the application will be submitted on the click of submit._
 _When an input field is left empty an error message will be displayed._



# Sprint 2

# Summary
## Architecture Views

### 1. Logical View (Module/Subsystem Views)

  a. State Diagram

![State Diagram](https://user-images.githubusercontent.com/66670747/117550728-20d39780-b042-11eb-8a99-ef8a5893e787.png)


  b. Class Diagram

![Class diagram](https://user-images.githubusercontent.com/66670747/117550774-62fcd900-b042-11eb-9cbb-5ee115347a5b.png)


### 2. Development View

  a. Component Diagram

![Component Diagram](https://user-images.githubusercontent.com/66670747/117551442-4ebadb00-b046-11eb-9066-f7420c7faea1.png)


### 3. Process View (Component and Connector Views)

  a. Activity Diagram

![Activity Diagram Admin](https://user-images.githubusercontent.com/66670747/117552080-b292d300-b049-11eb-8c61-7b8681ddd662.png)


![Activity Diagram (1)](https://user-images.githubusercontent.com/66670747/117552081-b4f52d00-b049-11eb-8bac-a8693b7a3bfd.png)


  b. Sequence Diagram

![Sequence Diagram Applicant](https://user-images.githubusercontent.com/66670747/117553133-00aad500-b050-11eb-99b2-af843b17f9bc.png)


![Sequence Diagram Admin](https://user-images.githubusercontent.com/66670747/117553312-22588c00-b051-11eb-8011-af83876b533a.png)


### 4. Physical View (Allocation Views)

  a. Deployment Diagram

<img width="618" alt="Screenshot 2021-05-08 at 23 07 44" src="https://user-images.githubusercontent.com/66670747/117553488-3a7cdb00-b052-11eb-9fe0-f1b94e4956d5.png">


## Software Design

### 1. Functional Requirements

An admin may create many courses.
A course may have many applications.
An applicant may make many applications.
Bulk emails to be sent for offers and general communication.
The dashboard must allow the dragging and dropping of applications.
Acceptance of an offer must be done via the link on the email.
No more than 2 courses per semester for the applicant.
The system must allocate the top applications into the appropriate courses.
The system will indicate the applicant's acceptance with green, pending applications in orange, all in grey if not selected or before offers sent and declined applications in red.
A thick black line will indicate the separation of successful applications from unsuccessful applications.

### 2. Non-functional requirements according to URPS+

**Usability**: Users are assumed to have a fair knowledge of how to use an interface such as this, however tips and popups will be provided to further aid them. The average time required to complete user goals, how many tasks the user can complete without any help, and the number of error-free transactions completed. It helps users to understand the system interface, buttons and heading. Understand the simplicity of the interface, buttons, titles, etc. The number of attempts a user needs to complete a particular task. Untrained and non-English speakers should be able to use the product.

**Reliability**: Recoverability; when any updates fail, the database update process must roll back all related updates. Passwords to be encrypted and application results to be communicated via university email to avoid malicious actions by others.

**Performance**: A website should have enough capacity to handle at least 100,000 users to affect its performance. If users using LTE mobile connection to visit the website should not load the homepage for more than 2 seconds.

**Supportability**: Adaptability; the software should be portable. So moving from one operating system to another doesn't cause any problems. The support for the project may only be valid for the year, 2021, unless otherwise agreed upon at a future date.

**Constraints**:

 Implementation
* Web Application
* Programming Languages: CSS, HTML, JavaScript, Php
* Functional as a web page on mobile phones, tablets and computers
* Time, in general, is a constraint to every project as there are deadlines to meet. Approaching deadlines need to be adhered 
to. The amount of time available in delivering the desired solution is currently under scrutiny due to the state of the 
nation.

 Operational
* Hardware: Processor (CPU) with 2 gigahertz (GHz) frequency or above. A minimum of 2 GB of RAM. Monitor Resolution 1024 X 768 or higher. Internet Connection Broadband (high-speed) Internet connection with a speed of 4 Mbps or higher
* Software
* Legal: The University of the Witwatersrand owns the intellectual property of whatever we make during this project. Our Client will get a free license to use the software, but we may not sell it according to the agreement with Wits.

### 3. On-screen appearance requirements

**Login**

![login](https://user-images.githubusercontent.com/66670747/117553820-effc5e00-b053-11eb-961d-2d621bfacbd4.jpeg)

**Create Application**

![create-application](https://user-images.githubusercontent.com/66670747/117553818-ee329a80-b053-11eb-824a-4783f5b5cffe.jpeg)

**Dashboard**

<img width="957" alt="Screenshot 2021-05-08 at 23 30 30" src="https://user-images.githubusercontent.com/66670747/117554039-677ebd00-b055-11eb-8330-d79588e8d727.png">


### 4. Acceptance tests

* Create Application

_(As an applicant, I want to create an application so that I can express interest in the tutoring position.)_

_When at least one course is selected, a valid mark entered, a transcript uploaded and semester preferences entered then the application will be submitted._
_When any input field is left empty an error message will be displayed._
_When a mark is below the minimum accepted mark an error message will be displayed._

* Email Application

_(As an applicant, I want to see the data I have submitted on my application form to ensure that I filled in the data correctly.)_

_When I select “Submit” I am sent an email to my email address listed on the application form detailing my application data._

* Duplicate Application

_(As an applicant, I want to see if I have previously applied to tutor this year so that I do not submit multiple applications accidentally.)_

_When I select “Submit” I am prompted to accept overwriting a previous application if there is one._
_When I select “Accept” after a prompt then a new application is created._

* Dashboard

_(As an admin, I want to have a dashboard to preview applications so that I am able to see all applications and courses in one overview.)_

_When I am on the dashboard all courses and their applications are displayed in columns._

* Application sorting

_(As an admin, I want to move applications around so that I can allocate applications according to statistics.)_

_When I select an application I am able to drag it and drop it in another position._
_When I see a red application then an offer has been rejected by the applicant._
_When I see an orange application then an offer has been sent._
_When I see a green application then an offer has been accepted._




---------------------------------
---------------------------------
Sprint 1
* Login
* Homepage
* Create Admin
* Create Application
* Create Applicant
The actors who initiate these are the admin and the applicant. We have no external actors.
![Use Case Sprint 1](https://user-images.githubusercontent.com/66670747/114360650-90568400-9b75-11eb-8725-fb054407f154.png)


Section descriptions
Use Case View
This gives us an overview of which use cases we are the focus of each iteration. These use cases usually show which functionality and architecture are important at that time. 

Logical View
Here the most important classes are described as well as the important use case realizations.
![WhatsApp Image 2021-04-07 at 13 56 13](https://user-images.githubusercontent.com/66670747/114372942-65bef800-9b82-11eb-8653-54bfbc321e5c.jpeg)

Development View
The development view is mostly concerned with software management. It makes use of a UML Component diagram.

Process View
This section elaborates on tasks included in the systems execution, interactions and configuration. Furthermore, it goes on to discuss the allocation of objects and classes to tasks.

Physical view
Discusses the multiple physical notes for the most typical platform configurations. It also goes on to describe the allocation of tasks from the Process View to the physical nodes.


Model View Controller Diagram 
![Copy of MVC](https://user-images.githubusercontent.com/66670747/114358627-669c5d80-9b73-11eb-9932-8298eaaa7e5a.png)
N-Tier Diagram
![Copy of N tier](https://user-images.githubusercontent.com/66670747/114358603-600de600-9b73-11eb-8a13-e489f4876f31.png)

