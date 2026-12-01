FROM python:3.11-slim
WORKDIR /app
ENV PYTHONUNBUFFERED=1
ENV PIP_NO_CACHE_DIR=1
ENV PYTHONPATH=/app
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential gcc git ffmpeg libffi-dev libssl-dev ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
COPY . /app
RUN pip install --no-cache-dir --upgrade pip setuptools wheel && \
    (if [ -f requirements.txt ]; then \
        pip install --no-cache-dir -r requirements.txt || \
        (while IFS= read -r pkg || [ -n "$pkg" ]; do \
            case "$pkg" in ''|'#'*) continue;; esac; \
            pip install --no-cache-dir "$pkg" || echo "skipped $pkg"; \
         done < requirements.txt); \
    fi)
CMD ["python", "main.py"]
