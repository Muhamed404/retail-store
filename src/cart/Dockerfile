#stage 1
FROM maven:3.9-eclipse-temurin-21 AS Build
WORKDIR /opt
COPY pom.xml ./
RUN mvn dependency:go-offline
COPY . .
RUN mvn clean package -DskipTests
#RUN mvn clean package 

#stage 2
FROM eclipse-temurin:21-jre
WORKDIR /opt
COPY --from=Build /opt/target/*.jar ./app.jar
RUN groupadd app && useradd -r -g app app  
#RUN apt-get update && apt-get install -y curl
USER app
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD curl -f localhost:8080/actuator/health || exit 1 
EXPOSE 8080
CMD ["java","-jar","app.jar"]
