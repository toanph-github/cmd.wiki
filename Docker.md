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

* `docker rm -vf $(docker ps -aq)`
* `docker rmi -f $(docker images -aq)`
* `docker volume prune -a -f`

# Install
https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-1---enable-the-windows-subsystem-for-linux





