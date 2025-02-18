# Table of contents:

* [Definition of Ready (DoR)](#definition-of-ready-dor)

* [Definition of Done (DoD)](#definition-of-done-dod) 

* [Release notes template](https://github.com/BrandlyIO/brandly-parent-repository/wiki/Release-notes-template)

* [Onboarding checklist](#onboarding-checklist)

* [Getting Started Resources](https://github.com/BrandlyIO/brandly-parent-repository/wiki/Getting-Started-Resources)

* [Technical Decision Diagram](#technical-decision-diagram)

* [Story Estimation Rules](#story-estimation-rules)

* [From TODO to Completed process](#from-todo-to-completed-process)



## Definition of Ready (DoR)
The Definition of Ready specifies the conditions that need to be met for a feature or user story to be considered ready for development. It ensures that the team has enough information to start working on it.

### **Criteria for DoR:**

**Clear User Story/Feature Description:**

* The user story or feature description is clear, concise, and understandable.
* The feature aligns with the project goals and vision.

**Acceptance Criteria Defined:**
* Acceptance criteria are well-defined and detailed, describing what needs to be done for the feature to be considered complete.
* Edge cases and failure scenarios are considered.

**Dependencies Identified:**
* Any dependencies (external or internal) are identified and addressed (e.g., integration with other teams, libraries, or third-party services).
* If dependencies are outside the scope of the current sprint, the team is aware and prepared for them.

**Designs (UI/UX) Available:**
* If applicable, UI/UX designs are available and reviewed.
* Any wireframes, mockups, or prototypes are available for front-end implementation.

**Non-Functional Requirements Defined:**
* Performance, security, scalability, and other non-functional requirements are identified (e.g., load time, security measures like HTTPS, GDPR compliance).

**Acceptance Testing Defined:**
* The team has defined how to test the feature. Automated tests (if applicable) and manual test cases are prepared.
* The feature has clear guidelines for QA testing.

**Estimations in Place:**
* The feature has been estimated by the team (e.g., story points or hours).
* The complexity and time required for the feature are understood by the developers.

**No Major Blockers:**
* There are no known blockers (e.g., technical issues, business decisions, or resource availability) that would prevent the work from starting.

## Definition of Done (DoD)
The Definition of Done specifies the criteria that need to be met before a feature is considered complete. It ensures that the feature is ready for release, including the necessary quality checks, documentation, and compliance.

### **Criteria for DoD:**

**Code is Complete:**
* All the required code for the feature has been written and committed.
* Code follows best practices, and design patterns, and is aligned with the project's coding standards.

Code Review and Approval:
* The code has been reviewed by at least one other developer (peer review) and any required changes have been made.
* Code review comments have been addressed, and the code meets the team's quality standards.

Unit Tests and Test Coverage:
* Unit tests have been written for the feature (where applicable).
* All tests pass, and test coverage meets the agreed-upon threshold (e.g., 80% coverage).
* The code does not break existing functionality (no regressions).

Acceptance Criteria Met:
* The feature has been implemented according to the defined acceptance criteria.
* The feature works as expected, and all success and failure cases are handled.

Integration and End-to-End Tests (if applicable):
* Integration tests are written and have passed (e.g., API endpoints, database integration).
* End-to-end tests, if applicable, have been performed and the feature is working within the broader system.

Functional and Non-Functional Testing:
* Functional testing is complete, and the feature performs as expected in all tested scenarios.
* Non-functional requirements (e.g., performance, security) have been validated.

Documentation Updated:
* Code documentation (if necessary) and any relevant documentation (e.g., API documentation, user guides) have been updated.
* The feature is documented clearly for future maintenance or handoff.

UX/UI and Design Consistency:
* The feature is consistent with the design and user experience guidelines.
* UI components are correctly aligned with the overall product’s visual style (if applicable).

Deployable and No Critical Bugs:
* The feature is deployable to the staging or production environment.
* No critical bugs or unresolved issues remain.
* Any bugs found during testing have been logged and prioritized for future resolution.

Stakeholder Approval (if applicable):
* Relevant stakeholders (e.g., product owner, business analyst) have reviewed the feature and confirmed that it meets their expectations.
* The feature has passed any necessary review or user acceptance testing (UAT).

Ready for Release:
* The feature is ready for production release, and it has been deployed to a staging environment.
* The release process is documented, and the team is prepared to roll out the feature to production when needed.

## Onboarding checklist
### What you need before starting your work:
+ Access to [Jira](https://brandly.atlassian.net/jira/software/projects/BRDL/boards/1) (you need to be added to the appropriate team)
+ Access to [GitHub Organization](https://brandly.atlassian.net/jira/software/projects/BRDL/boards/1)
+ Access to [Slack](https://app.slack.com/) workspace
+ Access to recurring meetings in Google Meets

## Technical Decision Diagram

### How you should make a technical decision during development:

![image](https://github.com/user-attachments/assets/29cb901d-e5e9-491c-a980-7916adf3b081)

## Story Estimation Rules

**1 Story Point** - Less then a day

**2 Story Points** - 1 day to 3 days

**3 Story Points** - 3 days to a week

**5 Story Points** - a week to two weeks (one sprint)

**8 Story Points** - more than two weeks (needs to be broken down into smaller ones)

## From TODO to Completed process

1. Go to [Board](https://brandly.atlassian.net/jira/software/projects/BRDL/boards/1) and Choose User Story you want to work on.
2. Assign yourself to the User Story
3. Move User Story to IN PROGRESS column
4.1. If its a development task:
   - Go to the appropriate repository (brandly-be / brandly-fe)
   - Create an appropriate branch (feature/bugfix) from develop branch
   - Open your IDE (IntelliJ IDEA / Visual Studio Code)
   - Make ```git fetch``` to be able to see newly created branch
   - Make ```git checkout your-new-branch``` to switch to newly created branch
   - Writing some code
   - Adding changed/created files to local git repository for tracking - ```git add .```
   - Commiting changes to LOCAL git repository - ```git commit -m "message"```
   - Push changes from LOCAL git to REMOTE git (github) - ```git push```
   - Go to github -> Pull Requests
   - Click **New Pull Request**
   - Choose your branch as **compare** branch, and develop as **base** branch and click **Create Pull Request**
   - Fill in the description (what was done, screenshots of testing)
   - Click **Create Pull Request**
   - Request review from your team members and IVAN
   - Post a message in your team channel in Slack about your PR (pull request) with link to PR
   - In your User Story on Jira add a label **PR**
   - To a comments of your User Story add a link to PR
   - If you got a comments - check whether you need to make changes to the code or simply answer to them
   - if you need to make changes in the code - you are coding again, adding, committing and pushing to github again.
   - After that, if you fixed what was asked for in comments - say that answering to the comments and click **Resolve conversation**
   - After all fixes and addressed comments - ask for the review again (in Slack) for the same PR
   - If new comments came out - fix again
   - If no comments added in last review and PR was **Approved** by IVAN - click **Squash and Merge**
   - Make a screenshot of merged Pull Request and add it to the comment section of your User Story
   - Then go through each of the **Acceptance Criteria** of the User Story and make sure you attached to the comments evidences that proves each point
   - Only if everything proved - you can move your User Story to **Completed** column