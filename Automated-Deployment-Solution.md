This is the companion document for my submission for automating the deploy process for 1upHealth demo app. In order to showcase some of the automation in a platform agnostic manner, the process is in the form of Bash scripts included in the repo (these would normally be built in task runners on a CI/CD tool).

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
Prior to this fork, CircleCI was used for centralized linting and testing of source code. For the purpose of this demo these tasks have been incorporated into the Docker image build process (specfically, within `./Dockerfile`).

In a CD platform, some of the information within `./docker-compose.yml` will be of interest, such as which ports to expose, and which environment variables to set within the container.

***

## Retrospective / Other thoughts
I struggled a bit with Serverless, while I made some progress I was concerned I wouldn't have anything substantial done in time. So I replicated some past work in Dockerizing a Node.js app and running it in Azure.

With a Docker workflow, there is still some need to configure infrastructure. There are only 4 resources needed in Azure, but AWS required more in setting up a pipeline to deploy from ECR -> ECS. Something like Terraform would be useful for providing an executable plan file for reusability. On AWS, Serverless's infrastructure needs seem to be less.

The other issue I ran into with Docker was seen in the commented out section of `./docker-compose.yml`. That configuration is meant to run an additional container as the SMTP service. However, the base Docker image for Python wasn't able to invoke the `smtpd` module.

Few things I noticed were:
- `npm install` warns of vulnerabilities in dependencies
- `npm test`: `jest` complains that the `test.js` page isn't a proper test

These might be intentional as part of the demo, or perhaps due to the demo app being out of sync with the main one? If not, I would look into incorporating `npm audit` as part of the CI workflow, to shift some security left in the lifecycle, and investigating the `jest` error to incorporate some automated testing.

Overall this was a very interesting exercise. I enjoyed implementing this solution, and would still like to tackle some of the hurdles with getting Serverless working.
