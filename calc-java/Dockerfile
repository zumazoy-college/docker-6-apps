# Use Eclipse Temurin Java 25 on Alpine (lightweight)
FROM eclipse-temurin:25-alpine

WORKDIR /app

COPY calc.java .

# Compile Java source to bytecode
RUN javac calc.java

# Run the compiled class
CMD ["java", "calc"]
