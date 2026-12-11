
# Jenkins CI/CD Pipeline for Node.js Application

## Project Overview

This project demonstrates Continuous Integration and Continuous Deployment (CI/CD) using Jenkins and Docker.

A simple Node.js web application is integrated with a Jenkins pipeline to automate dependency installation, application testing, Docker image creation, and container deployment.

## Technologies Used

- HTML
- CSS
- JavaScript
- Node.js
- Jenkins
- Docker
- Git and GitHub

## Project Structure

```text
jenkins-ci-cd-pipeline/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── app.js
├── package.json
├── package-lock.json
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## Jenkins Pipeline Stages

The Jenkinsfile contains three main stages:

### 1. Build
- Installs Node.js application dependencies.
- Executes `npm install`.

### 2. Test
- Runs the application test script.
- Checks JavaScript syntax using `npm test`.

### 3. Deploy
- Builds a Docker image named `nodejs-demo-app`.
- Removes the previous application container.
- Creates and starts a new Docker container named `nodejs-demo-task2`.

## Docker Deployment

Docker image:

```text
nodejs-demo-app:latest
```

Container name:

```text
nodejs-demo-task2
```

Port mapping:

```text
3000:3000
```

## Access the Application

After successful deployment, access the application at:

http://localhost:3000

Jenkins Dashboard:

http://localhost:8080

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/yogendra-naik/jenkins-ci-cd-pipeline.git
```

2. Open the project directory:

```bash
cd jenkins-ci-cd-pipeline
```

3. Make sure Docker Desktop and Jenkins are running.

4. Open the Jenkins dashboard.

5. Select the `nodejs-demo-pipeline` job.

6. Click **Build Now** to execute the pipeline.

7. Check the Console Output to verify the Build, Test, and Deploy stages.

8. Access the deployed application at http://localhost:3000.

## Project Outcome

Successfully implemented a Jenkins CI/CD pipeline that retrieves source code from GitHub, installs dependencies, tests the application, builds a Docker image, and deploys the application in a running Docker container.

## Repository

GitHub: https://github.com/yogendra-naik/jenkins-ci-cd-pipeline

