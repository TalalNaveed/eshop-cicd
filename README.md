# eShopOnContainers CI/CD (Week 14)

GitHub Actions CI pipeline that builds and pushes each eShop microservice image to Docker Hub.

- `.github/workflows/composite/build-push/action.yml` — reusable composite build+push action
- `.github/workflows/<service>.yml` — per-service build workflows (trigger on push / PR / manual dispatch)

Secrets required: `DOCKER_HUB_USERNAME`, `DOCKER_HUB_TOKEN`.
