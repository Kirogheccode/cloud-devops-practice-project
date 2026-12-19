# syntax=docker/dockerfile:1.7

# ------------------------------------------------------------------------------
# Stage 1 — compile and package
# ------------------------------------------------------------------------------
FROM maven:3.9.11-eclipse-temurin-21 AS build
# Biên dịch Java (JDK).

WORKDIR /build

COPY pom.xml .
RUN mvn -B dependency:go-offline
# Cũng giống như package*.json của Node.js
# Maven (mvn) giống như npm của Node.js
# -B (--batch-mode): chạy chế độ không tương tác.

COPY src ./src
RUN mvn -B clean package -DskipTests
# Chạy compile src code thành file .jar
# -DskipTests: bỏ qua chạy unit test lúc build image (chạy ở CI riêng).


# ------------------------------------------------------------------------------
# Stage 2 — runtime
# ------------------------------------------------------------------------------
FROM eclipse-temurin:21-jre-alpine AS runtime
# Môi trường chạy Java (JRE).

RUN apk add --no-cache curl tini \
    && addgroup --system --gid 10001 appgroup \
    && adduser --system --uid 10001 --ingroup appgroup --shell /sbin/nologin appuser

WORKDIR /app
COPY --from=build --chown=appuser:appgroup /build/target/roadmap-service-1.0.0.jar app.jar

USER appuser
EXPOSE 8080

ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:+UseSerialGC -XX:+ExitOnOutOfMemoryError"
# -XX:MaxRAMPercentage: thiết lập 75% cho heap và 25% non-heap scale theo RAM của container.
# -XX:UseSerialGC: dọn rác (container nhỏ).
# -XX:ExitOnOutOfMemoryError: chết khi hết RAM.

HEALTHCHECK --interval=15s --timeout=5s --start-period=45s --retries=5 \
    CMD curl --fail --silent http://127.0.0.1:8080/api/roadmap ||  exit 1

ENTRYPOINT [ "/sbin/tini", "--"]
CMD ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
