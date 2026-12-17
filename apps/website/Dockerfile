FROM node:26.15.0-alpine3.25 AS build
WORKDIR /app

RUN npm install -g corepack && corepack enable

COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
ENV CI=true
RUN pnpm install --frozen-lockfile
COPY . .

ARG VITE_DOMAIN
ARG VITE_API_URL
ARG VITE_BOT_NAME
ARG VITE_TENOR_API_KEY
ENV VITE_DOMAIN=$VITE_DOMAIN \
    VITE_API_URL=$VITE_API_URL \
    VITE_BOT_NAME=$VITE_BOT_NAME \
    VITE_TENOR_API_KEY=$VITE_TENOR_API_KEY

RUN pnpm run build

FROM caddy:2.11.9
COPY --from=build /app/dist /srv
