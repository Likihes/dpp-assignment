# Use Node.js Alpine image as builder stage to install dependencies
FROM node:20-alpine AS builder

# Set working directory inside container
WORKDIR /app

# Copy package files for dependency installation (enables caching)
COPY package*.json ./

# Install only production dependencies (skip dev dependencies)
RUN npm install --omit=dev


# Use a fresh Node.js Alpine image for runtime (smaller final image)
FROM node:20-alpine

# Set working directory again for runtime container
WORKDIR /app

# Copy installed node_modules from builder stage
COPY --from=builder /app/node_modules ./node_modules

# Copy application source code
COPY src/ ./src/

# Copy EJS view templates
COPY views/ ./views/

# Copy package.json for metadata/reference
COPY package.json ./

# Create a non-root user and group for security
RUN addgroup -S appgroup && adduser -S -G appgroup appuser

# Switch to non-root user
USER appuser

# Expose application port
EXPOSE 3000

# Check application health periodically using /health endpoint
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
 CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

# Start the Node.js application
CMD ["node", "src/server.js"]