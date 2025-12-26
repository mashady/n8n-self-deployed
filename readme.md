# How to Use ?
- in local environment ?

cp .env.local .env
docker-compose -f docker-compose.yml -f docker-compose.local.yml up -d

- in production ?

cp .env.prod .env
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
