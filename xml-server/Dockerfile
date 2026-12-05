FROM node@sha256:7cac8c49096be811e6fd4b965ace0998580f863837b09ad882cc236c461ac48a

## Create app directory
WORKDIR /app

# Copy the package.json and package-lock.json files
COPY . . 

# Install dependencies
RUN npm install

# Expose the port your application is running on
EXPOSE 8001

# Start the application
CMD node index.js --port 8001
