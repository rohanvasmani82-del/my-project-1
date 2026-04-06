FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt flask flask-cors

COPY src/ ./src/
COPY models/ ./models/

WORKDIR /app/src

EXPOSE 5000

CMD ["python", "app.py"]
