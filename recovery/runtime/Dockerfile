# Runtime-only preparation. Recovery source continues to be mounted read-only.
FROM python:3.14-slim@sha256:f57c4c23b985d95deea5bc5249e2f9c8a512b4cc9d5d3fd31900cbd2f5f0a604
COPY requirements.lock /tmp/recovery-requirements.lock
RUN python -m pip install --no-cache-dir --only-binary=:all: --require-hashes \
    -r /tmp/recovery-requirements.lock \
    && python -m pip check \
    && rm /tmp/recovery-requirements.lock
ENV PYTHONDONTWRITEBYTECODE=1
USER 65532:65532
