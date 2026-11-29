ARG BUILDER_IMAGE=eclipse-temurin:17-jdk-jammy@sha256:96ac8197b2cbc2bb0f9fbcbf91dbb0015f43b3c76a1cb351892da12e7bb91bed
ARG RUNTIME_IMAGE=prashanth111/java17-hardened-runtime:17-debian13-v1@sha256:c975e5886a2765dd48a36ed8db6dee8525651f017a5ccf275ec33cf670fb5a16

FROM ${BUILDER_IMAGE} AS build

WORKDIR /workspace

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN sed -i 's/\r$//' mvnw && chmod +x mvnw

COPY src/ src/
RUN ./mvnw -B package

FROM ${RUNTIME_IMAGE}

LABEL org.opencontainers.image.title="Spring Serving Web Content" \
      org.opencontainers.image.description="Spring Java 17 web application" \
      org.opencontainers.image.source="https://github.com/prashanth0509/gs-serving-web-content"

COPY --from=build --chown=65532:65532 /workspace/target/*.jar /app/app.jar

USER 65532:65532
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
