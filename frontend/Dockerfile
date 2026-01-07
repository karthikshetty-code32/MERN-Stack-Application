# Dockerfile based on node:21
FROM node:21

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./

#This alone fixes most ECONNRESET errors. -Force npm to use the official registry + retries
RUN npm config set registry https://registry.npmjs.org/ \
    && npm config set fetch-retries 5 \
    && npm config set fetch-retry-mintimeout 20000 \
    && npm config set fetch-retry-maxtimeout 120000
#Add this before npm install in your Dockerfile:
RUN npm install

# Copy application source code
COPY . .

# Rename env file
COPY .env.docker .env.local

# Expose the port your app runs on
EXPOSE 5173

# Run the app in development mode
CMD ["npm", "run", "dev", "--", "--host"]
