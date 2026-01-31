# ---------- Stage 1: Builder ----------
    FROM node:18-alpine AS builder

    WORKDIR /app
    
    # Copy package files
    COPY package*.json ./
    
    # Install dependencies
    RUN npm install
    
    # Copy app source
    COPY . .
    
    # ---------- Stage 2: Runtime ----------
    FROM node:18-alpine
    
    WORKDIR /app
    
    # Copy only what we need from builder
    COPY --from=builder /app/node_modules ./node_modules
    COPY --from=builder /app/index.js ./index.js
    
    EXPOSE 3000
    
    CMD ["node", "index.js"]
    