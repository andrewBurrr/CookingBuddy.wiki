Welcome to the development page, feel free to look around and browse our process for producing updates.

# Assigning Tasks
Task assignments will take place during weekly meetings on Monday afternoons and will follow a typical agile development process. A mid-week review will take place in case extra help or clarification is needed. Tasks are expected to be completed by end of the day Saturday in order for reviews to be completed before the Monday meeting. Please refer to the project Administrator for further clarification.

# Completing Tasks
A task is not complete until it has met every aspect of our definition of done which is as follows:
- Code has been pulled from the most recent commit on the dev branch.
- A solution to the provided issue has been developed
- Appropriate local testing has occurred
- The solution has been committed and pushed to a new branch (with an appropriate name) on this remote repository
- A pull request has been created and 2 reviewers assigned
- Both reviewers have agreed on the proposed fix (any corrections they mention have been addressed)
- Pull request is merged into the dev branch and the original branch pushed by the developer has been removed
# Branch Structure
This project consists of four branches to aid in the development process as well as reduce the potential for errors to make it all the way up the pipeline onto the main branch. The flow of these branches is as detailed below:
- **Dev:** This branch is the primary branch that developers will be working on and resolving issues on.
- **Release:** This branch will bring in the most up-to-date commit on the dev branch weekly and will act as a testing model to validate our changes.
- **HotFix:** This branch is only to be used to follow errors that are reported by production code errors (emergency only)
- **Main:** This branch will merge in commits off of the release branch after a short period of beta testing.

# Commit Strategy
Contributors to this project are expected to follow their own commit strategies on their local machines; however, any pull requests and commits pushed to this repository are expected to follow the format described below in all uppercase letters:

YOUR INITIALS_THE BRANCH TO MERGE WITH_THE RELEVANT ISSUE NUMBER

Example: AB_DEV_13

# Testing
Testing suites of our application will cover the four common types of software testing. Since the vertical design process does not focus intensely on the particular functionality of aspects of our system until later in the development life cycle, as well as time constraints, unit tests will only be written on specific cases where errors are expected or developmental issues are occurring.

**White Box Testing**
Is a thorough analysis of the system to be performed by the developer of said feature to be completed and notes provided in the comments of the issue when marked for review.

**Smoke Testing**
Is a surface-level verification of application stability to make sure that an incumbent change did not compromise any part of the application. This should be incorporated as part of the developer's local testing and repeated by the review team.

**Black Box Testing**
Is an analysis of the given feature by a "blind" tester who has no specific knowledge of the implementation details for a given issue. The tester will read through the given issue and perform the described task. These tests will be conducted by the review team.

**Regression Testing**
Regression tests will be conducted by the review team for particular problems found in the previous testing models. A test plan will be composed as a new issue, and documentation of specific steps done along with the specific commit tested and perceived errors will be provided in the issue comments.

# Reviews
The review team will assess pull requests in order to validate no code with breaking changes makes it onto the production branches. They will communicate with the developer to ensure that appropriate testing has been performed and perform their own tests to validate the state of the application. A summary test of the application as a whole will be conducted by the review team prior to each release.

# Releases
Releases will be approved by the project administrator upon successful review of the application bi-weekly.
