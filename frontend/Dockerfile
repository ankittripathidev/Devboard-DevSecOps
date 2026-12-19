# ============================================================
# Stage 1: Build React Application
# ============================================================

FROM node:24-alpine AS builder

WORKDIR /app

# Install dependencies
COPY package*.json ./

RUN npm ci

# Copy source code
COPY . .

# Build production files
RUN npm run build


# ============================================================
# Stage 2: Production Nginx Server
# ============================================================

FROM nginx:1.28-alpine

RUN apk update && apk upgrade --no-cache

# Remove default Nginx configuration
RUN rm /etc/nginx/conf.d/default.conf

# Copy React build
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
