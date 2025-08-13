# Deliverable 1 – Project Definition and Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Product Perspective
PathWise is an AI-driven web platform that provides personalized career planning and job matching. It collects user data via a survey, generates a career roadmap, and integrates with job platforms to show matching opportunities.

- **System interfaces:** Connects with job listing APIs (e.g., LinkedIn, Magneto).
- **User interfaces:** Web-based, responsive (Bootstrap).
- **Hardware interfaces:** Standard client devices (desktop, tablet, mobile).
- **Software interfaces:** Django backend, REST APIs, AI API, job platform API.
- **Communications interfaces:** HTTPS for secure API calls.
- **Memory:** Must store at least 1,000 user profiles without degradation.
- **Operations:** CRUD operations for profiles, job fetching, and roadmap generation.
- **Site adaptation requirements:** To be determined.

### 1.2 Product Functions
- Collect user profile data (skills, education, goals).
- Generate AI-powered career roadmap with actionable steps.
- Integrate with job APIs to fetch at least 20 relevant listings.
- Filter job listings by skills, location, and target role.
- Display roadmap and jobs in responsive UI.
- Update roadmap dynamically when profile changes.
- *(Could have)* notifications for new matching jobs.
- *(Could have)* in-platform job applications.

### 1.3 User Characteristics
**Target audience:**
- University students and recent graduates.
- Young professionals seeking career change/advancement.
- Job seekers needing tailored guidance.
- Career guidance platforms or educational institutions.

**User characteristics:**
- Varying technical proficiency.
- Likely familiar with web navigation.
- Motivated to improve career opportunities.
- May have limited clarity on desired career path.

### 1.4 Limitations
- **Regulatory:** Must comply with data protection regulations (e.g., GDPR, Colombian data protection laws).
- **Hardware limitations:** None beyond typical end-user devices.
- **Interfaces to other applications:** Dependent on stability of third-party job platform APIs.
- **Parallel operation:** Support ≥100 concurrent users without degradation.
- **Quality requirements:** Maintain 95% uptime; response times within performance targets.
- **Criticality:** Medium.
- **Safety & security:** Encryption in transit and at rest; restricted API access.
- **Physical/mental considerations:** Simple, intuitive interface for varying skill levels.

---

## 2. References
- Pathwise product overview.
- Pathwise structured requirements.
- ISO/IEC/IEEE 29148:2011.
- *Towards a new template for the specification of requirements in semi-structured natural language*.

---

## 3. Specific Requirements

### 3.1 Functional Requirements (FR##)
- **FR01** – Store user profiles with skills, experience, goals, education.
- **FR02** – Implement Django models for CRUD on user profiles.
- **FR03** – Provide REST API endpoints for CRUD user profiles.
- **FR04** – Multi-step survey UI.
- **FR05** – Prevent survey submission unless mandatory fields complete.
- **FR06** – Connect to job platform API with valid credentials.
- **FR07** – Query job API using stored profile data.
- **FR08** – Parse and store job listings in normalized format.
- **FR09** – Send profile data to AI API for roadmap generation.
- **FR10** – Structure roadmap into at least 3 actionable steps.
- **FR11** – Store roadmap linked to user ID.
- **FR12** – Filter jobs by skills, location, and target job title.
- **FR13** – Display jobs in responsive Bootstrap UI (≥5 per page).
- **FR14** – Display roadmap in distinct section with highlighting.
- **FR15** – Update roadmap when profile changes.
- **FR16** – Refresh job matches after roadmap update.
- **FR17** – *(Could have)* notify users when new jobs match ≥80% of profile.
- **FR18** – *(Could have)* enable in-platform job applications.

### 3.2 Usability Requirements (UR##)
- **UR01** – New users complete profile and survey in under 10 minutes on average.
- **UR02** – ≥90% of test users navigate from profile creation to job suggestions without help.
- **UR03** – All interactive elements labeled clearly, contrast ≥4.5:1.
- **UR04** – Load main pages in under 3 seconds for 95% of requests.
- **UR05** – Display confirmation message for actions within 1 second.

### 3.3 Logical Database Requirements (LDR##)
- **LDR01** – Store ≥1,000 profiles without performance loss.
- **LDR02** – Store job listings in normalized format with relevant fields.
- **LDR03** – Store roadmap data linked by unique user ID.
- **LDR04** – Maintain data integrity for CRUD operations.
- **LDR05** – Daily backup, retain for 30 days.

### 3.4 Constraints
- CRUD responses ≤500 ms (95% of cases).
- AI roadmap generation ≤30 seconds (90% of cases).
- Job listings retrieved ≤2 seconds after API response.
- Filtering integrated before sending jobs to frontend.
- Dependent on third-party API availability.

---

## 4. Video
[YouTube – Project Video](https://youtu.be/AOjefzrxpco)
