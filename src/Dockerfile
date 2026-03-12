# Use a lightweight Node.js image
FROM node:18-slim

# Set working directory inside the container
WORKDIR /app

# Step 1: copy only package.json and package-lock.json for caching
COPY src/package*.json ./

# Step 2: install dependencies
RUN npm install

# Step 3: copy the rest of the source code
COPY src/. .

# Expose the port the app runs on
EXPOSE 3000

# Run the application
CMD ["node", "server.mjs"]
