# You can change this base image to anything else
# But make sure to use the correct version of Java

# Use a lightweight Java 17 runtime image
FROM eclipse-temurin:17-jre-alpine

# Define the application JAR file
ARG artifact=target/spring-boot-web.jar

# Set the working directory inside the container
WORKDIR /opt/app

# Copy the generated JAR into the container
COPY ${artifact} app.jar

# Start the Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
