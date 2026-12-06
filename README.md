# spring-boot mysql jwt security react [![CI](https://github.com/daggerok/spring-boot-jpa-react-jwt-auth-app/workflows/CI/badge.svg)](https://github.com/daggerok/spring-boot-jpa-react-jwt-auth-app/actions?query=workflow%3ACI)

## Build and run

Old project, built on its own era versions (no upgrades): JDK 8 (Spring Boot 2.2, Maven wrapper included), Node 13 (react-scripts 1.1.5, same as `polling-app-client/Dockerfile`), MySQL 8.

```bash
# server (needs MySQL, see below)
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)   # macOS; on Linux point it to any JDK 8
( cd polling-app-server && ./mvnw -B package )      # no tests in this module

# client: Node 13 (any newer Node needs NODE_OPTIONS=--openssl-legacy-provider)
( cd polling-app-client && npm install -E && npm run build )   # npm ci does not work, the lock file is out of sync

# everything with Docker (db, server on :8080, client on :80)
docker compose build && docker compose up -d
docker compose down -v
```

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml): server (JDK 8), client (Node 13), docker compose build and start.
Spring Boot MySQL JPA Backend | React Frontend | JWT Secured App

1. get
    ```bash
    git clone ... ; cd ...
    ```
1. build and run
    ```bash
    docker-compose up --build --force-recreate
    ```
1. open http://127.0.0.1:80/
1. sign up
1. sign in
1. create pool
1. vote
1. cleanup
```bash
docker-compose down -v --remove-orphans 
```

[YouTube: How to Work with Various Kubernetes Objects to Host a Spring Boot App](https://www.youtube.com/watch?v=V2FQuFGrmXQ)
