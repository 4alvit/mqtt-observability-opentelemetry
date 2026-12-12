FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d

WORKDIR /app

COPY publisher.py .
COPY requirements.lock .
RUN pip install --no-cache-dir --require-hashes -r requirements.lock

# Services use unprivileged ports and do not need writable application files.
USER 65532:65532

CMD ["python", "publisher.py"]
