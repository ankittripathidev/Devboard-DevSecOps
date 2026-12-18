
# ============================================================
# Stage 1: Build Go Application
# ============================================================

FROM dhi.io/golang:1-alpine AS builder

WORKDIR /app

# Copy dependency files
COPY go.mod go.sum ./

# Download dependencies
RUN go mod download

# Copy source code
COPY . .

# Build static Go binary
RUN CGO_ENABLED=0 GOOS=linux go build \
    -trimpath \
    -ldflags="-s -w" \
    -o devboard-backend .


# ============================================================
# Stage 2: Production Runtime
# ============================================================

FROM alpine:3.22

WORKDIR /app

# Install CA certificates for HTTPS connections
RUN apk add --no-cache ca-certificates \
    && addgroup -S appgroup \
    && adduser -S -D -H -G appgroup appuser

# Copy compiled binary
COPY --from=builder --chown=appuser:appgroup \
    /app/devboard-backend ./devboard-backend

# Run as non-root
USER appuser

EXPOSE 8080

ENTRYPOINT ["./devboard-backend"]
