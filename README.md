# Laravel 10 API Docker Development Environment

This repository provides a ready-to-use Docker container setup for developing Laravel 10 API projects. It is designed to help developers quickly start working in a consistent and isolated development environment, without the hassle of manual configuration.

## Features

- **Laravel 10**: Pre-configured for Laravel 10 API development.
- **Dockerized**: All services run in containers for easy setup and teardown.
- **PHP 8.2 FPM (Alpine)**: Lightweight and fast PHP runtime.
- **Nginx**: Serves your Laravel application efficiently.
- **PostgreSQL**: Default database connection (can be customized).
- **Redis**: For queue, cache, and session drivers.
- **Supervisor**: Manages Laravel queue workers.
- **Hot Reload**: Code changes are reflected immediately via volume mounts.
- **Makefile**: Common development commands for convenience.

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)

### Quick Start

1. **Clone the repository:**
	```bash
	git clone https://github.com/chamodrandeni/sample-docker-continer-for-laravel-10.git
	cd sample-docker-continer-for-laravel-10/docker-for-Laravel
	```

2. **Start the containers:**
	```bash
	make up
	```

3. **Create a new Laravel project (if needed):**
	```bash
	make app
	```

4. **Generate the application key:**
	```bash
	make key
	```

5. **Access the application:**
	- Open your browser and go to [http://localhost:8002](http://localhost:8002) (or the port you set in `.env`).

### Useful Commands

- `make up` - Start containers in detached mode
- `make up-f` - Start containers in foreground
- `make down` - Stop and remove containers
- `make shell` - Open a shell in the app container as www-data
- `make logs` - View all logs
- `make logs-app` - View Laravel app logs
- `make logs-nginx` - View Nginx logs
- `make migrate` - Run Laravel migrations

## Configuration

- Edit environment variables in `docker-for-Laravel/envs/app.env` for the app container.
- Edit `docker-for-Laravel/.env` for Docker Compose and Nginx port settings.
- Nginx config: `docker-for-Laravel/nginx/default.conf`
- Supervisor config: `docker-for-Laravel/dockerfiles/supervisor/`

## Folder Structure

- `docker-for-Laravel/` - Docker, Nginx, Supervisor, and environment configs
- `src/` - Your Laravel application code (mounted as a volume)

## Notes

- This setup is intended for **development only**. Do not use in production without proper adjustments.
- PostgreSQL and Redis must be available on your host or configured as additional containers.
- Default ports and credentials can be changed in the `.env` and `app.env` files.

## Contributing

Feel free to fork this repository and submit pull requests to improve or fix issues.

## License

MIT License. See [LICENSE](LICENSE) for details.
