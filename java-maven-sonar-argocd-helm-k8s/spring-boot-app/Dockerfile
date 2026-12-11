# Use Java 17 JRE Alpine image
FROM eclipse-temurin:17-jre-alpine

# Application JAR path
ARG artifact=target/spring-boot-web.jar

# Set working directory
WORKDIR /opt/app

# Copy the JAR into the container
COPY ${artifact} app.jar

# Start the Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]

# Java 17 runtime image
FROM eclipse-temurin:17-jre-alpine

# Application JAR location
ARG artifact=target/spring-boot-web.jar

# Working directory
WORKDIR /opt/app

# Copy application JAR
COPY ${artifact} app.jar

# Start Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]












>>>>>>> 5a65e7d (update files)
