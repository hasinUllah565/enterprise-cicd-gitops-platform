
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
