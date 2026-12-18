FROM node:24.24.0-bookworm-slim@sha256:115c0283a4266dd3efe6c0cd3841738842d8fd66fb8b4fd2eebbaee2ff7d27b8
WORKDIR /fixture
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY server.cjs ./
USER node
CMD ["node", "server.cjs"]
