FROM debian:13-slim AS build

RUN apt-get update && apt-get install -y --no-install-recommends poppler-utils

RUN mkdir /out \
    && cp --parents /usr/bin/pdftotext /out \
    && ldd /usr/bin/pdftotext | grep -o '/[^ ]*' | sort -u | xargs cp --parents -t /out

FROM gcr.io/distroless/static-debian13

COPY --from=build /out/ /

ENV PATH="/usr/bin:/bin"
