# sf30-talentbridge
Salesforce TalentBridge Project - 30 Days Learning Challenge
# TalentBridge - Salesforce 30 Days Challenge

## Day 1 - Getting Started

### What I Set Up
- Explored the Salesforce Sales App.
- Checked Salesforce Organization Information.
- Configured India Standard Time (Asia/Kolkata).
- Created two client Accounts:
  - Nimbus Software
  - Orbit Fintech

### What I Learned
I learned how Salesforce Accounts represent client companies and how to navigate the Salesforce Sales App.

### Progress
Day 1 completed. Continuing the TalentBridge Salesforce project.

## Day 2 - Job Openings (Custom Object)

### What I Built
- Created my first custom object: Job Opening.
- Added Client as a Lookup Relationship with Account.
- Created Status picklist with Open, On Hold, and Closed values.
- Added Min Experience field to store required experience.
- Created three job records: Salesforce Developer, QA Engineer, and Java Lead.
- Created an Open Jobs list view with relevant filters and columns.

### Key Learning
Learned how custom objects, fields, and relationships help organize business-specific data in Salesforce.

Also understood the difference between a Field Label (user-friendly name) and an API Name (unique technical name).

**Progress:** Day 2 completed. Moving towards building a complete TalentBridge Recruitment Management Application.

## Day 3 - Candidates and Applications

### What I Built
- Created a Candidate custom object to manage candidate information.
- Added fields for Email and Total Experience.
- Created an Application junction object to connect Candidates with Job Openings.
- Established two Master-Detail Relationships between Candidate, Job Opening, and Application.
- Added a Stage picklist to track the recruitment process: Applied, Screening, Interview, Offered, Hired, and Rejected.
- Created a Roll-Up Summary field (Applicant Count) to automatically count applications for each job opening.
- Added three candidate records and created their corresponding applications.

### Key Learning
Understood how Junction Objects establish Many-to-Many relationships in Salesforce and how Master-Detail Relationships enable Roll-Up Summary calculations.

### Practical Result
Successfully connected candidates with their respective job openings and verified that the QA Engineer position displays an Applicant Count of 2.

### Progress
Day 3 completed! Continuing to build the TalentBridge Recruitment Management Application.

## Day 4 - Rules That Protect the Data

### What I Built
- Created a validation rule on Candidate to prevent negative experience values.
- Added a validation rule on Application to prevent new applications for closed job openings.
- Created a cross-object Formula field (Meets Experience) to compare candidate experience with the minimum experience required for a job.
- Tested the rules using different candidate and job records.

### Key Learning
Learned how Salesforce Validation Rules maintain data accuracy and prevent invalid records. Also explored Cross-Object Formula fields to retrieve and compare data across related objects.

### Practical Outcome
Improved data quality in the TalentBridge recruitment system by preventing incorrect experience values and applications for closed positions.

### Progress
Day 4 completed! Continuing to build a reliable and efficient Recruitment Management Application.
