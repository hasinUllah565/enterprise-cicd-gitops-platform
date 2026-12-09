# Spring Boot-Based Java Web Application

This is a simple Spring Boot-based Java web application that can be built using Maven. Spring Boot dependencies are managed through the `pom.xml` file located in the root directory of the application.

This application follows the MVC (Model-View-Controller) architecture, where the controller returns a page containing title and message attributes to the view.

## Execute the Application Locally and Access It Using Your Browser

Clone the repository and navigate to the application directory.

```bash
git clone https://github.com/hasinUllah565/enterprise-cicd-gitops-platform.git
cd enterprise-cicd-gitops-platform/java-maven-sonar-argocd-helm-k8s/spring-boot-app
```

Execute the Maven command to generate the application artifacts.

```bash
mvn clean package
```

The above Maven command stores the generated artifacts in the `target` directory. You can either execute the generated JAR file on your local machine or run the application as a Docker container.

**Note:** To avoid issues related to local configurations, Java versions, and other dependencies, running the application using Docker is recommended.

### Execute Locally (Java 11 Required) and Access the Application at http://localhost:8080

```bash
java -jar target/spring-boot-web.jar
```

### Run the Application Using Docker

**Build the Docker image:**

```bash
docker build -t enterprise-cicd-java-app:v1 .
```

**Run the Docker container:**

```bash
docker run -d -p 8010:8080 -t enterprise-cicd-java-app:v1
```

Hurray! Your application is now running. Access it using:

`http://<ip-address>:8010`

## Next Steps

### Configure a SonarQube Server Locally

**System Requirements:**

- Java 17 or later (Oracle JDK, OpenJDK, or AdoptOpenJDK).
- Minimum 2 GB RAM.
- 2 CPU cores.

**Install and configure SonarQube:**

```bash
sudo apt update && sudo apt install unzip -y
adduser sonarqube
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
unzip *
chown -R sonarqube:sonarqube /opt/sonarqube
chmod -R 775 /opt/sonarqube
cd /opt/sonarqube/bin/linux-x86-64
./sonar.sh start
```

Hurray! Your SonarQube server is now running. Access it using:

`http://<ip-address>:9000`

---

**Repository:** [Enterprise CI/CD & GitOps Platform](https://github.com/hasinUllah565/enterprise-cicd-gitops-platform)

**Author:** Hasin Ullah
