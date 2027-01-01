# ==========================================
# STAGE 1: BUILD
# ==========================================

FROM eclipse-temurin:21-jdk AS builder

WORKDIR /app

# Copy JPetStore source code
COPY app/jpetstore/ .

# Build application using Maven Wrapper
RUN bash ./mvnw --batch-mode clean package -Dlicense.skip=true -DskipTests


# ==========================================
# STAGE 2: RUNTIME
# ==========================================

FROM tomcat:9.0-jre21-temurin

# Patch OS packages and remove the unused pebble binary
RUN apt-get update && \
    apt-get upgrade -y && \
    rm -rf /var/lib/apt/lists/* /usr/bin/pebble

# Create a non-root user
RUN groupadd --system --gid 10001 tomcat && \
    useradd --system --no-log-init --uid 10001 --gid tomcat \
    --home-dir /usr/local/tomcat tomcat

# Remove default applications
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy WAR from build stage
COPY --from=builder /app/target/jpetstore.war \
    /usr/local/tomcat/webapps/jpetstore.war

# Set permissions
RUN chown -R tomcat:tomcat /usr/local/tomcat

# Run as non-root user
USER 10001:10001

# Expose application port
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]