# Group 2 - GitHub Actions and Project Management

## About This Project

This repository contains our work for the GitHub Actions and Project Management assignment. Throughout this assignment, we explored how GitHub can help us automate common development tasks and organize work more effectively as a team.

## 1. GitHub Actions

We used GitHub Actions to create two workflows, each serving a different purpose.

### 1.1 CI Pipeline

**File:** `.github/workflows/main.yml`

We created a CI pipeline that runs whenever changes are pushed to the repository or a pull request is opened. It checks out the repository, runs a simple command, generates a report file, and uploads that file as an artifact.

This helped us understand how GitHub Actions can automatically perform tasks whenever changes are made to a project.

### 1.2 Scheduled Automated Report

**File:** `.github/workflows/automated-report.yml`

We also created a workflow that generates a report about the repository and uploads it as an artifact.

It is scheduled to run every Sunday at 04:00 UTC. We included a manual trigger as well, which allowed us to test the workflow without waiting for the scheduled run.

The generated report contains information about the repository, branch and latest commit.

## 2. GitHub Project Management

To organize our work, we created a GitHub Project board to keep track of the issues and see how far we had progressed.

### 2.1 Project Board

The board includes the following statuses:

- To Do
- Ready
- In Progress
- In Review
- Done

### 2.2 Issue Management

We created five issues covering different parts of the assignment, added appropriate labels and assigned them to ourselves. We then added the issues to the project board and updated their statuses as the work progressed.

### 2.3 Project Automation

We also configured automation to move assigned issues to In Progress and closed issues to Done. This helped keep the board up to date without having to make every status change manually.

## 3. Pull Request and Issue Linking

### 3.1 CI Notification Updates

As part of the assignment, we created Pull Request #6 to add success and failure notification steps to our CI workflow.

### 3.2 Linking the Pull Request to an Issue

We linked the pull request to Issue #4 using the `Closes #4` keyword. After reviewing and merging the pull request, GitHub automatically closed the issue and moved it to Done on our project board.

This gave us practical experience with how issues, pull requests and project boards can work together.

## 4. Project Links

- **GitHub Repository:** [Group 2 GitHub Repository](https://github.com/destiedu2-crypto/group-2-Github-assignment-)
- **GitHub Project Board:** [Group 2 Project Board](https://github.com/users/destiedu2-crypto/projects/1)

## Conclusion

Through this assignment, we gained practical experience with GitHub Actions and GitHub Projects. We learned how to automate repetitive tasks, generate reports, manage issues and track progress. More importantly, we saw how these features can make a development workflow more organized and easier to manage.
