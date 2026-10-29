## Development workflow

```sh
docker compose up -d --build
docker compose exec mcp python -m unittest discover -s tests
```

Tests use fake CLAP and caption models and real ffmpeg, so they run in the MCP image
without the model weights being loaded.
