# Java 17 Hardened Runtime

This image is the shared Java 17 runtime baseline for our Java application
containers:

```text
prashanth111/java17-hardened-runtime:17-debian13-v1
```

It is a thin, digest-pinned derivative of Google's Distroless Java 17 Debian 13
nonroot image. It contains the Java runtime and runtime dependencies, runs as
UID/GID `65532:65532`, and has no shell or package manager. It is intended for
Java 17 application containers, not as a universal base for other languages or
for build stages.

## Build and publish the base image

From the repository root in PowerShell:

```powershell
docker build --pull `
  -t prashanth111/java17-hardened-runtime:17-debian13-v1 `
  .\docker\java17-hardened-runtime
docker image inspect prashanth111/java17-hardened-runtime:17-debian13-v1 `
  --format 'User={{.Config.User}} Entrypoint={{json .Config.Entrypoint}}'
docker login
docker push prashanth111/java17-hardened-runtime:17-debian13-v1
```

`docker login` uses Docker Hub's device/browser sign-in flow by default. Do not
put a Docker Hub password or access token in source code or chat. Ensure the
Docker Hub repository is public if unauthenticated CI runners need to pull it.

## Use it in an application

Build stages should use a JDK image. The final stage should use this runtime,
copy only the packaged application artifact, and preserve the non-root user:

```dockerfile
FROM eclipse-temurin:17-jdk-jammy AS build
# Build the application and produce its JAR.

FROM prashanth111/java17-hardened-runtime:17-debian13-v1
COPY --from=build --chown=65532:65532 /path/to/app.jar /app/app.jar
USER 65532:65532
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Pin the runtime image to its published digest in production deployments. Check
upstream Distroless releases and security advisories regularly; when refreshing
the upstream digest, rebuild and publish a new version of this image, then
update dependent application images.
