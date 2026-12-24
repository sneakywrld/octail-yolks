# syntax=docker/dockerfile:1
# Python 3.13: bots and Python servers.
FROM python:3.13-slim-bookworm
LABEL org.opencontainers.image.source="https://github.com/sneakywrld/octail-yolks" \
      org.opencontainers.image.title="octail-yolks" \
      org.opencontainers.image.description="Octail runtime: Python 3.13 on Debian 12"

RUN --mount=type=bind,source=common,target=/tmp/octail \
    bash /tmp/octail/setup-apt.sh \
        git \
        sqlite3 \
        file \
        gcc \
        libc6-dev

# pip carries its own copies of urllib3 and msgpack, fixed only by newer pip releases, not by Python's: the image
# carries a pinned pip. Raise it when Trivy reports one of pip's vendored packages and a newer pip has the fix.
ARG PIP_VERSION=26.3.1
RUN pip install --no-cache-dir --root-user-action=ignore "pip==${PIP_VERSION}" \
 && test "$(python -c 'import pip; print(pip.__version__)')" = "${PIP_VERSION}"

COPY --chmod=0755 common/entrypoint.sh /entrypoint.sh

ENV HOME=/home/container \
    USER=container \
    LANG=en_US.UTF-8 \
    LC_ALL=en_US.UTF-8 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONUNBUFFERED=1

USER container
WORKDIR /home/container
STOPSIGNAL SIGINT
# The console banner's image line (common/entrypoint.sh): CI passes the dated tag it pushes, <tag>-<yyyymmdd>.
# Metadata only, last, so a new date never rebuilds a layer.
ARG OCTAIL_IMAGE=
ENV OCTAIL_IMAGE=${OCTAIL_IMAGE}
ENTRYPOINT ["/usr/bin/tini", "-g", "--"]
CMD ["/entrypoint.sh"]
