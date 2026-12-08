# DOCKER
## INSTALL
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

## COMMAND
```
docker pull node:24-alpine
docker compose run --rm --no-deps \
  -v "$(pwd)/src:/app/src:ro" \
  -v "$(pwd)/prisma:/app/prisma:ro" \
  SERVICE_NAME npm run db:seed

docker compose up --build -d
docker compose up --force-recreate -d
docker compose up -d
docker compose restart
docker compose pull && docker compose build --pull && docker compose up -d
docker compose ps

docker compose down
docker compose down -v
docker compose logs -f service_name
docker compose stop
docker compose -p service_name down -v

docker ps -a
docker logs -f container_name
docker exec -it

docker stop container_name
docker start container_name
docker restart container_name

docker system prune
docker stats
docker volume ls
docker inspect container_name

docker compose exec -T service_name sh -c 'cd /app && tar czf - uploads' > uploads.tgz
docker system df
docker images
docker image prune -a
docker builder prune -a
```

## DB BACKUP
```
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > db-backup.sql
cat db-backup.sql | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"'

docker compose exec -T mysql sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' > db-backup.sql
cat db-backup.sql | docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'

docker compose exec -T mongo sh -c 'mongodump --archive --gzip' > db-backup.archive.gz
docker compose exec -T mongo sh -c 'mongodump -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive --gzip' > db-backup.archive.gz
cat db-backup.archive.gz | docker compose exec -T mongo sh -c 'mongorestore --archive --gzip'
```

## INSTALL BUILDX
```
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-buildx-plugin

docker buildx version
echo 'export DOCKER_BUILDKIT=1' >> ~/.bashrc
source ~/.bashrc
```

## SETUP K3s NO PASS
```
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
```

## K3s COMMAND
```
sudo k3s kubectl get pods -A
sudo k3s kubectl logs <nama-pod> -n <nama-namespace>
```
