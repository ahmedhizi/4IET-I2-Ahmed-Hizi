# Image du backend Spring Boot (livrable JAR généré par Maven dans target/)
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Le JAR est produit par "mvn package" (étape Package du pipeline)
COPY target/backend-1.0.0.jar /app/app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
