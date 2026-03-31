FROM ubuntu:latest

RUN apt-get update

# Create non-privileged user
RUN apt-get -y install adduser
ARG UID=10001
RUN adduser --disabled-password --comment "" --uid "${UID}" aiuser

# Install curl
RUN apt-get install -y curl

# Switch to AI's user account
USER aiuser

# Install opencode
RUN curl -fsSL https://opencode.ai/install | bash