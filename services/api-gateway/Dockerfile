# Runtime stage - using pre-built binary to avoid QEMU SIGSEGV bug
FROM alpine:3.19

WORKDIR /app

# Install ca-certificates for HTTPS
RUN apk --no-cache add ca-certificates tzdata

# Copy pre-built binary (built locally with CGO_ENABLED=0 GOOS=linux GOARCH=amd64)
COPY api-gateway-linux-amd64 ./api-gateway

# Create non-root user
RUN adduser -D -g '' appuser && chown appuser:appuser /app/api-gateway
USER appuser

# Expose port
EXPOSE 8080

# Run
CMD ["./api-gateway"]

