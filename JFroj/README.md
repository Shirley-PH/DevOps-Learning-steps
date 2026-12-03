# JFrog Artifactory

JFrog Artifactory is a universal repository manager. It stores and manages build artifacts, such as JAR, WAR, Docker image, ZIP, and TAR files.

It works with tools and package formats such as Maven, npm, Docker, Helm, and NuGet. Artifactory keeps all build outputs in a central location so that applications can use the same version of a package or image throughout the delivery process.

The image below shows the complete process:

![jfrog](jfrog-circle.png)

## How the process works

### 1. Commit the source code

The developer commits and pushes the source code to Git. This change triggers the Jenkins pipeline.

### 2. Build and store the artifact

Jenkins gets the source code and runs the build. The build creates an artifact, such as a JAR, WAR, or Docker image.

Jenkins uploads the artifact to JFrog Artifactory. At this point, Artifactory acts as a central repository: it gives the artifact a version and makes it available for the next stages.

### 3. Test and analyze the artifact

Jenkins deploys the artifact to a test environment and runs tests. JFrog Xray can also scan the artifact and its dependencies for security vulnerabilities and license issues.

The pipeline continues only when tests and security checks pass. If a vulnerability or test failure is found, the pipeline stops and Jenkins does not promote the artifact.

### 4. Promote the artifact

After validation, the team promotes the tested artifact to the next environment, such as UAT or production.

Promotion does not normally mean rebuilding the application. It means moving or approving the same tested artifact through the delivery pipeline. Artifactory records metadata and traceability, helping teams connect an artifact to its source code, build, tests, and deployment.

## Why JFrog is useful

The main purpose of JFrog Artifactory is to provide a reliable and central place to store build artifacts. It helps teams:

- Use the correct and consistent artifact version.
- Avoid rebuilding the same code for every environment.
- Control promotion between development, test, UAT, and production.
- Scan dependencies and images for vulnerabilities with JFrog Xray.
- Keep a clear connection between source code, builds, and deployed artifacts.
