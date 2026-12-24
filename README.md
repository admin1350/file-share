# file-share
```yaml
services:
  gokapi:
    image: f0rc3/gokapi:latest
    container_name: gokapi
    environment:
      - TZ=Europe/Moscow
    ports:
      - "8082:53842"
    volumes:
      - ./data:/app/data
      - ./config:/app/config
    restart: unless-stopped
```
