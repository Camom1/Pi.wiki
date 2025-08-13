Deliverable 1 – Project Definition and Software Requirements Specification (SRS)
1. Introduction
1.1 Product Perspective
PathWise is an AI-driven web platform that provides personalized career planning and job matching. It collects user data via a survey, generates a career roadmap, and integrates with job platforms to show matching opportunities.

System interfaces: Connects with job listing APIs (e.g., LinkedIn, Magneto).

User interfaces: Web-based, responsive (Bootstrap).

Hardware interfaces: Standard client devices (desktop, tablet, mobile).

Software interfaces: Django backend, REST APIs, AI API, job platform API.

Communications interfaces: HTTPS for secure API calls.

Memory: Must store at least 1,000 user profiles without degradation.

Operations: CRUD operations for profiles, job fetching, and roadmap generation.

Site adaptation requirements: To be determined.

1.2 Product Functions
Collect user profile data (skills, education, goals).

Generate AI-powered career roadmap with actionable steps.

Integrate with job APIs to fetch at least 20 relevant listings.

Filter job listings by skills, location, and target role.

Display roadmap and jobs in responsive UI.

Update roadmap dynamically when profile changes.

(Could have) notifications for new matching jobs.

(Could have) in-platform job applications.

1.3 User Characteristics
Target audience:

University students and recent graduates.

Young professionals seeking career change/advancement.

Job seekers needing tailored guidance.

Career guidance platforms or educational institutions.

User characteristics:

Varying technical proficiency.

Likely familiar with web navigation.

Motivated to improve career opportunities.

May have limited clarity on desired career path.

1.4 Limitations
Regulatory: Must comply with data protection regulations (e.g., GDPR, Colombian data protection laws).

Hardware limitations: None beyond typical end-user devices.

Interfaces to other applications: Dependent on stability of third-party job platform APIs.

Parallel operation: Support ≥100 concurrent users without degradation.

Quality requirements: Maintain 95% uptime; response times within performance targets.

Criticality: Medium.

Safety & security: Encryption in transit and at rest; restricted API access.

Physical/mental considerations: Simple, intuitive interface for varying skill levels.

2. References
Pathwise product overview.

Pathwise structured requirements.

ISO/IEC/IEEE 29148:2011.

Towards a new template for the specification of requirements in semi-structured natural language.

3. Specific Requirements
Split and Structured Requirements

Must Have
User Profile Storage
The Pathwise backend SHALL define a database schema for user profiles including fields for skills, 	experience, goals, and education, ensuring that the schema can store at least 1,000 user records 		without performance degradation.
The Pathwise backend SHALL implement Django model classes matching the user profile schema, 	allowing ORM-based create, read, update, and delete (CRUD) operations.
The Pathwise backend SHALL provide REST API endpoints for creating, updating, deleting, and 	retrieving user profiles, returning responses within 500 ms for 95% of requests.
User Survey Interface
The Pathwise frontend SHALL display a multi-step survey form built with Bootstrap, showing no more 	than 5 fields per step for better usability.
The Pathwise frontend SHALL prevent survey submission unless all mandatory fields are completed, 	displaying an error message within 0.5 seconds of clicking submit.
Job Platform API Integration
The Pathwise backend SHALL connect to the chosen job platform API (e.g., LinkedIn, Magneto) using 	valid API credentials, rejecting all requests with missing or expired tokens.
The Pathwise backend SHALL send job search requests to the job platform API based on stored 	profile data, retrieving at least 20 matching job listings per query.
The Pathwise backend SHALL parse retrieved job listings into a normalized format and store them in 	the database within 2 seconds of API response.
Career Roadmap Engine
The Pathwise backend SHALL send user profile data to the AI API and receive a career roadmap, 	completing the request in less than 5 seconds for 90% of cases.
The Pathwise backend SHALL structure the AI roadmap output into at least three actionable steps, 	each containing a description, required skills, and estimated timeline.
The Pathwise backend SHALL store the generated roadmap in the database, linking it to the user 	profile by a unique user ID.

Should Have
Job Matching Filter
The Pathwise backend SHALL filter retrieved job listings by required skills, location, and target job title, 	discarding results that match less than 70% of the profile criteria.
The Pathwise backend SHALL integrate the filtering function into the job retrieval pipeline, ensuring all 	displayed jobs are filtered before being sent to the frontend.
UI for Job Suggestions & Career Roadmap

The Pathwise frontend SHALL display job suggestions in a responsive Bootstrap template, showing at 	least 5 job listings per page.
The Pathwise frontend SHALL display the career roadmap in a visually distinct section, highlighting 	upcoming steps in a different color.
The Pathwise frontend SHALL adapt job suggestions and roadmap layouts to fit devices with a 		minimum screen width of 320px without requiring horizontal scrolling.
Profile Update & Dynamic Roadmap
The Pathwise backend SHALL provide an API endpoint to update user profiles, saving changes in 	under 1 second for 95% of requests.
The Pathwise backend SHALL trigger roadmap regeneration automatically upon profile update, 		generating a new roadmap within 5 seconds.
The Pathwise backend SHALL re-run job matching immediately after roadmap regeneration, replacing 	outdated job results in the user's dashboard.

Could Have
Notification System
The Pathwise backend SHALL trigger a notification when a new job listing matches at least 80% of the 	stored profile criteria.
The Pathwise system SHALL deliver notifications via email or in-app messages within 1 minute of 	detection.
In-Platform Job Applications
The Pathwise backend SHALL integrate with the job platform's application API to allow direct job 	applications from the platform.
The Pathwise system SHALL pre-fill application forms with stored profile data, allowing the user to 	review before submission.

Won't Yet
AI-Based Resume Review
1. The Pathwise development team SHALL design a future workflow for uploading resumes and sending them to an AI module for analysis, but SHALL NOT implement it in the current release.



3.1 Functions (FR##)
FR01 – Store user profiles with skills, experience, goals, education.

FR02 – Implement Django models for CRUD on user profiles.

FR03 – Provide REST API endpoints for CRUD user profiles.

FR04 – Multi-step survey UI.

FR05 – Prevent survey submission unless mandatory fields complete.

FR06 – Connect to job platform API with valid credentials.

FR07 – Query job API using stored profile data.

FR08 – Parse and store job listings in normalized format.

FR09 – Send profile data to AI API for roadmap generation.

FR10 – Structure roadmap into at least 3 actionable steps.

FR11 – Store roadmap linked to user ID.

FR12 – Filter jobs by skills, location, and target job title.

FR13 – Display jobs in responsive Bootstrap UI (≥5 per page).

FR14 – Display roadmap in distinct section with highlighting.

FR15 – Update roadmap when profile changes.

FR16 – Refresh job matches after roadmap update.

FR17 – (Could have) notify users when new jobs match ≥80% of profile.

FR18 – (Could have) enable in-platform job applications.

3.2 Usability Requirements (UR##)
UR01 – New users complete profile and survey in under 10 minutes on average.

UR02 – ≥90% of test users navigate from profile creation to job suggestions without help.

UR03 – All interactive elements labeled clearly, contrast ≥4.5:1.

UR04 – Load main pages in under 3 seconds for 95% of requests.

UR05 – Display confirmation message for actions within 1 second.

3.3 Logical Database Requirements (LDR##)
LDR01 – Store ≥1,000 profiles without performance loss.

LDR02 – Store job listings in normalized format with relevant fields.

LDR03 – Store roadmap data linked by unique user ID.

LDR04 – Maintain data integrity for CRUD operations.

LDR05 – Daily backup, retain for 30 days.

3.4 Constraints
CRUD responses ≤500 ms (95% of cases).

AI roadmap generation ≤30 seconds (90% of cases).

Job listings retrieved ≤2 seconds after API response.

Filtering integrated before sending jobs to frontend.

Dependent on third-party API availability.

4. Video
[Project Video – YouTube](https://youtu.be/AOjefzrxpco)

5. Project Management
[GitHub Repository](https://github.com/Camom1/Pi)
