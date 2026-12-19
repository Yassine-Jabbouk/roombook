FROM python:3.12.8-slim

LABEL org.opencontainers.image.authors="Yassine" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.title="roombook-api"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Dépendances d'abord (profite du cache), sans cache pip
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Puis le code, qui change souvent
COPY app.py .

# Utilisateur non root
RUN useradd --create-home --uid 10001 appuser
USER 10001

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
