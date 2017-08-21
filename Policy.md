>_This page is still under construction and the contents are draft for discussion._

# Policy

Welcome to the policy page of this project. Good project policy improves integrity, robustness and maintainability of a project. That's why any one contribute to this project should read this page before starting off. 

[Setup](#setup)

[Repository](#repository)

[Comments](#comments)

[Documentation](#documentation)

[Test](#test)

[Debug](#debug)


## Setup

### Development Environment
Contributor are free to use their favorite editor and IDE, but we recommend Eclipse CDT for C++ part of the project and PyCharm for the Python code. There is no preference for the version of the software and it's up to the contributor to set up their IDE of choice. 

IDE related files would be removed from the repository and kept in local workspace. 

>_Add link to guideline page for IDE setup_

### Workspace
This project stores all ROS packages needed in a single repository. There is no need to pull in all packages from separate locations. 

>_Add link to guideline page for building Catkin workspace_

## Repository 
This project stores its source code and documents in GIT repository. Contributors are expected to follow **Featured Branch Workflow** while working with this repository. This ideas behind this work flow are: 
   1. Keeping an unbroken 'master' branch. 
   2. Only the owner of the master branch can make change to it. 
   3. Any one can raise a issue and any team member can be assigned with an issue. A feature branch has to be associated with an issue when being created. 
   5. Developer doesn't contribute to local 'master', instead developer owns a dedicated feature branch and changes should be committed to the feature branch. 
   6. It's up to developer's decision to 'rebase' his branch to any newer commit in the 'master' during his development, but the developer is required to 'rebase' the branch on the HEAD of 'master' before issuing an pull request. 
   7. It's the 'master' owner's responsibility to review the pull request and merge it to the 'master'.

The following gives a brief guide line of this workflow, you may find more in details at [here](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow)

   1. Clone the repository to your local hard drive
   2. Create a new feature branch or checkout a existing feature branch in your local working space. 
   3. Update the issue note to indicate the name of the associated branch. 
   4. 

## Test

## Debug
