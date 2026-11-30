# syntax=docker/dockerfile:1
# Painel estático (SPA) do fork damla: Node só no build; em runtime só o
# static-web-server (Rust), sem processo Node.

FROM node:24-alpine@sha256:116b800c3754b440ee0aa3ed2f20f5bf3d99a554bfd9adeea09ea8017f6e85f5 AS build
WORKDIR /web
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Vazio: o painel chama a API na mesma origem (o proxy reverso roteia
# /admin, /health etc. para o binário quark).
ARG VITE_API_BASE_URL=""
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
RUN npm run build

FROM joseluisq/static-web-server:2.44.3@sha256:ccf2d666ffe5f8ef2ec96bc40f07757605998c04b78f7d8fdb98a584dd4f5717
COPY --from=build /web/dist /public
ENV SERVER_ROOT=/public \
    SERVER_PORT=8080 \
    SERVER_FALLBACK_PAGE=/public/index.html \
    SERVER_LOG_LEVEL=warn
EXPOSE 8080
