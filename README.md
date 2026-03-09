# Dockerized Node.js Server

A simple, containerized Node.js Express server with health checks and multiple API endpoints.

## Features

- Express.js server
- Docker containerization
- Health check endpoint
- Multiple API routes
- Docker Compose for easy orchestration
- Alpine-based lightweight image

## Project Structure

```
.
├── server.js           # Main application file
├── package.json        # Node.js dependencies
├── Dockerfile          # Docker image configuration
├── docker-compose.yml  # Docker Compose configuration
├── .dockerignore       # Files to exclude from Docker build
└── README.md          # This file
```

## Quick Start

### Using Docker Compose (Recommended)

```bash
# Build and start the container
docker-compose up -d

# Stop the container
docker-compose down
```

### Using Docker CLI

```bash
# Build the image
docker build -t nodejs-docker-server .

# Run the container
docker run -d -p 3000:3000 --name nodejs-server nodejs-docker-server

# Stop the container
docker stop nodejs-server

# Remove the container
docker rm nodejs-server
```

### Running Locally (without Docker)

```bash
# Install dependencies
npm install

# Start the server
npm start
```

## API Endpoints

### 1. Root Endpoint
```
GET /
```
Returns a welcome message with current timestamp.

**Response:**
```json
{
  "message": "Welcome to the Docker Node.js Server!",
  "timestamp": "2026-03-09T10:30:45.123Z",
  "environment": "development"
}
```

### 2. Health Check
```
GET /health
```
Returns server health status.

**Response:**
```json
{
  "status": "healthy",
  "uptime": 123.456
}
```

### 3. Server Info
```
GET /api/info
```
Returns server configuration and environment information.

**Response:**
```json
{
  "name": "nodejs-docker-server",
  "version": "1.0.0",
  "platform": "linux",
  "nodeVersion": "v18.x.x"
}
```

### 4. Echo Endpoint
```
POST /api/echo
```
Echo back the request body.

**Request:**
```json
{
  "message": "Hello"
}
```

**Response:**
```json
{
  "echo": {
    "message": "Hello"
  }
}
```

## Testing

### Using curl

```bash
# Test root endpoint
curl http://localhost:3000/

# Test health endpoint
curl http://localhost:3000/health

# Test info endpoint
curl http://localhost:3000/api/info

# Test echo endpoint
curl -X POST http://localhost:3000/api/echo \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello Docker"}'
```

### Using Docker

```bash
# Check container logs
docker logs nodejs-server

# Execute command in running container
docker exec nodejs-server npm --version

# Access container shell
docker exec -it nodejs-server sh
```

## Configuration

### Environment Variables

- `PORT`: Server port (default: 3000)
- `NODE_ENV`: Environment mode (development/production)

### Modifying the Server

Edit `server.js` to add custom routes or functionality, then rebuild:

```bash
docker-compose up -d --build
```

## Docker Image Details

- **Base Image**: Node.js 18 Alpine (lightweight ~150MB)
- **Exposed Port**: 3000
- **Health Check**: Enabled, checks `/health` endpoint every 30 seconds
- **Dependencies**: Express.js

## Files Explanation

| File | Purpose |
|------|---------|
| `server.js` | Main application with Express routes |
| `package.json` | Node.js project metadata and dependencies |
| `Dockerfile` | Instructions to build the Docker image |
| `docker-compose.yml` | Orchestration configuration |
| `.dockerignore` | Files excluded from Docker context |

## Troubleshooting

### Port Already in Use
If port 3000 is already in use, modify the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "8000:3000"  # Map container port 3000 to host port 8000
```

### Container Won't Start
Check logs:
```bash
docker logs nodejs-server
```

### Rebuild After Code Changes
```bash
docker-compose up -d --build
```

## Docker Command Reference

Below is a convenience list of common Docker operations you may use during development or deployment:

```bash
# build image from Dockerfile in current directory
docker build -t nodejs-docker-server .

# run container interactively (attach shell)
docker run -it --rm -p 3000:3000 --name nodejs-server nodejs-docker-server sh

# run container in detached mode
docker run -d -p 3000:3000 --name nodejs-server nodejs-docker-server

# view running containers
docker ps

# view all containers (including stopped)
docker ps -a

# stop a running container
docker stop nodejs-server

# remove a container
docker rm nodejs-server

# remove an image
docker rmi nodejs-docker-server

# see container logs
docker logs nodejs-server

# exec command inside a running container
docker exec -it nodejs-server sh

# copy files from container to host
docker cp nodejs-server:/app/log.txt ./

# build and tag for push
docker build -t yourusername/nodejs-docker-server:latest .

# login to Docker registry
docker login

# push image to Docker Hub
docker push yourusername/nodejs-docker-server:latest

# pull image from registry
docker pull yourusername/nodejs-docker-server:latest

# prune unused images and containers
docker system prune -a
```

Additional compose commands:

```bash
# start services defined in docker-compose.yml
docker-compose up -d

# rebuild services
docker-compose up -d --build

# stop and remove containers
docker-compose down

# view compose logs
docker-compose logs -f

# run one-off command
docker-compose run --rm nodejs-server sh
```

## Performance Tips

- Image uses Alpine Linux for minimal size
- Multi-stage build can be added for further optimization
- Health checks ensure container restarts if unhealthy
- Production-only npm install (no dev dependencies)

## Next Steps

- Add environment configuration files
- Implement database connectivity
- Add authentication/authorization
- Set up CI/CD pipeline
- Add logging and monitoring
- Create additional services in docker-compose.yml

## License

ISC
