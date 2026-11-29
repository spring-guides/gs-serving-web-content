FROM gcr.io/distroless/java17-debian13:nonroot@sha256:cbbf140705ea2bd2157840d713ba54fe3435e84223aa450c6a8c2fec69fd8409

LABEL org.opencontainers.image.title="Java 17 Hardened Runtime" \
      org.opencontainers.image.description="Minimal non-root Java 17 runtime based on a digest-pinned Distroless Debian 13 image" \
      org.opencontainers.image.source="https://github.com/prashanth0509/gs-serving-web-content"

WORKDIR /app
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["java", "-jar"]
