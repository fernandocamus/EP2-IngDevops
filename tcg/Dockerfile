# 1: Descarga de dependencias
FROM eclipse-temurin:21-jdk AS dependencies
WORKDIR /app
COPY tcg/pom.xml .
COPY tcg/mvnw .
COPY tcg/.mvn .mvn
RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline -B

# 2: Compilación y empaquetado del artefacto
FROM eclipse-temurin:21-jdk AS compile
WORKDIR /app
COPY tcg/ .
COPY --from=dependencies /root/.m2 /root/.m2
RUN chmod +x mvnw
RUN ./mvnw clean package -DskipTests

# 3: Imagen final ligera y endurecida
FROM eclipse-temurin:21-jre-alpine AS prod
WORKDIR /app
# Usuario no-root para reducir superficie de ataque
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
# Copiar únicamente el archivo JAR generado
COPY --from=compile --chown=appuser:appgroup /app/target/*.jar /app/app.jar
USER appuser
# Puerto configurado en application.yml (9005)
EXPOSE 9005
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:9005/actuator/health || exit 1
CMD ["java", "-jar", "/app/app.jar"]