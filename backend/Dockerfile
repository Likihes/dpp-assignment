# -------- STAGE 1: Build the application --------
FROM maven:3.9.9-eclipse-temurin-17 AS builder

# Set working directory
WORKDIR /build

# Copy only pom.xml first (for dependency caching)
COPY pom.xml .

# Download dependencies (cached layer)
RUN mvn dependency:go-offline -B

# Copy source code
COPY src ./src

# Build the application (skip tests for faster build)
RUN mvn clean package -DskipTests

# -------- STAGE 2: Run the application --------
FROM eclipse-temurin:17-jre-alpine

# Create app directory
WORKDIR /app

# Copy only the JAR from builder stage
COPY --from=builder /build/target/*.jar app.jar

# Expose port
EXPOSE 8080

# Run the application
ENTRYPOINT ["java","-jar","app.jar"]