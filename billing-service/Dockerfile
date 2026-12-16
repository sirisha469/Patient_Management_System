FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/billing-service.jar billing-service.jar

EXPOSE 4001
EXPOSE 9001

ENTRYPOINT ["java", "-jar","billing-service.jar"]