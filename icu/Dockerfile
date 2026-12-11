ARG ALPINE_VERSION
FROM alpine:${ALPINE_VERSION} AS build

ARG COMPILER_PACKAGES=""
ARG CFLAGS="-I/usr/src/php"
RUN apk upgrade --no-cache \
    && apk add --no-cache build-base linux-headers curl ${COMPILER_PACKAGES} \
    && cd /tmp \
    && curl -fsSLO https://github.com/unicode-org/icu/releases/download/release-74-1/icu4c-74_1-src.tgz \
    && echo "32c28270aa5d94c58d2b1ef46d4ab73149b5eaa2e0621d4a4c11597b71d146812f5e66db95f044e8aaa11b94e99edd4a48ab1aa8efbe3d72a73870cd56b564c2  icu4c-74_1-src.tgz" | sha512sum -c - \
    && tar xzf icu4c-74_1-src.tgz \
    && cd icu/source && ./configure --prefix=/usr && make -j"$(nproc)" && make DESTDIR=/icu install

FROM scratch
COPY --from=build /icu /icu
