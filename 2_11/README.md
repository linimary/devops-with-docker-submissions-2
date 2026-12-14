For this exercise, I created a containerized development environment for my movie watchlist project:

https://github.com/linimary/movie-watchlist

I configured a web service (python:3.12-alpine). It runs the backend (app.py) and serves index.html. I bind-mounted the local project directory (.:/app) into the container so changes to the HTML template take effect immediately on browser refresh without rebuilding an image. Also added a redis service (redis:alpine) which runs on the same network (REDIS_HOST=redis) to cache the search results for 24 hours. I added a persistent SQLite volume (sqlite-data:/data) which stores the database file (/data/watchlist.db) in a Docker-managed volume so saved movies persist across "docker compose down" and "docker compose up".