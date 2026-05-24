FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN useradd --create-home --uid 10001 appuser \
    && mkdir -p /app \
    && chown -R appuser:appuser /app

WORKDIR /app
COPY --chown=appuser:appuser app.py /app/app.py

USER appuser

EXPOSE 8080

CMD ["python", "/app/app.py"]
