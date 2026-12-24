# chat-app
a chat server system, enabling users to join chat rooms, send messages, and access chat history.

## Requirements

- Docker

## Getting Started

### Clone Repository
```bash
git clone https://github.com/omoniyi24/chat-app.git
cd chat-app
```

To get started with the chat application, follow these steps:

### 1. Start Services with Docker Compose

Run the following command to start both the chat application and RabbitMQ:
```bash
docker-compose up -d
```
This command starts all services defined in docker-compose.yml. 
The service uses an H2 Database for development purpose.

The chat application is accessible at http://localhost:8080, and RabbitMQ management interface is available at http://localhost:15672.