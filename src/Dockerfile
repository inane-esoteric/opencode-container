FROM ubuntu

RUN apt-get -y update

ARG HOSTNAME=0.0.0.0
ARG PORT=80

# Install adduser
RUN apt-get install -y adduser

# Install curl
RUN apt-get install -y curl

# Cleanup apt-get
RUN rm -rf /var/lib/apt/lists/*

# Create non-privileged user
ARG UID=10001
RUN adduser --disabled-password --comment "" --uid "${UID}" opencode

# Manually setup the directories used by opencode
RUN mkdir -p \
    /projects \
    /home/opencode/.config/opencode \
    /home/opencode/.local/share/opencode \
    && chown -R opencode:opencode /home/opencode /projects

USER opencode

# Install opencode
RUN curl -fsSL https://opencode.ai/install | bash
# Opencode adds the path itself, but it not available when the container runs
# Unsure of the cause, maybe it works in a terminal because we load a new shell.
ENV PATH="/home/opencode/.opencode/bin:${PATH}"

ENV HOSTNAME=${HOSTNAME}
ENV PORT=${PORT}

WORKDIR /projects

CMD opencode web --hostname $HOSTNAME --port $PORT
