FROM docker.io/library/python:3.15-alpine@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b AS build
# renovate: datasource=github-releases depName=simoncirstoiu/alice
ARG ALICE_VERSION=0.6.5
RUN apk add --no-cache patch
ADD https://github.com/simoncirstoiu/alice.git#${ALICE_VERSION} /src
COPY alice.patch /
RUN cd /src \
    && patch -p1 -i /alice.patch \
    && mkdir /app \
    && python3 builder.py --no-venv -o /app/alice.py

FROM scratch
LABEL org.opencontainers.image.source=https://github.com/gucio1200/klipper-docker
LABEL org.opencontainers.image.licenses=PolyForm-Noncommercial-1.0.0
COPY --from=build /app/alice.py /src/LICENSE /
