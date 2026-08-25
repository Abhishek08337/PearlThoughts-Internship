# Task 1 - Gitea Local Setup & Understanding

## 📌 Task Overview

This task was assigned as part of my internship at **PearlThoughts**.

The objective of this task was to clone the Gitea project, understand its repository structure and documentation, configure the required dependencies, run Gitea locally without Docker, verify that it works correctly, and push the work to my own GitHub repository.

## 🎯 Objectives

The following objectives were completed as part of this task:

1. Clone the Gitea project repository.
2. Understand the project documentation and basic repository structure.
3. Set up the required dependencies and environment.
4. Run Gitea locally without Docker.
5. Verify that the application is running correctly.
6. Push the work to my GitHub repository.
7. Create a Pull Request.
8. Record a Loom video explaining the work and learnings.

---

# 📖 About Gitea

Gitea is a lightweight, self-hosted Git service that provides functionality similar to platforms such as GitHub and GitLab.

It allows users and organizations to host Git repositories, manage source code, create issues, review changes through pull requests, and collaborate on software projects.

For this task, I worked with the Gitea source code and configured it to run locally without using Docker.

---

# 🛠️ Technologies Used

* Linux
* Ubuntu / WSL
* Git
* GitHub
* Gitea
* Go
* Database
* Bash
* SQLite 

---

# 📋 Prerequisites

Before setting up Gitea, the required development tools and dependencies need to be installed.

The environment used for this task was:

| Component        | Environment     |
| ---------------- | --------------- |
| Operating System | Ubuntu on WSL   |
| Version Control  | Git             |
| Application      | Gitea           |
| Runtime          | Go              |
| Database         | SQlite        |

---

# 📥 1. Clone the Gitea Repository

First, I cloned the Gitea repository to my local system.

```bash
git clone <https://github.com/go-gitea/gitea.git>
```

Then I moved into the project directory:

```bash
cd gitea
```

To verify the repository:

```bash
git status
```

---

# 📂 2. Understanding the Repository Structure

After cloning the repository, I explored the project structure to understand how the Gitea source code is organized.

Some important directories/files include:

```text
gitea/
├── cmd/
├── models/
├── modules/
├── routers/
├── services/
├── templates/
├── web/
├── tests/
├── scripts/
├── Dockerfile
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

### Important Directories

#### `cmd/`

Contains the command-line entry points used to build and run Gitea.

#### `models/`

Contains code related to the application's data models and database interactions.

#### `modules/`

Contains reusable internal modules used by different parts of the application.

#### `routers/`

Contains routing and HTTP request handling logic.

#### `services/`

Contains application-level services and business logic.

#### `templates/`

Contains templates used to generate the application's web interface.

#### `web/`

Contains frontend-related resources.

#### `tests/`

Contains tests used to verify application functionality.

#### `go.mod`

Defines the Go module and its dependencies.

#### `go.sum`

Contains checksums for Go dependencies.

#### `Makefile`

Contains predefined commands used for building, testing, and managing the project.

---


# ⚙️ 3. Setting Up the Environment

Before building and running Gitea locally, I installed and configured the required development tools and dependencies.

## 🔧 Required Tools

The following tools were installed and configured:

| Tool     | Purpose                                               |
| -------- | ----------------------------------------------------- |
| Git      | Clone the repository and manage source code           |
| Git LFS  | Manage large files stored in the repository           |
| Go       | Build and run the Gitea backend                       |
| Node.js  | Required for frontend development and build processes |
| pnpm     | Package manager used for Node.js dependencies         |
| Make     | Used to run predefined project commands               |
| Database | Stores Gitea application data                         |


## Verify the Environment

After installing the required tools, I verified that they were available in the system:

```bash
git --version
git lfs version
go version
node --version
pnpm --version
make --version
```

All required tools were successfully installed and available in the development environment.


# 🗄️ 4. Database Configuration

Gitea requires a database to store application data.

For this setup, I configured:

**Database:** [SQLite]

The database configuration was provided during the Gitea setup process.

The important database settings include:

* Database Type
* Database Host
* Database Port
* Database Name
* Database User
* Database Password

---

# 🚀 5. Running Gitea Without Docker

For this task, Gitea was run directly on the local system without using Docker.

The application was started using the appropriate development/build command.

```bash
<./gitea web>
```

After starting the application, Gitea was accessible through the local web interface.

```text
http://localhost:<3000>
```

---

# ✅ 6. Verification

After starting Gitea, I verified that the application was working correctly.

The following checks were performed:

* Gitea process started successfully.
* No critical errors were present in the application logs.
* The web interface was accessible.
* The Gitea installation/setup page was accessible.
* Database connectivity was verified.
* A user account could be configured.
* The application responded successfully through the browser.

### Verification Result

**Status:** ✅ Gitea successfully running locally without Docker.

---

# 🐛 7. Issues Faced and Solutions

During the setup, I encountered some issues while configuring the environment and database.

## Issue 1 — Database Configuration Error

### Error

```text
The database settings are invalid
```

### Cause

The database configuration was not correctly configured for the Gitea installation.

### Solution

I checked the database settings and corrected the required configuration such as:

* Database type
* Host
* Port
* Database name
* Username
* Password

After correcting the configuration, I restarted the setup process.

---

## Issue 2 — Gitea Not Running as Administrator

### Problem

Gitea did not run correctly when I tried to start it directly as an administrator/root user.

### Cause

Gitea is designed to run under a dedicated non-root user rather than directly as the `root` user.

Running the application as an administrator/root user can cause permission and ownership issues with files, directories, repositories, logs, and other resources used by Gitea.

### Solution

I checked the user under which Gitea was being executed:

```bash
whoami
```

I then made sure that the Gitea files and directories were owned by the appropriate non-root user:

```bash
sudo chown -R <username>:<username> /path/to/gitea
```

After correcting the ownership and running Gitea under the appropriate user, the application started successfully.

### Learning

I learned that applications such as Gitea should generally be run using an appropriate non-root user instead of directly using the administrator/root account.

This also helped me understand the importance of Linux file ownership, permissions, and user management when setting up applications.


# 📝 8. Logs

During troubleshooting, application logs were checked to identify errors and understand what was happening during the Gitea startup process.

Logs are useful for:

* Finding configuration errors
* Identifying database problems
* Troubleshooting startup failures
* Checking application activity
* Debugging unexpected behavior

The location and method used to obtain the Gitea logs were documented during the setup.

---

# 📤 9. Push Work to GitHub

After completing the task, I pushed my work to my own GitHub repository.

First, I checked the repository status:

```bash
git status
```

Then I added the required files:

```bash
git add .
```

Created a commit:

```bash
git commit -m "Complete Gitea Task 1 setup"
```

Added my GitHub repository as the remote:

```bash
git remote add origin <https://github.com/Abhishek08337/PearlThoughts-Internship.git>
```

Pushed the changes:

```bash
git push -u origin <main>
```

---

# 🔀 10. Pull Request

After pushing the changes to GitHub, I created a Pull Request for the completed task.

**Pull Request:** []

The Pull Request contains the work completed during Task 1.

---

# 🎥 11. Loom Video

A short Loom video was recorded explaining:

* What I understood about the Gitea project.
* The basic repository structure.
* The steps followed to run Gitea locally.
* Issues/errors encountered during setup.
* How the issues were resolved.
* What I learned from the task.

**Loom Video:** []

---



# 🎯 Conclusion

Task 1 gave me practical experience working with a real open-source project.

I learned how to move from project documentation to a working local environment, troubleshoot configuration and permission issues, verify the application, and document and share my work through GitHub.

The task also helped me understand the importance of reading documentation, checking logs, and systematically troubleshooting errors instead of relying only on trial and error.

---

## 👨‍💻 Author

**[Abhi Kadam]**

Intern — PearlThoughts

---

## 📅 Task Information

| Item        | Details                    |
| ----------- | -------------------------- |
| Company     | PearlThoughts              |
| Task        | Task 1 — Gitea Local Setup |
| Environment | Ubuntu / WSL               |
| Docker      | Not Used                   |
| Status      | Completed                  |
