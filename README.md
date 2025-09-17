# Docker NGINX Reverse Proxy

A production-ready NGINX reverse proxy setup using Docker with SSL/TLS support, subdomain routing, and comprehensive logging.

## Features

- **Reverse Proxy**: Routes traffic to different services based on domain/subdomain
- **SSL/TLS Support**: HTTPS with automatic HTTP to HTTPS redirection
- **Subdomain Routing**: Supports multiple subdomains (e.g., acadapp.ahmadmunib.top → localhost:3000)
- **Docker Containerized**: Easy deployment and scaling
- **Comprehensive Logging**: Access and error logs with proper rotation
- **Health Checks**: Built-in health endpoints for monitoring
- **Environment Configuration**: Flexible configuration via environment variables

## Prerequisites

- Docker and Docker Compose
- SSL certificates for your domain
- Domain name configured with DNS records pointing to your server

## Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd DockerNGINX
```

### 2. Configure Environment

Copy the example environment file and configure it:

```bash
cp .env.example .env
```

Edit the `.env` file with your configuration:

```bash
# Domain Configuration
DOMAIN=yourdomain.com
DOMAIN_ALIASES=www.yourdomain.com

# SSL Certificate Paths (relative to project root)
SSL_CERT_PATH=./nginx/ssl/cert.pem
SSL_KEY_PATH=./nginx/ssl/privKey.pem

# Other configurations
NGINX_PORT=80
NGINX_SSL_PORT=443
TZ=Asia/Muscat
```

### 3. Add SSL Certificates

Place your SSL certificates in the `nginx/ssl/` directory:

```bash
# Create ssl directory if it doesn't exist
mkdir -p nginx/ssl

# Copy your certificates
cp /path/to/your/certificate.pem nginx/ssl/cert.pem
cp /path/to/your/private.key nginx/ssl/privKey.pem
```

### 4. Configure NGINX

Edit the NGINX configuration files in `nginx/conf.d/` to match your setup:

- `default.conf`: Main configuration with SSL and proxy settings
- `nginx.conf`: Core NGINX configuration

### 5. Start the Services

```bash
# Start all services
docker compose up -d

# Check status
docker compose ps
```

### 6. Verify Setup

Check if NGINX is running:

```bash
# Health check
curl http://localhost/health

# Or visit your domain in a browser
https://yourdomain.com
```

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NGINX_PORT` | HTTP port | 80 |
| `NGINX_SSL_PORT` | HTTPS port | 443 |
| `NGINX_ENV` | Environment (development/production) | development |
| `TZ` | Timezone | Asia/Muscat |
| `DOMAIN` | Primary domain | - |
| `DOMAIN_ALIASES` | Additional domains (space-separated) | - |
| `SSL_CERT_PATH` | SSL certificate path | ./nginx/ssl/cert.pem |
| `SSL_KEY_PATH` | SSL private key path | ./nginx/ssl/privKey.pem |
| `LOG_LEVEL` | Logging level | warn |

### NGINX Configuration

The NGINX configuration is split into multiple files:

- **`nginx/nginx.conf`**: Main NGINX configuration with worker processes, events, and basic settings
- **`nginx/conf.d/default.conf`**: Server blocks, SSL configuration, and proxy settings
- **`nginx/conf.d/default.conf.template`**: Template file for environment variable substitution

### Adding New Subdomains

To add a new subdomain (e.g., `api.yourdomain.com`):

1. Add a new server block in `nginx/conf.d/default.conf`:

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.yourdomain.com;

    ssl_certificate     /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/privKey.pem;

    location / {
        proxy_pass http://localhost:8080;  # Your API service
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

2. Restart NGINX:

```bash
docker compose restart nginx
```

## SSL Certificate Management

### Using Let's Encrypt (Recommended)

For production, use Let's Encrypt for free SSL certificates:

```bash
# Install Certbot
sudo apt update
sudo apt install certbot

# Generate certificate
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# Copy certificates to project
sudo cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem nginx/ssl/cert.pem
sudo cp /etc/letsencrypt/live/yourdomain.com/privkey.pem nginx/ssl/privKey.pem
```

### Self-Signed Certificates (Development Only)

For development, you can create self-signed certificates:

```bash
# Generate self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/ssl/privKey.pem \
  -out nginx/ssl/cert.pem \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"
```

## Logging

### Access Logs

Access logs are stored in `logs/nginx/access.log` and include:
- Client IP address
- Timestamp
- Request method and URL
- Response status code
- Response size
- Referer and User-Agent

### Error Logs

Error logs are stored in `logs/nginx/error.log` and include:
- NGINX startup errors
- SSL certificate issues
- Proxy connection errors
- Configuration syntax errors

### Log Rotation

The setup includes basic log rotation. For production, consider implementing a more robust log rotation strategy using logrotate or external logging services.

## Monitoring

### Health Check Endpoints

- `http://localhost/health` - Basic health check
- `http://localhost/nginx_status` - NGINX status page (restricted to localhost)

### Container Monitoring

```bash
# View container logs
docker compose logs nginx

# View real-time logs
docker compose logs -f nginx

# Check container status
docker compose ps
```

## Troubleshooting

### Common Issues

1. **SSL Certificate Errors**
   ```
   [emerg] cannot load certificate "/etc/nginx/ssl/cert.pem"
   ```
   - Ensure SSL certificates exist in `nginx/ssl/`
   - Check file permissions
   - Verify paths in `.env` file

2. **Port Already in Use**
   ```
   Error: Port 80 is already allocated
   ```
   - Stop existing services using port 80/443
   - Check with `sudo lsof -i :80` and `sudo lsof -i :443`

3. **Proxy Connection Errors**
   ```
   [error] connect() failed (111: Connection refused)
   ```
   - Ensure backend services are running
   - Check proxy_pass configuration
   - Verify network connectivity

4. **Permission Issues**
   ```
   [emerg] open() "/var/log/nginx/error.log" failed (13: Permission denied)
   ```
   - Check directory permissions
   - Ensure logs directory exists and is writable

### Debug Commands

```bash
# Test NGINX configuration
docker compose exec nginx nginx -t

# Reload NGINX configuration
docker compose exec nginx nginx -s reload

# View container processes
docker compose top nginx

# Enter container shell
docker compose exec nginx sh
```

## Production Deployment

### Security Considerations

1. **Firewall Configuration**: Only open necessary ports (80, 443)
2. **SSL Configuration**: Use strong SSL ciphers and protocols
3. **Rate Limiting**: Implement rate limiting to prevent abuse
4. **Security Headers**: Add security headers (CSP, XSS Protection, etc.)
5. **Fail2Ban**: Consider using Fail2Ban for brute force protection

### Performance Optimization

1. **Caching**: Enable NGINX caching for static assets
2. **Gzip Compression**: Enable compression for text-based assets
3. **Worker Processes**: Optimize worker processes based on CPU cores
4. **Keepalive**: Configure keepalive timeouts
5. **CDN**: Consider using a CDN for static assets

### Backup Strategy

1. **Configuration Backup**: Regular backup of NGINX configuration files
2. **SSL Certificate Backup**: Backup SSL certificates and private keys
3. **Log Backup**: Implement log rotation and archival
4. **Database Backup**: If using database-backed services

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Support

For issues and questions:
1. Check the troubleshooting section
2. Review the logs in `logs/nginx/`
3. Open an issue in the repository

---

**Note**: This setup is designed for production use but should be tested in a staging environment before deploying to production.
