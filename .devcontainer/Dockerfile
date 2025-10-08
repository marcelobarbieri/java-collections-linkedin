FROM mcr.microsoft.com/devcontainers/java:1-21-bullseye
# Instala Maven para todos os usuários e shells
USER root
RUN apt-get update \
	&& apt-get install -y maven \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/*
USER vscode