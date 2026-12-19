FROM jenkins/jenkins:lts-jdk21

USER root

# Install basic pipeline utilities
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    git \
    curl \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Copy Docker CLI from the official Docker image
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker

USER jenkins
