# Use the exact Java image you would use for Spring Boot
FROM eclipse-temurin:17-jdk-alpine

# Set the working directory
WORKDIR /app

# Instead of running a real .jar file, we will make a mock API response using a simple network tool (netcat)
# This proves the Java container is running and listening on port 8080
CMD while true; do echo -e "HTTP/1.1 200 OK\n\n {\"service\": \"TRIO API (Spring Boot)\", \"status\": \"Running\"}" | nc -l -p 8080; done