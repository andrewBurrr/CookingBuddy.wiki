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
Contributors to this project are expected to follow their own commit strategies on their local machines; however, any pull requests and commits pushed to this repository are expected to follow the format described below:
# Testing

# Reviews

# Releases
