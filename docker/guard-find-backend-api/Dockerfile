FROM bellsoft/liberica-openjdk-debian:17.0.14
WORKDIR /app
COPY guard-find-backend-api/target/guard-find-backend.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
