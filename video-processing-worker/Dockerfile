FROM eclipse-temurin:21-jdk-jammy

WORKDIR /app

RUN apt-get update && apt-get install -y ffmpeg

COPY target/video-processing-worker-*.jar app.jar

# Create temp folder for processing
RUN mkdir -p /app/uploads/tmp

# No port exposed (no HTTP server)

ENTRYPOINT ["java", "-jar", "/app/app.jar", "--spring.profiles.active=docker"]