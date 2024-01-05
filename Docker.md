# Information

* `docker ps`
* `docker ps -a`
* `docker images`

# Run
* `docker-compose up`
* `docker run -d --name my_container -p 8080:80 my_image`

# Stop container

* `docker stop abcdef123456`
* `docker stop $(docker ps -q)`

# Remove Images

* docker rmi image_id
* docker rmi -f $(docker images -q)
