# Information

* `docker ps`
* `docker ps -a`
* `docker images`
* `docker volume ls`

# Run
* `sudo dockerd`
* `docker-compose up`
* `docker run -d --name my_container -p 8080:80 my_image`

# Stop container

* `docker stop abcdef123456`
* `docker stop $(docker ps -q)`

# Remove

* `docker rmi image_id`
* `docker image prune -a -f`
* `docker volume prune -a -f`
* `docker container prune`
