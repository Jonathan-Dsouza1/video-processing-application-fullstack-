# Use lightweight Java runtime
FROM eclipse-temurin:21-jdk-jammy

# App directory inside container
WORKDIR /app

# Copy built jar
COPY target/video-upload-service-*.jar app.jar

# Expose API port
EXPOSE 8080

# Create uploads directory (important)
RUN mkdir -p /app/uploads/tmp

# Run with docker profile
ENTRYPOINT ["java", "-jar", "/app/app.jar", "--spring.profiles.active=docker"]