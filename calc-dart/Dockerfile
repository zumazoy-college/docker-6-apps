# Use official Dart SDK image
FROM dart:stable

# Set working directory inside container
WORKDIR /app

# Copy Dart source code
COPY calc.dart .

# Compile Dart to native executable
RUN dart compile exe calc.dart -o calc

# Run compiled executable
CMD ["./calc"]
