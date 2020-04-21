This is the companion document to my submission for automating the deployment of the 1upHealth demo app. In order to showcase some of the automation in a platform-agnostic manner, I've added a `scripts` folder in the repo with Bash wrapper scripts for Docker and Azure CLI tasks (these wrapper scripts would normally be built-in parameters and task runners on a CI/CD tool).

This document also assumes you are working on MacOS with Homebrew.

## Prerequisites
- Azure CLI: (`brew install azure-cli`)
- Docker: (`brew cask install docker`)

## Workflow
### Setup
The first step is to create the Azure resource group, container registry, and service principal for hosting our Docker images remotely. Modify the environment variable declarations at the top of `./scripts/setup-acr.sh`, and run it.

### Develop + Build
Once any local changes are made to source code or package.json, run `./scripts/docker-build`. This will create a Docker image and push it to the repo. Environment variables are declared here as placeholders, there is no storage of the client secret in this image.

### Run locally ("dev")
To run your image as a container on your local Docker instance for testing/debugging, run `./scripts/docker-run.sh`. This uses Docker Compose to pull the newly built image and run the server's process with PM2, and injects your host/local client ID and secret environment variables into the container.

### Deploy ("prod")
Lastly, run `./scripts/docker-deploy.sh` to create an Azure Container group and push the image to the cloud. The base URL will be towards the end of the response JSON, under `ipAddress.fqdn`. Use this URL + port to access the web app.

Example: [http://1upwebapp.eastus2.azurecontainer.io:3000/login](http://1upwebapp.eastus2.azurecontainer.io:3000/login)

## CI/CD
### CI
For a CI pipeline platform (CircleCI, Codeship, Jenkins, Azure DevOps Pipelines, etc.), have the agent run the `./docker-build.sh` script. This does "compilation" and building, and generates an artifact in the form of tagged Docker image.

Note: Prior to this fork, CircleCI was used for centralized linting and testing of source code. For the purpose of this demo these tasks have been incorporated into the Docker image build process (specfically, within `./Dockerfile`).

### CD
For a CD platform (Octopus Deploy, Azure DevOps (Release) Pipelines, etc.), have the agent run the `./docker-deploy.sh` script. This deploys the Docker image as a container on Azure.

Note: In a CD platform, some of the information within `./docker-compose.yml` will be of interest, such as which ports to expose, and which environment variables to set within the container.

***

## Retrospective / Other thoughts
My initial objective with this exercise was getting the demo app as-is running in AWS Lambda through Serverless. While I made some progress in getting the CLI deploy command working, I was concerned I wouldn't have anything substantial done in time due to hitting Lambda's 250MB size limit. As a possibility, I considered either refactoring or rewriting some of the apps routes to replicate the boilerplate `handler.js`, but I figured this was out of scope and instead I focused on replicating some past work in Dockerizing a Node.js app and running it in Azure.

With a Docker workflow, there is still some need to configure infrastructure. There are only 4 resources needed in Azure, but AWS required more in setting up a pipeline to deploy from ECR -> ECS. Something like Terraform would be useful for providing an executable plan file for reusability. On AWS, Serverless's infrastructure needs seem to be less.

The other issue I ran into with Docker was seen in the commented out section of `./docker-compose.yml`. That configuration is meant to run an additional container as the SMTP service. However, the base Docker image for Python wasn't able to invoke the `smtpd` module.

Lastly, when running the app in a Docker container, there were times when filling the login email address generated an error from an "unterminated JSON output". This caused nodemon to crash, and with Docker the main PID determines the container's lifecycle, thereby stopping the container. I included PM2 here because it gracefully restarts server.js in the case of a terminating error.

Few other things I noticed were:
- `npm install` warns of vulnerabilities in dependencies
- `npm test`: `jest` complains that the `test.js` page isn't a proper test

These might be intentional as part of the demo, or perhaps due to the demo app being out of sync with the main one? If not, I would look into incorporating `npm audit` as part of the CI workflow, to shift some security early in the lifecycle, and investigating the `jest` error to incorporate some automated testing as part of regular development changes.

Overall this was a very interesting exercise. I enjoyed implementing this solution, and would still like to tackle some of the hurdles with getting Serverless working.
