FROM python:3.12-slim

WORKDIR /app

# Dependências primeiro: o Docker reaproveita essa camada enquanto o requirements.txt não mudar
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Usuário sem privilégios (o web não precisa rodar como root)
RUN useradd -m app
USER app

ENV PORT=5001
EXPOSE 5001

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s \
  CMD python -c "import os,urllib.request; urllib.request.urlopen('http://127.0.0.1:%s/' % os.environ.get('PORT','5001'))"

CMD ["sh", "-c", "gunicorn -b 0.0.0.0:${PORT} main:app"]
