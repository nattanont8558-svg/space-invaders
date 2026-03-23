# Space Invaders - Docker CI/CD Demo

Web-based Space Invaders game deployed with Docker + Nginx + GitLab CI/CD

## Quick Start

```bash
docker compose up -d --build
```

Open http://localhost:8080 in your browser.

## How to Play

- **Arrow Keys / A,D** = Move ship
- **Space** = Shoot
- **Enter** = Restart after Game Over

## Project Structure

```
space-invaders/
├── public/
│   └── index.html        # Game (HTML5 Canvas + JS)
├── nginx.conf             # Nginx configuration
├── Dockerfile             # Docker build
├── docker-compose.yml     # Docker Compose
├── .gitlab-ci.yml         # GitLab CI/CD pipeline
└── README.md
```

## CI/CD Pipeline

- **build**: Build Docker image
- **deploy**: Deploy to server (auto on push to main)
- **down**: Stop services (manual trigger)
- **cleanup**: Clean Docker resources (manual trigger)
