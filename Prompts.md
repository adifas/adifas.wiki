A detailed and complete response covering all the specified requirements for both the CloudFormation template and the Node.js project

```
I need a detailed CloudFormation template and a Node.js script for setting up a complete CI/CD pipeline with the following specifications:

CloudFormation Template Requirements:

Creates an S3 bucket for deployment (DeploymentBucket).
Uses a GitHub connection to pull code from a specified GitHub repository.
Includes a CodePipeline with the following stages:
Source: Pulls code from GitHub using the CodeStarSourceConnection.
Build: Uses AWS CodeBuild to run a build.yml file from the repository to build the project.
Deploy: Deploys the built artifacts to the DeploymentBucket.
Includes a default S3 bucket (ArtifactBucket) for CodePipeline to store intermediate artifacts.
Configures IAM roles and policies for CodeBuild and CodePipeline with necessary permissions.
Ensures all resource dependencies are properly handled.
Includes outputs for the names of the pipeline, deployment bucket, artifact bucket, and a link to update the GitHub connection authorization.
Node.js Script Requirements:

A Node.js script (app.js) that prints a simple "Hello World" message when executed.
Includes a package.json file with basic dependencies for a Node.js project.
Includes a build.yml file to define the build steps, such as installing dependencies, running tests, and building the project.
Additional Requirements:

Ensure the CloudFormation template uses Node.js 18.x or later for CodeBuild.
The entire setup should be production-ready and include necessary error handling.
Provide me with both the CloudFormation template and all the required Node.js project files in a structured manner.
```
