FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/api-gateway.jar api-gateway.jar

EXPOSE 4004

ENTRYPOINT ["java", "-jar", "api-gateway.jar"]