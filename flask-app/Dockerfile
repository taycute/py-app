FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN useradd --create-home --uid 1000 appuser

# Patch OS-level CVEs from the base image (e.g. libzstd1).
RUN apt-get update \
 && apt-get install -y --no-install-recommends libzstd1 \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt gunicorn

# Build tools are not needed at runtime; removing them also clears their CVEs from the image.
RUN pip install --no-cache-dir --upgrade wheel jaraco.context \
 && pip uninstall -y pip setuptools wheel jaraco.context

COPY --chown=appuser:appuser . .
RUN mkdir -p /app/instance && chown appuser:appuser /app/instance

USER appuser
EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--timeout", "60", "app:app"]
