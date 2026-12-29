[devsecops-README.md](https://github.com/user-attachments/files/36972944/devsecops-README.md)
# DevSecOps CI/CD Pipeline

A Jenkins pipeline that builds, tests, scans and deploys a Java Spring Boot application, with security checks before release. It is a local lab, not a production system.

**Result:** build #19 passed all stages, running on an 8 GB Windows 11 laptop with Docker Desktop and WSL2.

## Pipeline

```mermaid
flowchart LR
  A[GitHub] --> B[Build and test]
  B --> C[SonarQube quality gate]
  C --> D[Docker build]
  D --> E[Trivy scan and gate]
  E --> F[Docker Hub]
  F --> G[Minikube]
  E -. report .-> S[AWS S3]
```

Jenkins sends the build result to Slack. HashiCorp Vault supplies credentials.

## Tools

| Purpose | Tool |
|---|---|
| Pipeline | Jenkins |
| Build and test | Maven, JUnit |
| Code quality | SonarQube |
| Image scanning | Trivy |
| Secrets | HashiCorp Vault |
| Registry | Docker Hub |
| Deployment | Kubernetes (Minikube) |
| Reports and alerts | AWS S3, Slack |

## Security and reliability work

- Upgraded the Alpine runtime image.
- Overrode the Tomcat and Jackson library versions.
- Added expiring Trivy exceptions in `.trivyignore` for spring-webmvc CVEs.
- Applied that exception file to both the scan and gate stages.
- Fixed Maven wrapper permissions in the Dockerfile.

## Limits and next steps

- Runs on a single local machine with no high availability.
- Remove the Trivy exceptions by upgrading the affected library before they expire.
- Sign images and publish an SBOM.
- Deploy to Amazon EKS with GitOps.

## Credit

Based on the [DevSecOps-project](https://github.com/DevOpsCloudNinjas/DevSecOps-project) tutorial. The changes listed above are from my own run of it.
