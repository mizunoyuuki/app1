# Make sure RUBY_VERSION matches the Ruby version in .ruby-version
ARG RUBY_VERSION=4.0.10
FROM ghcr.io/rails/devcontainer/images/ruby:$RUBY_VERSION

ENV BUNDLE_PATH="/bundle"
USER root
RUN mkdir -p /bundle && chown vscode:vscode /bundle
RUN mkdir -p /home/vscode/.claude && chown vscode:vscode /home/vscode/.claude
USER vscode

# Ensure binding is always 0.0.0.0
# Binds the server to all IP addresses of the container, so it can be accessed from outside the container.
ENV BINDING="0.0.0.0"
