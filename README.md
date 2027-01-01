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

# Day 5 – Salesforce Security & Access Management
## Overview

On Day 5 of my Salesforce Admin Challenge, I learned and implemented Salesforce Security & Access Management using Profiles, Permission Sets, and Field-Level Security (FLS).
The main objective was to provide different levels of access to Hiring Managers and Recruiters in a Hiring Management application.

## 1. Create a Hiring Manager User

Created a new Salesforce user with the following configuration:
- User Name: Hiring Manager
- User License: Salesforce
- Profile: Standard User
This user was created to test different access levels.

## 2. Configure Field-Level Security (FLS)

Configured Field-Level Security for the Stage field on the Application object.
For the Standard User profile:
- Visible: Enabled
- Read-Only: Enabled

**Result:** Hiring Managers can view the Application Stage but cannot edit it through Field-Level Security.

## 3. Create Permission Set – TB Hiring Manager

Created a Permission Set named `TB Hiring Manager`.
Configured the following permissions:

**Job Opening**
- Read: Enabled

**Candidate**
- Read: Enabled

**Application**
- Read: Enabled
Assigned the Permission Set to the Hiring Manager user.

**Expected Result:**
The Hiring Manager can view Job Opening, Candidate, and Application records but cannot edit the Application Stage field.

## 4. Create Permission Set – TB Recruiter

Created another Permission Set named `TB Recruiter`.
Configured the following permissions:

**Job Opening**
- Read: Enabled
- Create: Enabled
- Edit: Enabled

**Candidate**
- Read: Enabled
- Create: Enabled
- Edit: Enabled

**Application**
- Read: Enabled
- Create: Enabled
- Edit: Enabled

## 5. Configure Field Permissions for Recruiter

Updated Field-Level Permissions for the Application object's Stage field.
- Read Access: Enabled
- Edit Access: Enabled
This allows Recruiters to edit the Application Stage, provided other access restrictions also permit it.

## 6. Permission Set Assignment

Practiced assigning and removing Permission Sets from users.
- Assigned `TB Hiring Manager` to the Hiring Manager user.
- Assigned `TB Recruiter` temporarily for testing.
- Removed `TB Recruiter` after testing to restore the original Hiring Manager access.

## Key Concepts Learned

- Salesforce User Management
- Profiles and Permission Sets
- Object-Level Security
- Field-Level Security (FLS)
- Permission Set Assignment
- Role-Based Access Control

## Conclusion

Day 5 helped me understand how Salesforce controls user access through Profiles, Permission Sets, and Field-Level Security.
I also learned how multiple Permission Sets can provide additional permissions to users without changing their existing Profile.

**Learning:** Profiles provide baseline access, while Permission Sets extend user permissions when additional access is required.

# Day 6 – Interview Reminder Automation Using Record-Triggered Flow
## Objective
Create an automated interview reminder task whenever an Application record moves to the Interview stage.

## Concepts Learned
### 1. Record-Triggered Flow
- Learned how to create a Record-Triggered Flow.
- Configured the flow on the Application object.
- Set the trigger to run when a record is created or updated.
- Added a condition to check whether the Application Stage is Interview.

### 2. Create Records Element
Used the Create Records element to automatically create a Task.
Configured the following Task fields:
- Subject: Schedule interview
- Related To ID: Application Record ID
- Priority: High
- Assigned To ID: Job Opening Owner ID
- Due Date: Two days from today

### 3. Formula Resource
Created a Date Formula Resource to calculate the Task due date dynamically.
Formula:
```text
TODAY() + 2
```

### 4. Entry Condition and Execution
Configured the flow to run only when a record is updated to meet the condition requirements.
This prevents the flow from creating duplicate tasks when an Application is saved again without changing its stage.

## Testing
1. Updated an Application record's Stage to Interview.
2. Verified that a High-priority Task was automatically created.
3. Checked the assigned user and due date.
4. Saved the same record again without changing its stage.
5. Verified that another task was not created.

## Key Learnings
- How Record-Triggered Flows automate business processes.
- How to create related Task records automatically.
- How to use `$Record` to access triggering record information.
- How to use Formula Resources for dynamic dates.
- How to prevent unnecessary duplicate task creation using entry conditions.

## Conclusion
Successfully learned how to automate interview scheduling reminders using Salesforce Record-Triggered Flow. This automation helps recruiters track interview activities and reduces manual work.

# Day 7 – Apex DML & Partial Success Handling

Today, I practiced bulk data insertion in Salesforce using Apex DML and learned how to handle validation errors without losing valid records.

## What I Practiced
- **Bulk Insert:** Created multiple Candidate records using Apex.
- **Validation Rules:** Tested how Salesforce prevents records with invalid experience values.
- **All-or-None:** Understood why a normal `insert` operation fails completely if even one record contains invalid data.
- **Partial Success:** Used `Database.insert(people, false)` to insert valid records while identifying failed records using `Database.SaveResult`.
- **Related Records:** Created Application records for successfully inserted candidates.

## Practical Results
- Rahul Verma and Anita Das were inserted successfully.
- Kiran Kumar's record failed because his experience was negative.
- Successfully created 2 Application records for the valid candidates.
- Added Kiran manually with the corrected experience of 1 year.

## Key Learning
Learned the difference between standard Apex DML operations and partial-success DML operations, along with practical error handling using `Database.SaveResult`.

**Day 7 Completed!** 🚀

# Day 8 – Duplicate Candidate Detection

## Overview
Today, I practiced identifying duplicate Candidate records in Salesforce using Apex. The main focus was email normalization and grouping records to detect duplicates, even when email addresses have different letter cases.

## What I Practiced
- Created an Apex class `CandidateDuplicates`.
- Used `Map<String, List<Candidate__c>>` to group candidates by email.
- Used `trim()` and `toLowerCase()` to normalize email addresses.
- Used `Set<String>` to identify duplicate email addresses.
- Executed the Apex class using Execute Anonymous.

## Practical Result
Successfully identified duplicate email addresses for Priya Sharma and Priya S, even though their email addresses had different letter cases.

Deleted the temporary duplicate record after testing.

## Key Learning
Learned how to use Apex Collections (Map, List, and Set) and string methods to identify duplicate records efficiently.

**Day 8 Completed!** 🚀
#Salesforce #Apex #SalesforceDeveloper #PermiesIntelliSF30

# Day 09 – SOQL Relationship Queries

**PermiesIntelli Salesforce 30-Day Challenge**

### What I Learned
- Child-to-Parent and Parent-to-Child SOQL relationships.
- Retrieving related records using `__r` and subqueries.
- Using `COUNT()` and `GROUP BY` for record aggregation.
- Working with Apex `AggregateResult`.
- Using Bind Variables in SOQL queries.

### Hands-on Practice
- Retrieved related Candidate, Job Opening, and Client records.
- Fetched Applications associated with Job Openings.
- Counted Applications by Stage using Aggregate SOQL.
- Queried Candidates based on minimum experience using Bind Variables.

### Practical Result
- Successfully executed SOQL relationship queries.
- Application count: Applied – 5

### Key Takeaway
Learned how to retrieve related Salesforce records and perform data analysis using SOQL and Apex.

**Status:** Completed ✅

**Next:** Day 10 – PermiesIntelli Salesforce Challenge

#PermiesIntelliSF30 #Salesforce #SOQL #Apex

# Day 10 – Upsert & DML Operations

**PermiesIntelli Salesforce 30-Day Challenge**

### What I Learned
- Configuring External ID fields in Salesforce.
- Using Upsert to insert or update records.
- Performing Update, Delete, and Undelete operations using Apex.
- Handling duplicate External ID scenarios.

### Hands-on Practice
- Configured Candidate Email as an External ID.
- Upserted Candidate records using Email as the matching field.
- Updated Application stages using Apex.
- Deleted and restored Candidate records.
- Explored duplicate matching errors during Upsert.

### Key Takeaways
- Understanding External IDs and record matching.
- Difference between Insert, Update, and Upsert.
- Working with Salesforce DML operations.
- Restoring deleted records using Undelete.
- Managing duplicate records.

### Day 10 Status
**Completed** – Practiced Upsert and DML operations using Salesforce Apex.
**Next:** Day 11 – Continuing the Salesforce 30-Day Challenge.
#PermiesIntelliSF30 #Salesforce #Apex #DML #Upsert

# Day 11 – Hitting the Limits | Salesforce 30-Day Challenge

## Objective
Today, I learned about Salesforce Governor Limits and Bulkification. The goal was to understand why Apex code that works for a few records can fail when processing a large number of records.

## 1. Load 150 Candidates
- Created 1 Job Opening.
- Inserted 150 Candidate records using a List.
- Created 150 Application records.
- Used only 3 DML statements to insert 301 records.
- Avoided SOQL queries and DML statements inside loops.

## 2. Understanding the Problem – SOQL Inside a Loop
Tested code written by a previous developer:
- Queried all Application records.
- Queried each related Candidate separately inside the loop.
- Encountered the error:
`System.LimitException: Too many SOQL queries: 101`

**Why did this happen?**
The SOQL query inside the loop executed repeatedly for every Application record. This exceeded the synchronous Apex SOQL query limit of 100.

## 3. Fixed the Code – Relationship Query
Rewrote the code using a relationship query:
```apex
for (Application__c a : [
    SELECT Id, Candidate__r.Total_Experience__c
    FROM Application__c
]) {
    System.debug(a.Candidate__r.Total_Experience__c);
}
```

**Result:**
- Retrieved related Candidate fields directly.
- Avoided SOQL queries inside the loop.
- Used one main SOQL query instead of querying each Candidate separately.

## 4. Bonus Challenge – Set and Map
Rewrote the same logic using `Set<Id>` and `Map<Id, Candidate__c>`.

**What I learned:**
- `Set<Id>` stores unique Candidate IDs.
- `Map<Id, Candidate__c>` stores Candidate records using their IDs as keys.
- `Map.get()` helps retrieve records using their IDs.
- This approach is useful when records need to be fetched separately and reused in different parts of the logic.

## Key Learnings
1. Never write SOQL queries inside loops.
2. Avoid DML statements inside loops.
3. Use relationship queries to fetch related records.
4. Use Sets to collect unique IDs.
5. Use Maps for efficient record access.
6. Always consider Governor Limits while writing Apex code.

## Day 11 Summary

Today, I understood how Bulkification helps Apex handle multiple records efficiently. I also learned two approaches to avoid SOQL queries inside loops: relationship queries and Set + Map.

**Next:** Day 12 – Continuing my Salesforce learning journey.
#PermiesIntelliSF30 #Salesforce #Apex #Bulkification #GovernorLimits

# Day 12/30 – Your First Apex Trigger

**PermiesIntelli Salesforce 30-Day Challenge**

## Today's Learning
Today, I learned how to use Apex Triggers and Handler Classes in Salesforce to implement business logic that cannot be handled easily using validation rules alone.
The main goal was to prevent duplicate job applications and automatically close a job opening when a candidate gets hired.

## Client Requirements

1. A candidate should not be able to apply twice for the same job.
2. When an application Stage changes to Hired, the related Job Opening should automatically become Closed.

## What I Built

### 1. ApplicationTriggerHandler Class
Created an Apex Handler Class named `ApplicationTriggerHandler` to keep business logic separate from the trigger.
It contains two methods:

**blockDuplicates()**
- Collects Candidate IDs using a Set.
- Checks existing applications using SOQL.
- Creates a unique combination of Candidate ID and Job Opening ID.
- Uses `addError()` to prevent duplicate applications.
- Also catches duplicate records within the same batch.

**closeFilledJobs()**
- Checks whether an Application Stage has changed to Hired.
- Uses `Trigger.oldMap` to compare old and new values.
- Collects related Job Opening IDs.
- Automatically updates their Status to Closed.

### 2. ApplicationTrigger

Created an Apex Trigger named `ApplicationTrigger` on the `Application__c` object.

Trigger events used:
- `before insert` – To prevent duplicate applications.
- `after update` – To close the related job when an application becomes Hired.
  
## Bonus Challenge
**Q1. Why does the trigger only call the handler?**
To keep the trigger simple and maintain business logic separately in a reusable handler class.

**Q2. Why does closeFilledJobs compare with oldMap?**
To identify when the Stage newly changes to Hired instead of executing the logic on every update.

## Key Learning
Today I understood why keeping business logic inside a separate handler class makes Apex Triggers cleaner, reusable, and easier to maintain.
I also learned the importance of bulkification when working with multiple records in Salesforce.

## Next Step

Day 13 – Continuing my Salesforce 30-Day Challenge with PermiesIntelli.

---

**#PermiesIntelliSF30 #Salesforce #ApexTrigger #ApexProgramming #SalesforceDeveloper**

# Day 13 – Prove It Works: Test Classes

## Today's Learning
Today, I learned how to write Apex Test Classes to test my Application Trigger and verify that it works correctly.

### Tasks Completed
- Created `ApplicationTriggerTest` Apex test class.
- Tested duplicate application prevention for the same Job Opening and Candidate.
- Tested the hiring rule to verify that the Job Opening status changes to Closed when an application reaches Hired.
- Tested bulk processing by inserting 200 applications at once.
- Used `Test.startTest()` and `Test.stopTest()` to execute test scenarios.

### Challenge Faced
Initially, the `hiringClosesTheJob()` test failed because of an issue with updating fields on the Application record.
**Solution:** Updated a fresh Application record using only its Id and Stage field.

### Bonus Challenge
- Changed the hiring condition from `Hired` to `Offered` intentionally.
- Ran the test class and observed that `hiringClosesTheJob()` failed.
- Restored the original `Hired` condition.
This helped me understand how test classes catch unexpected changes in business logic.

### Key Learnings
- Writing Apex Test Classes.
- Using `@IsTest` and `@TestSetup`.
- Testing positive and negative scenarios.
- Bulk testing with 200 records.
- Understanding Apex Code Coverage.

### Test Results
- Duplicate Application Test – Passed
- Hiring Closes the Job Test – Passed
- 200 Applications Bulk Test – Passed

**Final Result: 3/3 Tests Passed** ✅

### Next Step
Day 14 – Continuing my Salesforce 30-Day Challenge.
#PermiesIntelliSF30 #Salesforce #ApexTesting

## Day 14 – Break-Fix Lab: The Bulk Hire
### What I Learned
- Reproduced a governor limit error while hiring 150 applications at once.
- Identified SOQL queries and DML statements inside a loop.
- Fixed the issue using bulkified Apex logic with Set and List.
- Updated multiple Job records using a single DML statement.
- Added a test method `hiring150AtOnceClosesTheJob` to verify bulk hiring of 150 applications.

### Problem Faced
The hiring logic worked for a single application but failed during bulk processing because SOQL and DML operations were inside the loop.

### How I Fixed It
Collected Job IDs using a Set, removed SOQL and DML from loops, and updated all related Jobs together.

### Bonus Challenge
Created a 3-line incident report covering the failure, root cause, and prevention through bulk testing.

### Key Learning
Apex code should always be bulkified to handle multiple records efficiently and stay within Salesforce governor limits.

**Status:** Completed ✅

# Day 15 – Each Client Sees Only Its Own Jobs
## Objective
Implement record-level security in Salesforce so that each client's Hiring Manager can access only their own Job Openings using Apex Sharing.

## What I Implemented
1. **Organization-Wide Defaults (OWD)**
   - Changed Job Opening internal access to Private.
   - Application remains Controlled by Parent.
2. **Apex Sharing Reason**
   - Created a custom Apex Sharing Reason: `Hiring_Manager`.
   - This helps maintain sharing access even when the record owner changes.
3. **Account Configuration**
   - Created a `Hiring_Manager__c` lookup field on Account.
   - Related it to the User object.
   - Assigned a Hiring Manager to Nimbus Software.
   - Left Orbit Fintech's Hiring Manager field blank.
4. **Apex Sharing Class**
   - Created the `JobSharing` Apex class.
   - Retrieved client Account records and their assigned Hiring Managers.
   - Created `Job_Opening__Share` records.
   - Granted Read access using the custom Apex Sharing Reason.

## Apex Execution

Executed the following code using Developer Console → Execute Anonymous:

```java
JobSharing.shareWithHiringManagers([
    SELECT Id, Client__c
    FROM Job_Opening__c
]);
```

## Verification
Used SOQL and `System.debug()` to verify the sharing records.

```sql
SELECT Id, ParentId, UserOrGroupId,
       AccessLevel, RowCause
FROM Job_Opening__Share
WHERE RowCause = 'Hiring_Manager__c'
```
Expected behavior:
- Nimbus Software's Hiring Manager receives Read access to Nimbus Job Openings.
- Orbit Fintech's jobs are not shared with Nimbus's Hiring Manager because no Hiring Manager is assigned to Orbit.
  
## Key Learnings
- Understanding Salesforce Organization-Wide Defaults.
- Implementing Apex Managed Sharing.
- Working with custom Apex Sharing Reasons.
- Using `__Share` objects to control record access.
- Understanding `with sharing` and `without sharing`.
- Verifying Apex execution using SOQL and debug logs.

## Challenge
PermiesIntelli Salesforce 30-Day Challenge
**Next:** Day 16 🚀

# Day 16/30 — When Things Go Wrong

## Overview
Today, I implemented Error Handling and Logging in Apex to handle failures gracefully and store technical error details for debugging.

## What I Built

- Created a custom **Error Log** object (`Error_Log__c`).
- Added Source, Severity, and Message fields.
- Created a custom `ApplicationException` class.
- Developed a reusable `Logger` class to save exception messages and stack traces.
- Created `StageService` to validate application stages and handle failed updates.

## Testing
**1. Invalid Stage**

Passed `Interviewing` instead of a valid stage.

Expected message:
`Unknown stage: Interviewing`

**2. Failed Update**
- Deleted a Load Test Application record.
- Tried updating the deleted record using `StageService.moveAll()`.
- The DML operation failed.
- The exception was caught and logged.
- The method returned `0`.

**Result:** A new Error Log record was created successfully.
## Challenge
PermiesIntelli Salesforce 30-Day Challenge

**Next:** Day 17/30 🚀

## Day 17 – Settings the Client Can Change

### Objective
Implement configurable business rules using Custom Metadata Types instead of hardcoding values in Apex.

### What I Built
- Created a Custom Metadata Type: `Recruiting_Setting__mdt`.
- Added two fields: `Max_Active_Applications__c` and `Stale_After_Days__c`.
- Created a Default configuration record with values 1 and 14.
- Developed the `RecruitingSettings` Apex class to read settings safely.
- Updated `ApplicationTriggerHandler` to restrict active applications based on the configured limit.
- Integrated the new method into the existing `ApplicationTrigger`.

### Testing
- Created an Admin Consultant job opening for Orbit Fintech.
- Tested Arjun's application with the maximum limit set to 1.
- Verified that the application was blocked because Arjun already had an active application.
- Explored changing the limit to 2 without modifying Apex code.

### Bonus Challenge
Compared Custom Metadata with Custom Settings and Apex constants.

**Learning:** Custom Metadata records can be deployed along with application metadata from a test org to production, making configuration management easier.

### Next
Day 18 – Continuing the Salesforce 30-Day Challenge.
**Challenge:** PermiesIntelli
#PermiesIntelliSF30 #Salesforce #Apex #CustomMetadata

# Day 18 – Queueable Apex: Candidate Profile Scoring

## Overview
Today, I implemented Queueable Apex to calculate candidate profile scores in the background. This helps recruiters identify candidates with more complete profiles.

## What I Built
- Created a **Profile Score** field on Candidate.
- Developed `CandidateScoringJob` using Queueable Apex.
- Calculated scores based on Email, Phone, Experience, and Applications.
- Used `System.enqueueJob()` to execute scoring asynchronously.
- Created `CandidateTrigger` to automatically enqueue the job when a new candidate is inserted.
- Created `CandidateScoringJobTest` to verify the scoring logic.

## Key Learnings
- Understanding Queueable Apex and asynchronous processing.
- Using `System.enqueueJob()` to run background jobs.
- Understanding the difference between `after insert` and `after update`.
- Testing asynchronous Apex using `Test.startTest()` and `Test.stopTest()`.

## Challenge
Implemented automatic candidate scoring without making recruiters wait for the scoring process to finish.
## Next
Day 19 – Continuing the Salesforce 30-Day TalentBridge Challenge.
**Challenge:** @PermiesIntelli
#PermiesIntelliSF30 #Salesforce #SalesforceDeveloper #Apex #QueueableApex #LearningSalesforce

## Day 19 – The Night Shift 🌙
**PermiesIntelli Salesforce 30-Day Challenge**

### Objective
Automatically identify and flag Applications that have not been updated for a configured number of days using Batch Apex and Scheduled Apex.

### What I Built
- Created a custom checkbox field `Is_Stale__c` on the Application object.
- Developed `StaleApplicationBatch` implementing `Database.Batchable<Application__c>` and `Schedulable`.
- Used `LastModifiedDate` to identify stale applications.
- Excluded Hired and Rejected applications from processing.
- Updated stale application records using Batch Apex with a batch size of 200.
- Scheduled the batch to run automatically every night at 2 AM.

### Testing
- Temporarily changed `Stale_After_Days__c` to 0 for testing.
- Executed the batch manually using `Database.executeBatch()`.
- Verified batch execution through Setup → Apex Jobs.
- Checked that eligible Applications were marked as stale.
- Restored `Stale_After_Days__c` to 14.
- Scheduled the nightly job using `System.schedule()`.
- 
### Key Learnings
- Understanding Batch Apex and its three lifecycle methods: `start()`, `execute()` and `finish()`.
- Using Scheduled Apex to automate batch execution.
- Processing large volumes of records efficiently.
- Working with Cron Expressions.
- Using Custom Metadata to manage configurable business settings.

**Next:** Day 20 – Continuing the Salesforce 30-Day Challenge 🚀
**Challenge:** @PermiesIntelli
#PermiesIntelliSF30 #Salesforce #BatchApex #ScheduledApex #SalesforceDeveloper
