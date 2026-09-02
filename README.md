# lkovaricv CV Docker Container

László Kővári's CV. in docker image, published to Docker Hub

## Usage

### From Docker Hub:

- install the docker on your local machine
- execute the `docker pull lkovari/lkcv:latest`
- run the `docker run --name lkovari-lkcv -p 1965:80 lkovari/lkcv:latest`
- in your browser navigate the `http://localhost:1965`

## Update on Docker Hub

Image: `lkovari/lkcv:latest`

### GitHub Actions (preferred)

Push to `main`. The `.github/workflows/.docker-publish.yml` workflow builds for `linux/amd64` and `linux/arm64` and pushes `lkovari/lkcv:latest`.

Repo secrets required:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN` (Docker Hub access token, not the account password)

### Local

```bash
docker login
docker buildx build --platform linux/amd64,linux/arm64 -t lkovari/lkcv:latest --push .
```

Single platform:

```bash
docker build -t lkovari/lkcv:latest .
docker push lkovari/lkcv:latest
```
