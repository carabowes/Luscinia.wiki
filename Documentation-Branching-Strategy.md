**Overview**

- Feature Branching is a Git workflow strategy that involves creating new features on isolated branches before being merged into the main development branch. This approach keeps the main branch stable while enabling parallel development.

**Branching Model**

Main Branch (main) - represents stable build ready code, only receives tested and approved changes.

Development Branch (feature) - An integration branch for testing before merging into main

Feature Branches (feature-name) - created from feature, named descriptively and only exists for duration of feature development

**Workflow**

1. Create a feature branch

`git checkout feature` <br>
`git pull` <br>
`git checkout -b feature-name` <br>

2. Develop and Commit Changes

Make changes on feature-name branch, regularly committing changes with informative commit messages. Ensure tests and linters pass in the CI pipeline.

3. Code Review and Merging

When feature is completed, create a merge request into feature ensuring CI pipeline passes. Wait for team members to review merge. After successful merge, delete feature-name branch
 


 
 