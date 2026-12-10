# You can change this base image to anything else
# But make sure to use the correct version of Java

# Use a lightweight Java 17 runtime image
FROM eclipse-temurin:17-jre-alpine

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends docker.io git && \
    rm -rf /var/lib/apt/lists/*

# Create a Jenkins-compatible user
RUN groupadd -g 1000 jenkins && \
    useradd -m -u 1000 -g 1000 -s /bin/bash jenkins

# Allow Jenkins user to access Docker socket
RUN groupadd -f -g 999 docker && \
    usermod -aG docker jenkins

USER jenkins
