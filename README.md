# Nginx Reverse Proxy Lab

This project demonstrates how Nginx can be configured as a reverse proxy in front of backend applications running on different ports.

## Lessons Learned

- Learned how reverse proxy architecture works
- Learned how Nginx forwards traffic to backend services
- Learned how HTTPS and SSL certificates are configured
- Learned how to debug configuration and port issues
- Learned how server processes occupy terminal sessions

Configured Nginx as a reverse proxy for backend applications, including HTTPS setup, security headers, gzip compression, rate limiting, caching, custom error pages, logging, and upstream load balancing.
 # Nginx Reverse Proxy Lab

## Project Overview
This project demonstrates Nginx as a reverse proxy for Python backend apps with load balancing and HTTPS.

## Features
- Reverse proxy
- Upstream load balancing
- HTTPS (self-signed)
- Security headers
- Gzip compression
- Rate limiting
- Static file caching
- Access and error logging
- Custom error pages

## Architecture
![Architecture](architecture/architecture_diagram.png)

## Commands Used
- sudo nginx -t
- sudo service nginx reload
- tail -f /var/log/nginx/access.log
- python3 app.py
- python3 app2.py

## Screenshots
Screenshots folder contains HTTP/HTTPS tests, Nginx logs, and backend terminal outputs.

## Lessons Learned
- Reverse proxy and upstream load balancing concepts
- HTTPS and self-signed certificate setup
- Nginx debugging and logs
- Rate limiting, caching, security headers
