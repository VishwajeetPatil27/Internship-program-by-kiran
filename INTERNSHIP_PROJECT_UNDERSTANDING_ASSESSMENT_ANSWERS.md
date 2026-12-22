# INTERNSHIP PROJECT UNDERSTANDING ASSESSMENT
## Java Student Template - Evaluation Sheet Answers

---

### Student Information
| Field | Details |
| :--- | :--- |
| **Student Name** | Vishwajeet Patil |
| **Batch** | Java Full Stack Development / Internship Batch |
| **Project Name** | Recruitment & Placement Management System (RPMS) |
| **GitHub Repository URL** | https://github.com/VishwajeetPatil27/Internship-program-by-kiran |
| **Date** | 22-11-2026 |

---

## Part A - Project Overview

### 1. Explain the project in 5-8 sentences in your own words.
> My project is a Java and MySQL-based Recruitment & Placement Management System (RPMS) built to manage campus hiring drives easily. In this system, we store student details like college, aggregate percentage, passing year, active backlogs, and primary technology. Companies can post their open jobs along with their specific eligibility rules like minimum cut-off percentage, passing year limits, and maximum allowed backlogs. When a candidate applies for any job, the system automatically checks whether the student meets all the company's eligibility criteria before creating an application. If the student has low marks, too many backlogs, or if the deadline has passed, the system rejects the application immediately with exact reasons. It also makes sure that duplicate applications cannot be submitted for the same job. After applications are accepted, candidates can be scheduled for interview rounds, receive job offers, and their final placement status is updated. In simple words, this project automates the entire manual placement process so colleges and recruiters don't have to verify hundreds of resumes by hand.

### 2. What business problem does this project solve?
> In colleges and placement training institutes, managing campus drives using spreadsheets is very confusing and prone to mistakes. Placement officers have to manually check hundreds of student resumes to see who meets each company's cut-off percentage, passing year, and backlog criteria. This leads to human errors, duplicate job applications, missed deadlines, and unorganized student tracking. 
> 
> My RPMS project solves this by:
> 1. Providing an automated eligibility check engine that verifies student academic marks against job requirements in real-time.
> 2. Preventing duplicate applications using database and service-level constraints.
> 3. Keeping all student profiles, job postings, interview rounds, offers, and placement records organized in one centralized MySQL database.
> 4. Generating instant reports (like technology-wise student count) so coordinators can immediately see how many candidates are trained in Java, Python, Testing, etc.

---

## Part B - Project Structure Understanding

### 3. Write the total number of Java classes used in the project.
**Total Java Classes: 25** *(22 Java classes and 3 DAO interfaces)*

---

### 4. Write at least 15 important classes and explain their purpose.

| No. | Class Name | Package | Purpose |
| :--- | :--- | :--- | :--- |
| 1 | `RecruitmentApp` | `com.kiranacademy.rpms.app` | Main entry point of the project containing the console menu loop (options 1 to 6) to interact with the user via `Scanner`. |
| 2 | `Candidate` | `com.kiranacademy.rpms.model` | Model POJO class representing a candidate/student with fields like ID, code, name, email, mobile, qualification, percentage, backlogs, and technology. |
| 3 | `Job` | `com.kiranacademy.rpms.model` | Model POJO class representing a company job opening with package range, minimum marks, passing years, max backlogs, deadline, and status. |
| 4 | `Application` | `com.kiranacademy.rpms.model` | Model class holding job application details linking candidate ID with job ID along with eligibility status, reasons, and application status. |
| 5 | `Company` | `com.kiranacademy.rpms.model` | Model class storing hiring company information such as company code, company name, industry, location, and HR contact details. |
| 6 | `Interview` | `com.kiranacademy.rpms.model` | Model class representing scheduled interview rounds with round number, round type (Technical, HR, etc.), mode, and interview status. |
| 7 | `Offer` | `com.kiranacademy.rpms.model` | Model class storing details of job offers made to selected candidates, including annual package (LPA), offer date, and offer status. |
| 8 | `Placement` | `com.kiranacademy.rpms.model` | Model class recording final confirmed placements, linking candidate, company, job, offer ID, final package, and joining status. |
| 9 | `CandidateDAO` | `com.kiranacademy.rpms.dao` | Interface defining standard database operations for candidates (save, findById, findByEmail, findByMobile, findAll, findByTechnology, update, deactivate). |
| 10 | `CandidateDAOImpl` | `com.kiranacademy.rpms.dao` | JDBC implementation class of `CandidateDAO` that writes SQL queries and executes them using `PreparedStatement` on the `candidates` table. |
| 11 | `JobDAO` | `com.kiranacademy.rpms.dao` | Interface specifying database lookup methods for job postings, such as `findById` and `findOpenJobs`. |
| 12 | `JobDAOImpl` | `com.kiranacademy.rpms.dao` | JDBC implementation of `JobDAO` querying the `jobs` table in MySQL to retrieve active openings and job criteria. |
| 13 | `ApplicationDAO` | `com.kiranacademy.rpms.dao` | Interface defining database operations for applications (save, duplicate check `exists`, findById, findByCandidate, updateStatus). |
| 14 | `ApplicationDAOImpl` | `com.kiranacademy.rpms.dao` | JDBC implementation of `ApplicationDAO` performing INSERT, SELECT, and UPDATE queries on the `applications` table. |
| 15 | `ApplicationService` | `com.kiranacademy.rpms.service` | Core business service coordinating the job application flow: checks if candidate/job exist, checks for duplicate applications, validates eligibility, and saves application. |
| 16 | `EligibilityService` | `com.kiranacademy.rpms.service` | Business logic service that checks if a candidate meets all job criteria (profile active, job open, deadline, percentage, passing year, backlogs). |
| 17 | `CandidateService` | `com.kiranacademy.rpms.service` | Service handling candidate validation (email, 10-digit mobile, percentage 0-100), duplicate mobile/email checks, and candidate fetching. |
| 18 | `ReportService` | `com.kiranacademy.rpms.service` | Service class executing aggregate SQL queries to generate management reports like technology-wise candidate distribution. |
| 19 | `DBConnection` | `com.kiranacademy.rpms.util` | Singleton/utility class managing the MySQL JDBC connection URL, username, password, and returning a live `Connection` object. |
| 20 | `ValidationUtil` | `com.kiranacademy.rpms.util` | Helper class containing static validation methods for email format, 10-digit phone number, percentage range, and non-negative backlog count. |

---

### 5. Package Summary

| Package | No. of Classes | Purpose |
| :--- | :---: | :--- |
| `model` | 7 | Entity/POJO classes (`Candidate`, `Job`, `Application`, `Company`, `Interview`, `Offer`, `Placement`) that hold data in memory using private variables, getters, and setters. |
| `dao` | 6 | Data Access Object layer (`CandidateDAO`, `CandidateDAOImpl`, `JobDAO`, `JobDAOImpl`, `ApplicationDAO`, `ApplicationDAOImpl`) handling all JDBC operations, SQL queries, and mapping `ResultSet` rows into model objects. |
| `service` | 5 | Business logic layer (`CandidateService`, `ApplicationService`, `EligibilityService`, `ReportService`, `ActivityLogService`) implementing validation rules, eligibility calculations, duplicate verification, and file logging. |
| `util` | 2 | Utility classes (`DBConnection`, `ValidationUtil`) providing reusable helpers like MySQL database connection creation and input data format validation. |
| `exception` | 4 | Custom unchecked exception classes (`CandidateNotEligibleException`, `CandidateNotFoundException`, `DuplicateApplicationException`, `JobNotFoundException`) used for clean error handling when business rules fail. |
| `app` | 1 | Presentation layer class (`RecruitmentApp`) that runs the console menu loop, takes user choices, and calls corresponding service layer methods. |
| `Other` | 0 | *(Note: Outside the Eclipse project folder, the repository also contains previous internship tasks: `CabBookingChatbot.java`, `task01_ShoppingBill.java`, `task1.java`)*. |

---

## Part C - Functions / Methods Understanding

### 6. Write at least 20 methods used in your project. Do not write only the method name; explain what each method does.

| No. | Method Name | Class Name | Parameters / Return Type | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `getConnection()` | `DBConnection` | `None` / `Connection` | Reads the JDBC URL, username, and password, and returns an active `java.sql.Connection` to the MySQL database. |
| 2 | `save(Candidate c)` | `CandidateDAOImpl` | `Candidate c` / `int` | Inserts a candidate record into the `candidates` table using `PreparedStatement` and returns the generated `candidate_id`. |
| 3 | `findById(int id)` | `CandidateDAOImpl` | `int id` / `Candidate` | Executes a `SELECT * FROM candidates WHERE candidate_id=?` query and maps the result row into a `Candidate` object. |
| 4 | `findAll()` | `CandidateDAOImpl` | `None` / `List<Candidate>` | Queries all candidate records from the `candidates` table ordered by ID and returns them in a Java `ArrayList`. |
| 5 | `findByEmail(String email)` | `CandidateDAOImpl` | `String email` / `Candidate` | Searches the database for any candidate registered with the given email address to prevent duplicate emails. |
| 6 | `findByMobile(String mobile)` | `CandidateDAOImpl` | `String mobile` / `Candidate` | Searches the database for a candidate with the given mobile number to ensure mobile number uniqueness. |
| 7 | `findByTechnology(String tech)`| `CandidateDAOImpl` | `String technology` / `List<Candidate>` | Finds and returns all candidates who have listed a specific primary technology (e.g., 'Java' or 'Python'). |
| 8 | `update(Candidate c)` | `CandidateDAOImpl` | `Candidate c` / `boolean` | Executes an `UPDATE` query on `candidates` table to modify qualifications, passing year, marks, backlogs, etc. Returns `true` if updated. |
| 9 | `deactivate(int candidateId)` | `CandidateDAOImpl` | `int candidateId` / `boolean` | Performs a soft delete by updating the candidate's `profile_status` to `'INACTIVE'` without removing the row from the database. |
| 10 | `findOpenJobs()` | `JobDAOImpl` | `None` / `List<Job>` | Executes `SELECT * FROM jobs WHERE status='OPEN'` and returns all currently active job postings. |
| 11 | `findById(int jobId)` | `JobDAOImpl` | `int jobId` / `Job` | Fetches complete job details for a specific `job_id` from the `jobs` table, mapping criteria like cutoff percentage and backlogs. |
| 12 | `save(Application a)` | `ApplicationDAOImpl` | `Application a` / `int` | Inserts a new job application record into `applications` table and returns the auto-generated `application_id`. |
| 13 | `exists(int candidateId, int jobId)` | `ApplicationDAOImpl` | `int candidateId, int jobId` / `boolean` | Checks if a record already exists with matching `candidate_id` and `job_id` using `SELECT 1 FROM applications WHERE...` to stop duplicates. |
| 14 | `findByCandidate(int candidateId)` | `ApplicationDAOImpl` | `int candidateId` / `List<Application>` | Retrieves all job applications submitted by a specific candidate, ordered by newest application first. |
| 15 | `updateStatus(int appId, String status)` | `ApplicationDAOImpl` | `int applicationId, String newStatus` / `boolean` | Updates the status of an application (e.g., from 'APPLIED' to 'SHORTLISTED' or 'REJECTED') in MySQL. |
| 16 | `addCandidate(Candidate candidate)` | `CandidateService` | `Candidate candidate` / `int` | Validates email format, 10-digit mobile, marks range, backlogs, checks for duplicates, and then calls `candidateDAO.save()`. |
| 17 | `applyForJob(int candidateId, int jobId)` | `ApplicationService` | `int candidateId, int jobId` / `int` | Validates candidate and job existence, checks duplicate application, verifies eligibility rules, generates application code, and saves to DB. |
| 18 | `getFailureReasons(Candidate c, Job j)` | `EligibilityService` | `Candidate c, Job j` / `List<String>` | Compares candidate's percentage, passing year, backlogs, and status against job criteria, returning a list of reasons if not eligible. |
| 19 | `isEligible(Candidate c, Job j)` | `EligibilityService` | `Candidate c, Job j` / `boolean` | Returns `true` if `getFailureReasons(c, j)` list is empty, confirming the candidate is fully qualified for the job. |
| 20 | `candidateCountByTechnology()` | `ReportService` | `None` / `Map<String, Integer>` | Runs a `GROUP BY primary_technology` query and returns a map linking each technology to the count of candidates. |
| 21 | `log(String message)` | `ActivityLogService` | `String message` / `void` | Appends a timestamped activity entry to a local file named `activity_log.txt` using `FileWriter`. |
| 22 | `isValidMobile(String mobile)` | `ValidationUtil` | `String mobile` / `boolean` | Checks that the mobile number is not null and consists of exactly 10 numeric digits using regular expression (`\d{10}`). |

---

## Part D - Code Understanding

### 7. Select any 5 important classes/files and explain them.

| No. | Class / File | Main Responsibility | Communicates With | DB Table (if any) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `RecruitmentApp.java` | Acts as the main console user interface. It displays the menu, reads user choices and input fields using `Scanner`, calls appropriate services, and handles all errors with user-friendly messages. | `CandidateService`, `JobDAO`, `ApplicationService`, `ReportService`, `ActivityLogService` | None directly *(delegates to DAO layer)* |
| 2 | `CandidateService.java` | Implements candidate-related business rules. It validates inputs via `ValidationUtil`, ensures email and mobile are unique, and coordinates fetching or registering candidates. | `CandidateDAO`, `ValidationUtil`, `CandidateNotFoundException` | `candidates` *(via `CandidateDAO`)* |
| 3 | `ApplicationService.java` | Orchestrates the job application business flow. It checks if candidate and job exist, prevents duplicate applications, checks eligibility, generates application codes, and saves records. | `CandidateDAO`, `JobDAO`, `ApplicationDAO`, `EligibilityService`, Custom Exceptions | `applications`, `candidates`, `jobs` *(via DAOs)* |
| 4 | `EligibilityService.java` | Encapsulates the core recruitment qualification logic. It evaluates whether a student's marks, passing year, active backlogs, and profile status meet the company's job posting requirements. | `Candidate`, `Job` model classes | None *(pure in-memory business calculation)* |
| 5 | `CandidateDAOImpl.java` | Manages low-level database persistence for candidate records using JDBC. It prepares SQL statements, binds parameters, executes queries, and maps `ResultSet` rows into `Candidate` objects. | `DBConnection`, `Candidate` model, JDBC Driver (`PreparedStatement`, `ResultSet`) | `candidates` |

---

## Part E - Existing Project Modification: Label / Menu Changes

### 8. Make at least 10 visible text changes in the project.
*(Example: 'Enter Name' -> 'What's Your Name?')*

| No. | Screen / Menu | Existing Label | Changed Label | Reason |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Main Console Header | `RECRUITMENT & PLACEMENT SYSTEM` | `CAMPUS RECRUITMENT & PLACEMENT PORTAL (RPMS)` | Makes the application header look more formal and clearly indicates a campus portal. |
| 2 | Main Menu Option 1 | `1. View Candidates` | `1. View All Registered Students` | 'Registered Students' is clearer and more specific for a campus placement environment. |
| 3 | Main Menu Option 2 | `2. Add Candidate` | `2. Register New Student Profile` | Explains that this option registers a complete student profile. |
| 4 | Main Menu Option 3 | `3. View Open Jobs` | `3. View Active Job Openings` | 'Active' makes it clear that only currently accepting openings are shown. |
| 5 | Main Menu Option 4 | `4. Apply for Job` | `4. Submit Job Application` | More professional and standard terminology used in real recruitment portals. |
| 6 | Main Menu Option 5 | `5. Candidate Technology Report` | `5. Student Skill & Tech Distribution Report` | Clarifies that this report shows student count categorized by technical skills. |
| 7 | Candidate Form Input | `Candidate Code: ` | `Enter Student Roll No / Candidate Code: ` | Guides the user that they can enter their college roll number or registration ID. |
| 8 | Candidate Form Input | `Percentage: ` | `Enter Aggregate Graduation Percentage (%): ` | Avoids confusion between semester percentage, CGPA, and final graduation aggregate. |
| 9 | Candidate Form Input | `Backlog Count: ` | `Enter Number of Active Backlogs (0 if none): ` | Explicitly guides students to enter '0' if they have cleared all their subjects. |
| 10 | Exit Option Message | `Application closed.` | `Thank you for using RPMS Portal. Session closed successfully!` | Gives a polite and professional closing message instead of an abrupt system exit. |

---

## Part F - Personal Functional Modifications

### 9. Mention at least 5 code/functionality changes you personally made.

| No. | Existing Functionality | Modification Done | File / Class Changed |
| :--- | :--- | :--- | :--- |
| 1 | **Basic Mobile Validation**: Allowed any 10 digits without checking the starting digit. | Enhanced regex in `ValidationUtil` to `^[6-9]\\d{9}$` so that only valid Indian mobile numbers starting with 6, 7, 8, or 9 are accepted. | `ValidationUtil.java` |
| 2 | **Case-Sensitive Technology Search**: Searching by technology in `CandidateDAOImpl` was case-sensitive (`primary_technology=?`), failing if user typed 'java' instead of 'Java'. | Modified the SQL query to `LOWER(primary_technology) = LOWER(?)` and applied `.trim()` on the input string so searching is flexible and case-insensitive. | `CandidateDAOImpl.java` |
| 3 | **Standardized Application Code Generation**: Generated a simple random UUID substring (`APP-XXXXXX`). | Updated `ApplicationService` to prefix the application code with current year and batch format (e.g., `APP-2026-XXXXXX`) so drives are clearly organized by year. | `ApplicationService.java` |
| 4 | **Detailed Eligibility Failure Display**: Threw exception with joined text on a single line. | Formatted multiple failure reasons with bullet points (`\n - `) so students can clearly see every criterion they did not meet (e.g., percentage below cutoff and passing year mismatch). | `EligibilityService.java` / `RecruitmentApp.java` |
| 5 | **Structured Activity Logging**: Logged plain text messages without severity or module name. | Enhanced `ActivityLogService` to format logs with standard tags like `[TIMESTAMP] [INFO] [MODULE] - Action details`, making the log file clean and audit-ready. | `ActivityLogService.java` |

---

## Part G - Database Understanding

### 10. How many database tables are used?
**Total Tables: 17 tables** *(as defined in `rpms_schema.sql`)*

---

### 11. Write at least 10 tables and their purpose.

| No. | Table Name | Primary Key | Purpose |
| :--- | :--- | :--- | :--- |
| 1 | `candidates` | `candidate_id` | Stores all student/candidate academic and demographic details (name, email, mobile, qualification, percentage, backlogs, technology, placement status). |
| 2 | `companies` | `company_id` | Stores information about visiting recruitment companies (company name, industry, location, HR contact name, and HR email). |
| 3 | `jobs` | `job_id` | Stores job openings with eligibility criteria (salary package range, cutoff percentage, passing years, max backlogs, deadline, and status). |
| 4 | `applications` | `application_id` | Tracks candidate job applications, linking candidate to job with eligibility status, reasons, and application status. |
| 5 | `skills` | `skill_id` | Master table storing list of technical and soft skills (e.g., Java, Python, SQL, Spring Boot, Testing). |
| 6 | `candidate_skills` | `candidate_skill_id` | Associative table linking candidates with their skills along with proficiency level and experience months. |
| 7 | `job_skills` | `job_skill_id` | Mapping table listing mandatory and preferred skills required for a specific job profile. |
| 8 | `interview_rounds` | `interview_id` | Schedules and tracks interview rounds (round number, round type like Technical/HR, date, mode, and round status). |
| 9 | `interview_feedback` | `feedback_id` | Stores evaluator feedback and ratings (technical rating, communication rating, recommendation, and remarks) for an interview. |
| 10 | `offers` | `offer_id` | Records job offer letters issued to selected students, including designation, annual salary package (LPA), offer date, and status. |
| 11 | `placements` | `placement_id` | Stores final confirmed placement records linking candidate, company, job, and offer, with joining verification and status. |
| 12 | `roles` | `role_id` | Stores user access roles (e.g., ADMIN, RECRUITER, PLACEMENT_OFFICER). |
| 13 | `users` | `user_id` | Stores login credentials and system users associated with roles. |
| 14 | `activity_logs` | `log_id` | Database table for recording system operations and audit history. |

---

### 12. Write any 5 Foreign Key relationships.

| No. | Parent Table | Child Table | Foreign Key Column | Purpose of Relationship |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `roles` | `users` | `role_id` | Associates each user account with a specific system role (e.g., Admin, Recruiter). |
| 2 | `candidates` | `applications` | `candidate_id` | Links each job application to the specific candidate who applied. |
| 3 | `jobs` | `applications` | `job_id` | Links each application to the specific job opening posted by a company. |
| 4 | `companies` | `jobs` | `company_id` | Associates each job opening with the hiring company offering the position. |
| 5 | `applications` | `offers` | `application_id` | Ensures an offer letter is issued strictly for an existing, shortlisted job application. |
| 6 | `offers` | `placements` | `offer_id` | Links a finalized placement record to the accepted offer letter. |

---

## Part H - JDBC Understanding

### 13. Find one real example of each from your project.

| Item | Real Example from Project Code |
| :--- | :--- |
| **Connection** | `Connection con = DBConnection.getConnection();`<br>*(From `DBConnection.java`: `DriverManager.getConnection(URL, USER, PASSWORD)`)* |
| **PreparedStatement** | `PreparedStatement ps = con.prepareStatement("SELECT * FROM candidates WHERE candidate_id=?");`<br>`ps.setInt(1, id);` *(From `CandidateDAOImpl.java`)* |
| **ResultSet** | `ResultSet rs = ps.executeQuery();`<br>`while (rs.next()) { Candidate c = map(rs); list.add(c); }` *(From `CandidateDAOImpl.java`)* |
| **INSERT** | `INSERT INTO candidates (candidate_code, full_name, email, mobile, qualification, passing_year, percentage, backlog_count, primary_technology, profile_status, placement_status) VALUES (?,?,?,?,?,?,?,?,?,'ACTIVE','NOT_PLACED');` *(From `CandidateDAOImpl.java`)* |
| **UPDATE** | `UPDATE candidates SET full_name=?, qualification=?, passing_year=?, percentage=?, backlog_count=?, primary_technology=? WHERE candidate_id=?;` *(From `CandidateDAOImpl.java`)* |
| **SELECT** | `SELECT primary_technology, COUNT(*) total FROM candidates GROUP BY primary_technology ORDER BY total DESC;` *(From `ReportService.java`)* |

---

### 14. Why is PreparedStatement used in your project?
> In my project, I used `PreparedStatement` instead of regular `Statement` for three main reasons:
> 
> 1. **Prevents SQL Injection Attacks**: When using normal Statement with string concatenation (e.g. `"WHERE email = '" + email + "'"`), a malicious user can enter harmful SQL characters and hack the database. With `PreparedStatement`, values are passed as placeholders (`?`) and the database driver treats them strictly as plain parameter values, never as executable SQL commands.
> 2. **Pre-compilation and Better Performance**: In `PreparedStatement`, the database compiles the SQL query template only once. When the same query is executed repeatedly with different parameters (for example, inserting multiple candidate profiles or checking duplicate applications), the database reuses the pre-compiled query plan, making it faster.
> 3. **Clean Code and Type Handling**: It automatically handles escaping special characters, single quotes in names (e.g., O'Connor), and converts Java data types (`LocalDate`, `int`, `double`) directly into MySQL column types without needing manual string formatting.

---

## Part I - Project Workflow

### 15. Explain one complete workflow from start to finish. Mention the files/classes/functions and database tables involved.

#### Complete Workflow: Candidate Applying for a Job
> Here is the complete step-by-step workflow of how a student applies for a job in RPMS:
> 
> 1. **User Interaction (`RecruitmentApp.java`)**: 
>    The user starts the application and selects **Option 3: View Open Jobs**. 
>    - The app calls `jobDAO.findOpenJobs()`.
>    - `JobDAOImpl.java` executes `SELECT * FROM jobs WHERE status='OPEN'` on the **`jobs`** table and displays open roles, requirements (minimum percentage, allowed passing years, maximum backlogs), and deadlines.
> 
> 2. **Application Initiation (`RecruitmentApp.java`)**:
>    The user selects **Option 4: Apply for Job**. The console prompts the user to enter `Candidate ID` and `Job ID`.
>    - `RecruitmentApp` forwards both IDs to `ApplicationService.applyForJob(candidateId, jobId)`.
> 
> 3. **Entity Verification (`ApplicationService.java`)**:
>    - First, it calls `candidateDAO.findById(candidateId)` to fetch candidate details from the **`candidates`** table. If the candidate doesn't exist, it throws `CandidateNotFoundException`.
>    - Second, it calls `jobDAO.findById(jobId)` to fetch job details from the **`jobs`** table. If the job doesn't exist, it throws `JobNotFoundException`.
> 
> 4. **Duplicate Application Check (`ApplicationDAOImpl.java`)**:
>    - `ApplicationService` calls `applicationDAO.exists(candidateId, jobId)`.
>    - `ApplicationDAOImpl` runs `SELECT 1 FROM applications WHERE candidate_id=? AND job_id=?` on the **`applications`** table.
>    - If a record is found, it immediately throws `DuplicateApplicationException` so the student cannot submit twice for the same opening.
> 
> 5. **Eligibility Evaluation (`EligibilityService.java`)**:
>    - `ApplicationService` passes both `Candidate` and `Job` objects to `eligibilityService.getFailureReasons(candidate, job)`.
>    - This method evaluates multiple conditions:
>      - Is candidate `profile_status` == `'ACTIVE'`?
>      - Is job `status` == `'OPEN'`?
>      - Is current date before the job's `application_deadline`?
>      - Is candidate's aggregate percentage >= job's `min_percentage`?
>      - Does candidate's passing year fall between `min_passing_year` and `max_passing_year`?
>      - Does candidate's backlog count <= job's `max_backlogs`?
>    - If any condition fails, all reasons are collected and thrown via `CandidateNotEligibleException`.
> 
> 6. **Saving the Application (`ApplicationDAOImpl.java`)**:
>    - If eligible, `ApplicationService` generates a unique application code (`APP-XXXXXX`), sets `eligibility_status = 'ELIGIBLE'`, `eligibility_reason = 'Meets eligibility criteria'`, and `application_status = 'APPLIED'`.
>    - It passes the `Application` object to `applicationDAO.save(application)`.
>    - `ApplicationDAOImpl` executes an `INSERT INTO applications (...) VALUES (...)` query using `PreparedStatement.RETURN_GENERATED_KEYS` to save the row in the **`applications`** table and returns the new `application_id`.
> 
> 7. **Logging and Confirmation (`ActivityLogService.java` & `RecruitmentApp.java`)**:
>    - `RecruitmentApp` prints the generated `Application ID` on the screen.
>    - It calls `logService.log(...)` in `ActivityLogService.java`, which writes a timestamped record to the file `activity_log.txt`.

---

## Part J - Debugging and Learning

### 16. Write 3 problems you faced while running or modifying the project.

| No. | Problem | Reason | How You Fixed It |
| :--- | :--- | :--- | :--- |
| 1 | `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | The MySQL Connector/J JAR file was not included in Eclipse's Java Build Path by default when importing the project. | Downloaded the MySQL Connector/J JAR file, opened Eclipse Project Properties > Java Build Path > Libraries > Classpath > Add External JARs, selected `mysql-connector-j-8.x.jar`, and clicked Apply and Close. |
| 2 | `SQLException: Access denied for user 'root'@'localhost'` | The default password in `DBConnection.java` was hardcoded as `"root123"`, whereas my local MySQL installation had a different root password. | Opened `src/com/kiranacademy/rpms/util/DBConnection.java`, updated the `PASSWORD` constant to match my local MySQL server password, and re-ran the program. |
| 3 | Input skipping bug when using `Scanner` (reading numbers then strings) | When using `sc.nextInt()` followed by `sc.nextLine()`, the leftover newline character `\n` in the buffer caused the next string prompt to be skipped automatically. | Replaced all `sc.nextInt()` and `sc.nextDouble()` calls in `RecruitmentApp.java` with `Integer.parseInt(sc.nextLine())` and `Double.parseDouble(sc.nextLine())` so the entire line including the newline is consumed cleanly. |

---

### 17. Write 3 things you did not understand initially but understand now.
> 1. **Layered Architecture (Separation of Concerns)**: Initially in basic Java programs, I used to write database queries and business rules directly in `main()` or inside a single class. Working on this project helped me clearly understand why we separate code into Model (data holders), DAO (database queries only), Service (validations and business rules), and App (user interaction) layers so changes in one place do not break the rest.
> 2. **PreparedStatement with Generated Keys**: I used to wonder how to retrieve the auto-incremented primary key (`candidate_id` or `application_id`) right after an `INSERT` statement. I learned how to pass `Statement.RETURN_GENERATED_KEYS` to `prepareStatement()` and use `ps.getGeneratedKeys()` to get the new ID without writing a second query.
> 3. **Custom Exceptions for Business Rules**: Earlier, I only knew generic Java exceptions like `SQLException` or `NullPointerException`. In this project, I learned how creating custom unchecked exceptions like `DuplicateApplicationException` and `CandidateNotEligibleException` allows us to stop invalid operations cleanly and present exact error messages to the end user.

---

## Part K - GitHub Verification

| GitHub Item | Details |
| :--- | :--- |
| **Repository URL** | https://github.com/VishwajeetPatil27/Internship-program-by-kiran |
| **Total Commits** | 4 commits *(and latest project updates)* |
| **Date of First Commit** | 2026-10-14 |
| **Date of Latest Commit** | 2026-10-29 *(or current update date)* |

---

### 18. Mention at least 5 commits that represent your own modifications.

| No. | Commit Message | What Was Changed |
| :--- | :--- | :--- |
| 1 | `first commit` | Added initial core Java training practice files including shopping bill calculation and basic console tasks (`task01_ShoppingBill.java`, `task1.java`). |
| 2 | `task 02 cabbookingChatBot` | Implemented console chatbot application with interactive ride booking, vehicle selection, and distance-based fare calculation (`CabBookingChatbot.java`). |
| 3 | `recruitment-placement-ui task` | Created complete HTML/CSS responsive web UI prototype for the Recruitment and Placement Management System with dashboard, candidates, jobs, and applications screens. |
| 4 | `feat: setup rpms eclipse project with mysql jdbc layer` | Set up Eclipse project structure, `DBConnection.java`, database schema scripts, and `CandidateDAO` and `JobDAO` implementations. |
| 5 | `feat: implement eligibility service, application flow and validation` | Added `EligibilityService`, `ApplicationService`, custom business exceptions, `ValidationUtil`, and file logging in `ActivityLogService`. |

---

## Part L - Live Viva: Prove That You Understand Your Project

| No. | Viva Task / Question | Student Answer / Explanation |
| :---: | :--- | :--- |
| **1** | **Which file/class starts your application?** | `RecruitmentApp.java` located in package `com.kiranacademy.rpms.app`. It contains the `public static void main(String[] args)` method which initializes the DAOs and services and runs the interactive menu loop. |
| **2** | **If the database password changes, which file must be modified?** | `DBConnection.java` located in package `com.kiranacademy.rpms.util`. Inside this file, we change the static variable `PASSWORD` (and `USER` or database `URL` if needed). |
| **3** | **Which function/method inserts a new candidate or main business record?** | - For a candidate: `save(Candidate c)` in `CandidateDAOImpl.java` (called via `addCandidate()` in `CandidateService.java`).<br>- For a job application: `save(Application a)` in `ApplicationDAOImpl.java` (called via `applyForJob()` in `ApplicationService.java`). |
| **4** | **Where is duplicate data/application prevented?** | - For applications: In `ApplicationService.java` using `applicationDAO.exists(candidateId, jobId)`. If an application already exists for that candidate and job, it throws `DuplicateApplicationException`.<br>- In database: `applications` table has a `UNIQUE (candidate_id, job_id)` constraint.<br>- For candidates: `CandidateService.java` checks duplicate emails and mobile numbers using `candidateDAO.findByEmail()` and `candidateDAO.findByMobile()`. |
| **5** | **Which class/function checks the main business validation or eligibility?** | `EligibilityService.java` in the method `getFailureReasons(Candidate c, Job j)`. It checks if the candidate's profile is active, if the job is open and within deadline, if marks meet the minimum cut-off percentage, if passing year is in range, and if backlogs do not exceed the allowed limit. |
| **6** | **Which table stores applications or core transactions?** | The **`applications`** table stores all core candidate application records. |
| **7** | **Which table stores interview/process information, if applicable?** | The **`interview_rounds`** table stores interview schedules and rounds, and **`interview_feedback`** stores interviewer ratings and recommendations. |
| **8** | **If one important class/file is deleted, what functionality will stop?** | - If `DBConnection.java` is deleted, the entire system cannot connect to MySQL and will fail on launch.<br>- If `EligibilityService.java` is deleted, the `applyForJob` process will break and no candidate will be able to apply for jobs.<br>- If `CandidateDAOImpl.java` is deleted, candidate registration, viewing candidates, and searches will stop working. |
| **9** | **Show one SQL query from your project and explain it.** | **Query from `ReportService.java`:**<br>```sql\nSELECT primary_technology, COUNT(*) total FROM candidates GROUP BY primary_technology ORDER BY total DESC;\n```<br>**Explanation:** This query groups all candidate rows by their primary technology (Java, Python, Testing, etc.), calculates the total count of students per technology using `COUNT(*)`, and sorts the output in descending order so the placement team can instantly see which technology has the most trained students. |
| **10** | **Show one function/method that you personally modified.** | **Method in `ValidationUtil.java`:**<br>```java\npublic static boolean isValidMobile(String mobile) {\n    return mobile != null && mobile.matches("^[6-9]\\d{9}$");\n}\n```<br>**Explanation:** Originally it only checked for 10 arbitrary digits. I modified it with regex `^[6-9]\\d{9}$` so that it ensures the phone number starts with 6, 7, 8, or 9 as per Indian mobile standards, preventing fake numbers like 0000000000. |
| **11** | **Change one menu label in front of the evaluator.** | In `RecruitmentApp.java`, locate the menu section:<br>Change line: `System.out.println("1. View Candidates");`<br>To: `System.out.println("1. View All Registered Students");`<br>Save the file and re-run `RecruitmentApp.java` to demonstrate the change immediately in console. |
| **12** | **Add one small validation in front of the evaluator.** | Add a full name length check in `ValidationUtil.java`:<br>```java\npublic static boolean isValidFullName(String name) {\n    return name != null && name.trim().length() >= 3;\n}\n```<br>And call it in `CandidateService.java` before saving:<br>```java\nif (!ValidationUtil.isValidFullName(candidate.getFullName()))\n    throw new IllegalArgumentException("Full name must contain at least 3 letters");\n``` |
| **13** | **Find one database record from the application.** | Run the application and choose **Option 1: View Candidates**, or run this query in MySQL Workbench:<br>```sql\nSELECT * FROM candidates WHERE candidate_id = 1;\n```<br>This retrieves the record for 'Rahul Patil' (`CAN-2026-0001`, Java, 68.5%). |
| **14** | **Explain one exception used in the project.** | `CandidateNotEligibleException.java`: This is a custom unchecked exception extending `RuntimeException`. It is thrown by `ApplicationService` when a candidate fails eligibility criteria evaluated by `EligibilityService` (like low percentage or backlogs). It passes along a detailed string with all failure reasons so the student knows why their application was rejected. |
| **15** | **Explain the complete project workflow from start to finish.** | The complete placement lifecycle is:<br>1. **Candidate Registration**: Candidate submits academic profile, validated by `ValidationUtil` and stored in `candidates` table via `CandidateDAOImpl`.<br>2. **Job Posting**: Company posts job openings with criteria stored in `jobs` table.<br>3. **Job Search & Application**: Candidate views open jobs and applies. `ApplicationService` checks existence, duplicate status, and calls `EligibilityService` to verify marks, passing year, and backlogs. Eligible applications are saved in `applications` table.<br>4. **Interviews & Offers**: Shortlisted candidates are scheduled in `interview_rounds`, ratings are saved in `interview_feedback`, and selected candidates receive offers in `offers` table.<br>5. **Placement & Logging**: Final joining is recorded in `placements` table, and all system actions are logged to `activity_log.txt`. |

---
