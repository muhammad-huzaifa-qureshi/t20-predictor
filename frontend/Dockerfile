FROM node:24-slim

ENV NG_CLI_ANALYTICS=false

RUN npm install -g pnpm@11

WORKDIR /app

# the lock file and workspace file are needed for a reproducible install
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# The cache mount keeps downloaded packages between builds, so a retry after a
# network failure continues instead of starting over. --trust-lockfile skips the
# release age re-check, which calls the registry again for every entry and timed
# out on a slow connection. The lock file is the one committed in this repo.
RUN --mount=type=cache,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile --trust-lockfile \
    --network-concurrency 8 --fetch-retries 5 --fetch-timeout 120000

COPY . .

EXPOSE 4200

# Docker specific proxy: /api goes to the backend service, not to 127.0.0.1
CMD ["pnpm", "exec", "ng", "serve", "--host", "0.0.0.0", "--proxy-config", "proxy.conf.docker.json"]