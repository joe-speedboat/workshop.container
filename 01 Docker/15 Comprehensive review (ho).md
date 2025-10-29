# Comprehensive review
TIME: 20 min - 40 min

To see if we did understand what we learned today, we deploy a multi container application

This is a classic Docker application deployment with persistent storage and two containers
```bash
# Create directory for database storage
mkdir database

# Start PostgreSQL database container (using current stable version)
docker run -d --restart unless-stopped --name db \
  -e POSTGRES_DB=wiki \
  -e POSTGRES_PASSWORD=wikijsrocks \
  -e POSTGRES_USER=wikijs \
  -v $PWD/database:/var/lib/postgresql/data \
  postgres:15-alpine

# Start Wiki.js application container (using current version)
docker run -d -p 80:3000 --restart unless-stopped --name wiki \
  --link db:db \
  -e DB_TYPE=postgres \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  -e DB_USER=wikijs \
  -e DB_PASS=wikijsrocks \
  -e DB_NAME=wiki \
  requarks/wiki:2

# Alternative: Using Docker network (modern approach, replaces --link)
# docker network create wiki-network
# docker run -d --restart unless-stopped --name db --network wiki-network ...
# docker run -d -p 80:3000 --restart unless-stopped --name wiki --network wiki-network ...
```
 
## Exercise
*  Read the [documentation](https://docs.requarks.io/install/docker) of wikijs Docker setup
	* Setup a mariadb with docker
	* Setup a wikijs that connects to this service
	* write some content into the wiki
* stop the containers
* remove the containers
* deploy the application again
* verify if you can access the content again

## Addon
* Pack the db directory content into a tar.gz and move it to your desktop
* Note the comands you used to deploy the wikijs with mariadb in a save place
* Restore the VM snapshot of your docker node
* Install docker
* Unpack your archive
* Start the containers
* Verify the content

## Docker Automation Hero
Look at the wikijs page mentioned above and try to get the application up and running with `docker compose` (or `docker-compose` for legacy installations).

Example docker-compose.yml:
```yaml
version: '3.8'
services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: wiki
      POSTGRES_PASSWORD: wikijsrocks
      POSTGRES_USER: wikijs
    volumes:
      - ./database:/var/lib/postgresql/data
    restart: unless-stopped

  wiki:
    image: requarks/wiki:2
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: wikijs
      DB_PASS: wikijsrocks
      DB_NAME: wiki
    ports:
      - "80:3000"
    restart: unless-stopped
```

Deploy with: `docker compose up -d`
<!--stackedit_data:
eyJoaXN0b3J5IjpbMTA3ODEyMzI1M119
-->