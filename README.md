# Jenkins CI/CD Pipeline for CloudDesk on AWS EC2

## Project Overview

CloudDesk is a Node.js application deployed on AWS EC2 using a Jenkins CI/CD pipeline.

The objective of this project was to automate the application deployment process using Jenkins, GitHub, SSH and PM2.

The pipeline retrieves application source code from GitHub, installs dependencies, runs automated tests, performs build checks, packages the application and deploys it to an AWS EC2 instance.

Deployment is initiated manually through Jenkins using **Build Now**.

## Problem Statement

Deploying application updates manually involves several repetitive steps, including retrieving source code, installing dependencies, running tests, transferring files to a server and restarting the application.

These processes can become inconsistent and increase the possibility of deployment errors.

The goal was to build a repeatable deployment workflow that automates these tasks and prevents application updates from proceeding when automated tests fail.

## Solution

I implemented a Jenkins pipeline that:

- Retrieves application source code from GitHub.
- Installs dependencies using npm.
- Runs automated application tests.
- Performs application build checks.
- Packages the application into a compressed archive.
- Transfers the archive to an AWS EC2 instance using SCP.
- Deploys the application over SSH.
- Restarts the application using PM2.

## Architecture

Two separate AWS EC2 instances were provisioned in the same VPC.

- **Jenkins Server:** Responsible for CI/CD automation.
- **CloudDesk Server:** Hosts the Node.js application.

GitHub serves as the source-code repository. Jenkins retrieves the code, executes the pipeline stages and deploys the application to the CloudDesk server using its private IP address.

Nginx receives incoming HTTP requests on port 80 and forwards them to the Node.js application running on port 3000.

![CloudDesk Jenkins CI/CD Architecture](screenshots/01-architecture.png)

### Infrastructure

| Component | Configuration | Purpose |
|---|---|---|
| Jenkins Server | Ubuntu 24.04, t3.medium | CI/CD automation |
| CloudDesk Server | Ubuntu 24.04, t3.micro | Application hosting |

### Technology Stack

| Category | Technology |
|---|---|
| Cloud | AWS EC2 |
| Operating System | Ubuntu Server 24.04 LTS |
| CI/CD | Jenkins LTS |
| Source Control | Git and GitHub |
| Runtime | Node.js 22 |
| Package Manager | npm |
| Remote Deployment | SSH and SCP |
| Process Management | PM2 |
| Web Server | Nginx |

## Implementation

### 1. Infrastructure Provisioning

Created two EC2 instances in AWS:

- Jenkins Server for pipeline execution.
- CloudDesk Server for application hosting.

Configured the application server with Node.js, Nginx and PM2.

The application directory was created at `/var/www/clouddesk`.

**AWS EC2 instances:**

![AWS EC2 Instances](screenshots/02-ec2-instances.png)

### 2. Jenkins Configuration

Installed Jenkins LTS on Ubuntu 24.04 with Java 21.

Installed the required tools and plugins:

- Pipeline
- Git
- SSH Agent
- Node.js 22
- npm
- OpenSSH client

Created a Jenkins Pipeline job named `CloudDesk-CI-CD` and connected it to the CloudDesk GitHub repository using Pipeline script from SCM.

**Jenkins job:**

![Jenkins Dashboard](screenshots/03-jenkins-dashboard.png)

### 3. Secure Server Access

Configured Jenkins to connect to the application server using SSH.

The application's private SSH key was stored in Jenkins Credentials rather than exposed in the Jenkinsfile or GitHub repository.

Credential configuration:

| Field | Value |
|---|---|
| Kind | SSH Username with private key |
| ID | `clouddesk-ec2-key` |
| Username | `ubuntu` |
| Scope | Global |

The application security group was configured to allow SSH access from the Jenkins security group.

Both instances communicate using private IP addresses within the same VPC.

HTTP traffic on port 80 remains publicly accessible for application visitors.


### 4. CI/CD Pipeline Implementation

The pipeline is defined in a `Jenkinsfile` located in the root directory of the CloudDesk repository.

The Jenkins job uses the following configuration:

| Setting | Value |
|---|---|
| Job Name | CloudDesk-CI-CD |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Branch | `main` |
| Script Path | `Jenkinsfile` |

The pipeline contains six stages.

| Stage | Description |
|---|---|
| Checkout | Retrieves application source code from GitHub |
| Install Dependencies | Installs dependencies using `npm ci` |
| Run Tests | Executes automated tests using `npm test` |
| Build Application | Performs JavaScript syntax checks using `npm run build` |
| Package Application | Creates a compressed deployment archive |
| Deploy to EC2 | Transfers and deploys the application using SSH and SCP |

**Successful pipeline execution:**

![Successful Jenkins Pipeline](screenshots/04-pipeline-success.png)

#### Deployment Process

During the deployment stage, Jenkins:

1. Establishes an SSH connection using the stored Jenkins credential.
2. Transfers the application archive using SCP.
3. Extracts the archive into `/var/www/clouddesk`.
4. Installs production dependencies using `npm ci --omit=dev`.
5. Starts or reloads the application using PM2.
6. Saves the PM2 process list.
7. Removes the transferred deployment archive.


## Testing and Verification

The pipeline was executed successfully, and the deployed application was verified on the AWS EC2 instance.

### 1. Automated Tests

Two application tests were executed using the Node.js test runner.

| Test | Result |
|---|---|
| Health endpoint returns healthy status | Passed |
| Dashboard page is served | Passed |

**Test summary: 2 passed, 0 failed.**

![Jenkins Automated Test Results](screenshots/05-test-results.png)

### 2. Build Validation

The application build checks completed successfully.

```text
> npm run build

Build checks passed
```

### 3. Application Process Status

PM2 successfully launched the CloudDesk application and reported its status as `online`.

![PM2 Application Status](screenshots/07-pm2-status.png)

### 4. Live Application Verification

The deployed CloudDesk dashboard was accessed through the application's public IPv4 address.

![Live CloudDesk Dashboard](screenshots/08-clouddesk-dashboard.png)

The health endpoint was also accessed successfully:

`http://<APP-PUBLIC-IP>/api/health`

![CloudDesk Health Endpoint](screenshots/09-health-endpoint.png)

### 5. Subsequent Deployment Test

To verify that the pipeline could deploy application updates, the dashboard heading was changed to:

**CloudDesk Deployed with Jenkins!**

The updated code was committed and pushed to GitHub.

A new Jenkins build was manually initiated using Build Now.

The first attempt was blocked because the dashboard test still expected the previous heading. After updating the test assertion to reflect the new content, the subsequent build passed both tests and deployed the updated application successfully.

The new heading was visible on the live dashboard.

### 6. SSH Connectivity and Security Verification

During deployment testing, SSH connectivity initially failed after unrestricted public SSH access was removed.

The Jenkinsfile was updated to use the application's private IP instead of its public IP.

The subsequent deployment succeeded with SSH access restricted to the Jenkins security group.

This verified private-network communication between the two EC2 instances without exposing the application's SSH port to the internet.

## Key Outcomes

The project provided practical experience in:

- Provisioning and configuring AWS EC2 infrastructure.
- Installing and configuring Jenkins.
- Integrating Jenkins with GitHub.
- Writing a declarative Jenkins pipeline.
- Automating dependency installation and application testing.
- Performing application build checks.
- Packaging application files for deployment.
- Using SSH and SCP for remote deployment.
- Managing a Node.js application with PM2.
- Configuring Nginx as a reverse proxy.
- Implementing security-group-based SSH access.
- Troubleshooting private-network connectivity.
- Verifying successful initial and subsequent deployments.

## Future Improvements

Potential improvements to strengthen the implementation include:

- Adding automated post-deployment health checks.
- Implementing deployment rollback.
- Introducing versioned deployment directories.
- Removing redundant repository checkout.
- Configuring HTTPS and a custom domain.
- Integrating application and infrastructure monitoring.
- Implementing automated build triggering.

## Conclusion

This project provided practical experience building a Jenkins CI/CD pipeline on AWS.

It demonstrated how application code can move from GitHub through automated testing and build validation to deployment on an EC2 instance.

Beyond configuring Jenkins, the implementation involved troubleshooting SSH connectivity, configuring AWS security groups, establishing private-network communication and verifying application availability after deployment.

The result was a working Jenkins deployment pipeline for CloudDesk, with successful application deployment and verification.