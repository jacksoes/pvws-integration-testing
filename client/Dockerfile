# syntax=docker/dockerfile:1

FROM eclipse-temurin:17-jdk AS builder
WORKDIR /build
RUN apt-get update && apt-get install -y maven && rm -rf /var/lib/apt/lists/*
COPY . .
RUN mvn --batch-mode --update-snapshots clean package -DskipTests

FROM eclipse-temurin:17-jre AS runner
WORKDIR /app
COPY --from=builder /build/target/websocket-client-1.0-SNAPSHOT.jar ./websocket-client-1.0-SNAPSHOT.jar
CMD ["java", "-jar", "/app/websocket-client-1.0-SNAPSHOT.jar"]
