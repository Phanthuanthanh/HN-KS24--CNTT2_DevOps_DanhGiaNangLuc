# Giai đoạn 1: Build tệp JAR bằng Gradle và JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src

# Copy cấu hình Gradle trước để tận dụng cache
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle dependencies --no-daemon || true

# Copy mã nguồn và build file jar (/src/build/libs/shoplite.jar)
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai đoạn 2: Runtime chỉ chứa JRE 17 gọn nhẹ và tệp JAR (< 250 MB)
FROM alpine:3.20
WORKDIR /app

RUN apk add --no-cache openjdk17-jre-headless \
    && addgroup -g 1001 -S appgroup \
    && adduser -u 1001 -S appuser -G appgroup

COPY --from=build --chown=appuser:appgroup /src/build/libs/shoplite.jar /app/shoplite.jar

USER appuser
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
