# This default may be swapped for any compatible base image
ARG BASE_IMAGE=amd64/ubuntu:24.04@sha256:a7166ff02e22b82d113bb77ba5921a6cb5556c863f4c5c921fc7f7aa3c984154

# This containerbase is used for tool intallation and user/directory setup
FROM ghcr.io/containerbase/base:15.1.53@sha256:22ca09a8d3b327f384e89d25880106ba756d33b1c46de5c1e02965589b663426 AS containerbase

FROM ${BASE_IMAGE} AS base

RUN apt-get update -y && apt-get upgrade -y && apt-get clean && rm -rf /var/lib/apt/lists/*

# The containerbase supports custom user but Renovate requires ubuntu
ARG USER_NAME=ubuntu
ARG USER_ID=1000
ARG APP_ROOT=/usr/src/mend

# Set env and shell
ENV BASH_ENV=/usr/local/etc/env
SHELL ["/bin/bash" , "-c"]

# Set up containerbase
COPY --from=containerbase /usr/local/bin/ /usr/local/bin/
COPY --from=containerbase /usr/local/containerbase/ /usr/local/containerbase/
COPY --from=containerbase /usr/local/sbin/ /usr/local/sbin/
RUN install-containerbase && \
    prepare-tool all

# --------------------------------------------------------------
# The following packages are mandatory for installs and runtime
# --------------------------------------------------------------

# renovate: datasource=github-releases depName=git packageName=containerbase/git-prebuild
ARG GIT_VERSION=2.56.1
RUN install-tool git

# install git-lfs
#ARG GIT_LFS_VERSION=v3.5.1
#RUN install-tool git-lfs
#ENV RENOVATE_GIT_NO_VERIFY=commit

# renovate: datasource=github-releases depName=node packageName=nodejs/node versioning=node
ARG NODE_VERSION=26.15.1
RUN install-tool node

# Copy and validate the expected node runtime installation path used by the worker for executing the Renovate CLI
ENV DOCKERFILE_NODE_DEFAULT_PATH=/usr/bin/node_default
RUN COERCED_NODE_VERSION=$(node -v | grep '^v2' | sed 's/^v//') && \
    cp /opt/containerbase/tools/node/$COERCED_NODE_VERSION/bin/node $DOCKERFILE_NODE_DEFAULT_PATH
# Validate the expected node runtime installation path used by the worker for executing the Renovate CLI
RUN $DOCKERFILE_NODE_DEFAULT_PATH --version

# renovate: datasource=npm depName=npm versioning=npm
ARG NPM_VERSION=12.2.3
RUN install-tool npm

# renovate: datasource=npm depName=yarn packageName=@yarnpkg/cli-dist versioning=npm
ARG YARN_VERSION=4.19.0
RUN install-tool yarn

# -------------------------------------------------------------------------------------
# Any of the below third-party tools may be commented out to save space and build time
# -------------------------------------------------------------------------------------

# renovate: datasource=github-releases packageName=moby/moby
RUN install-tool docker v28.5.2

# renovate: datasource=java-version depName=java packageName=java?os=linux&architecture=x64
ARG JAVA_VERSION=25.0.5+100000002.0.LTS
RUN install-tool java

# renovate: datasource=gradle-version depName=gradle versioning=gradle
ARG GRADLE_VERSION=9.9.4
RUN install-tool gradle

# renovate: datasource=github-releases depName=erlang packageName=containerbase/erlang-prebuild versioning=docker
ARG ERLANG_VERSION=29.2.0.0
RUN install-tool erlang

# renovate: datasource=docker depName=elixir versioning=docker
ARG ELIXIR_VERSION=1.20.5
RUN install-tool elixir

# renovate: datasource=github-releases depName=php packageName=containerbase/php-prebuild
ARG PHP_VERSION=8.6.1
RUN install-tool php

# renovate: datasource=github-releases depName=composer packageName=composer/composer
ARG COMPOSER_VERSION=2.11.4
RUN install-tool composer

# renovate: datasource=docker depName=golang versioning=docker
ARG GOLANG_VERSION=1.27.5
RUN install-tool golang

# renovate: datasource=github-releases depName=python packageName=containerbase/python-prebuild
ARG PYTHON_VERSION=3.15.3
RUN install-tool python

# renovate: datasource=pypi
RUN install-tool conan 2.36.0

# renovate: datasource=pypi depName=pipenv
ARG PIPENV_VERSION=2026.14.4
RUN install-tool pipenv

# renovate: datasource=github-releases depName=poetry packageName=python-poetry/poetry
ARG POETRY_VERSION=2.5.3
RUN install-tool poetry

# renovate: datasource=pypi
RUN install-tool uv 0.14.0

# renovate: datasource=pypi depName=hashin
ARG HASHIN_VERSION=1.0.5
RUN install-tool hashin

# renovate: datasource=pypi
RUN install-tool pdm 2.30.0

# renovate: datasource=pypi
RUN install-tool pip-tools 7.7.0

# renovate: datasource=docker depName=rust versioning=docker
ARG RUST_VERSION=1.100.1
RUN install-tool rust

# renovate: datasource=github-releases depName=ruby packageName=containerbase/ruby-prebuild versioning=ruby
ARG RUBY_VERSION=4.0.10
RUN install-tool ruby

# renovate: datasource=rubygems depName=bundler
ARG BUNDLER_VERSION=4.1.3
RUN install-tool bundler

# renovate: datasource=rubygems depName=cocoapods versioning=ruby
ARG COCOAPODS_VERSION=1.17.0
RUN install-tool cocoapods

# renovate: datasource=npm depName=pnpm versioning=npm
ARG PNPM_VERSION=12.29.0
RUN install-tool pnpm

# renovate: datasource=docker depName=dotnet packageName=mcr.microsoft.com/dotnet/sdk
ARG DOTNET_VERSION=11.0.101
RUN install-tool dotnet

# renovate: datasource=github-releases depName=helm packageName=helm/helm
ARG HELM_VERSION=v4.3.3
RUN install-tool helm

# renovate: datasource=github-releases packageName=containerbase/jb-prebuild versioning=semver-extended
RUN install-tool jb 0.6.0.2

# renovate: datasource=npm
RUN install-tool bun 1.4.5

# renovate: datasource=github-releases packageName=containerbase/nix-prebuild
RUN install-tool nix 2.36.1

# renovate: datasource=github-releases packageName=jetify-com/devbox
RUN install-tool devbox 0.23.1

# renovate: datasource=github-releases packageName=bazelbuild/bazelisk
RUN install-tool bazelisk v1.31.0

# renovate: datasource=dart-version
RUN install-tool dart 3.14.5

# renovate: datasource=flutter-version
RUN install-tool flutter 3.50.4

# END OF BASE IMAGE
