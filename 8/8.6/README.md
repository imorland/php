docker build . --file 8/8.6/Dockerfile.apache --tag ianmgg/php86:latest
docker build . --file 8/8.6/Dockerfile.cli --tag ianmgg/php86:cli
docker build . --file 8/8.6/Dockerfile.apache.dev --tag ianmgg/php86:dev

### Buildx

```
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    --file 8/8.6/Dockerfile.apache \
    --tag ianmgg/php86:latest \
    --push .
```
