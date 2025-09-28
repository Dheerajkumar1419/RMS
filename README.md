Recruitment Management System - Backend

This project is a backend server for a Recruitment Management System built using ASP.NET Core web api
It provides APIs for user authentication, resume uploads, job postings, and applications.  
The system supports two roles:

Admin Can create job openings, view applicants, and see extracted resume data.
Applicant – Can upload resumes, view job openings, and apply to jobs.

---

Features

- User signup & login with JWT authentication.
- Role-based access (Admin / Applicant).
- Resume upload (PDF/DOCX only).
- Resume processing using a third-party API (mock integration in this version).
- Job postings by Admins.
- Applicants can apply to jobs.
- Admin can view applicant profiles and extracted resume details.

---

Project Structure
RecruitmentSystem/
│-- Controllers/
│ ├── AdminController.cs 
│ ├── AuthController.cs 
│ ├── JobsController.cs
│ ├── ResumeController.cs
│
│-- Data/
│ ├── AppDbContext.cs
│
|-- DTO/
│ ├── LoginDto.cs
│ ├── SignupDto.cs
│ 
|-- Models/
│ ├── User.cs
│ ├── Profile.cs
│ ├── Job.cs
│ ├── Application.cs
│ ├── ResumeData.cs
|
|
│--- Interface/
│	| ├── AuthService.cs
│	| ├── FileStorageService.cs
│	| ├── ResumeParserService.cs
│	|
|   |--IInterface/
|     ├── IAuthService.cs
|     ├── IFileStorageService.cs
|     ├── IResumeParserService.cs
│
│-- Program.cs
│-- appsettings.json
│-- README.md

---

Technologies Used
ASP.NET Core web api 8.0
SQL Server
JWT Authentication
Swagger (for API documentation)
Third-party Resume Parser API

---

Setup Instructions

1. Clone Repository
   git clone https://github.com/Dheerajkumar1419/Project.git
   cd RecruitmentSystem
2. Database Setup
   Open appsettings.json and update the connection string for SQL Server:

json
Copy code
"ConnectionStrings": {
    "conStr": "Server=(localdb)\\MSSQLLocalDB;Database=RecruitmentDB;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  Run migrations:
  add-migration Initial
  update-database

3. Run the Project

https://localhost:5001/swagger/index.html

API
Authentication
POST /signup – Register a new user

POST /login – Login and receive JWT token

Applicant
POST /uploadResume – Upload resume (PDF/DOCX only)

GET /jobs – View available jobs

GET /jobs/apply?job_id={job_id} – Apply for a job

Admin
POST /admin/job – Create a new job

GET /admin/job/{job_id} – View job details + applicants

GET /admin/applicants – View all users

GET /admin/applicant/{applicant_id} – View applicant’s resume data

Author
DHEERAJ KUMAR
dheerajrana2784gmail.com
+91 89882-66348
https://www.linkedin.com/in/dheeraj-kumar-771316333/