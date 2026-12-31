# Docker Super Mario Project Modified for Learning GitOps Pipeline by Raghu the Security Expert

## Overview
The Docker Super Mario Project is a modern adaptation of the classic Infinite Mario game, reimagined using HTML5, JavaScript, Canvas, and Audio elements. This project serves as an exemplary platform for learning and implementing GitOps pipelines, offering a hands-on approach to continuous integration and continuous deployment (CI/CD) practices.

## Features
- **HTML5 Canvas**: Delivers dynamic, scriptable rendering of 2D shapes and bitmap images.
- **JavaScript**: Ensures interactive game mechanics and responsive design.
- **Audio Elements**: Enhances the gaming experience with authentic sound effects and background music.
- **Docker Integration**: Facilitates the deployment of the application in isolated environments, making it easy to share and scale.
- **GitOps Workflow**: Introduces participants to modern DevOps practices, focusing on automation, monitoring, and version control.

## SonarQube Quality Gate

The `gitops.yaml` workflow runs on the project's `gitops-supermario` ARC scale set and scans the `webapp/` sources against the project-owned SonarQube Community Build instance in the shared local Kind cluster. It also checks the SonarQube Quality Gate before succeeding.

Create the SonarQube project with the key in `sonar-project.properties`, generate an analysis token, and save it as the repository Actions secret `SONAR_TOKEN`. The workflow uses the in-cluster SonarQube Service URL; it does not need a publicly reachable `SONAR_HOST_URL` secret. The official scanner action downloads its own scanner, but requires `gpg` and `dirmngr` on the self-hosted runner to verify the download signature.
