# Backend Dockerfile commands

# Use a Node.js base image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy package.json and package-lock.json files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy app files
COPY . .

# Create directory for SQLite db file
RUN mkdir -p /app/data

# Expose port 5000
EXPOSE 5000

#Start app with npm start
CMD ["npm", "start"]
