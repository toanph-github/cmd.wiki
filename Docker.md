# Information

* `docker ps`
* `docker ps -a`
* `docker images`

# Stop container

* `docker stop abcdef123456`
* `docker stop $(docker ps -q)`

# Remove Images

* docker rmi image_id
* docker rmi -f $(docker images -q)
