# Deployment Guide

## Local Deployment

### Run Web App
```bash
cd src
python app.py
```
Access at: http://localhost:5000

## Docker Deployment

### Build and Run
```bash
docker-compose up --build
```

### Stop
```bash
docker-compose down
```

## Cloud Deployment Options

### AWS EC2
1. Launch EC2 instance (t2.medium or larger)
2. Install Docker
3. Clone repository
4. Run: `docker-compose up -d`

### Heroku
```bash
heroku create mental-health-chatbot
heroku container:push web
heroku container:release web
```

### Google Cloud Run
```bash
gcloud run deploy chatbot --source . --platform managed
```

## API Endpoints

- `GET /` - Web interface
- `POST /api/chat` - Chat endpoint
  ```json
  {
    "message": "I feel sad"
  }
  ```
- `GET /api/health` - Health check

## Environment Variables
- `FLASK_ENV` - production/development
- `PORT` - Server port (default: 5000)
