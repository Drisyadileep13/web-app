# CI/CD Pipeline using Jenkins, Maven, SonarQube, Nexus and Tomcat on AWS EC2

An automated CI/CD pipeline that builds a project, checks its code quality, stores the versioned artifact in Nexus and deploys it to Apache Tomcat.

## Pipeline Flow

```mermaid
flowchart LR
    A[GitHub] -->|Webhook| B[Jenkins]
    B --> C[Maven<br/>build .war]
    C --> D[SonarQube<br/>quality gate]
    D --> E[Nexus<br/>store artifact]
    E --> F[Tomcat<br/>deploy on EC2]
```

## Steps

1. GitHub is integrated with Jenkins using a webhook to trigger builds automatically.
2. Maven builds the project into a `.war` file.
3. SonarQube scans the code and enforces a quality gate.
4. The versioned artifact is stored in Nexus.
5. Jenkins deploys the WAR to Apache Tomcat.
6. The site goes live on AWS EC2.

## Tech Stack

- AWS EC2
- Git & GitHub
- Jenkins
- Maven
- SonarQube
- Nexus
- Apache Tomcat

## What I Learned

- Setting up a SonarQube quality gate so bad code never ships
- Publishing versioned WAR files (8.6.8) to a Nexus repository
- Connecting 5 tools, each on its own EC2 instance, into one pipeline
- Debugging cross-server connectivity and security group issues

## Author

**Drisya Dileep**
