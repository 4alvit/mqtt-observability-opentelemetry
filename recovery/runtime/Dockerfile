# Runtime-only preparation. Recovery source continues to be mounted read-only.
FROM python:3.14-slim@sha256:f184ac0582d6fbb935f7398493e0e2dc0a378afb0ee0ce9fe9cf42529e419f76
COPY requirements.lock /tmp/recovery-requirements.lock
RUN python -m pip install --no-cache-dir --only-binary=:all: --require-hashes \
    -r /tmp/recovery-requirements.lock \
    && python -m pip check \
    && rm /tmp/recovery-requirements.lock
ENV PYTHONDONTWRITEBYTECODE=1
USER 65532:65532
