FROM node:24-bookworm-slim AS build
WORKDIR /app
COPY package.json yarn.lock ./
RUN corepack yarn install --frozen-lockfile --non-interactive
COPY . .
ARG REACT_APP_BACKEND_URL
RUN corepack yarn build

FROM caddy:2-alpine
COPY --from=build /app/build /srv
COPY Caddyfile /etc/caddy/Caddyfile
