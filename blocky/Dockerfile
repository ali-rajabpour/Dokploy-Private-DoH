# Blocky rebuilt from its release tag with a current Go toolchain and a patched
# golang.org/x/net. The published image trails Go security releases; everything
# else (user, directories, entrypoint) comes from it unchanged.
FROM golang:1.27.5-alpine AS build
ARG BLOCKY_VERSION=v0.38.0
# hadolint ignore=DL3018
RUN apk add --no-cache git \
 && git clone --depth 1 --branch "${BLOCKY_VERSION}" https://github.com/0xERR0R/blocky /src
WORKDIR /src
RUN go get golang.org/x/net@v0.64.0 \
 && CGO_ENABLED=0 go build -trimpath \
      -ldflags="-s -w -X github.com/0xERR0R/blocky/util.Version=${BLOCKY_VERSION}" \
      -o /blocky .

FROM spx01/blocky:v0.38.0
COPY --from=build /blocky /app/blocky
