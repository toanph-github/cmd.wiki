# Information

* `docker ps`
* `docker ps -a`
* `docker images`
* `docker volume ls`

# Run
* `sudo service docker start`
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
## 1. Install wsl on windown
https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-1---enable-the-windows-subsystem-for-linux

## 2. Create Folder wsl on D: drive
download https://drive.google.com/file/d/1dXRJ72S7PFdNbOwPlcgu4nk3p6thcoH_/view?usp=drive_link

## 3. Install Docker
* `sudo apt update`
* `sudo apt install docker.io -y`
* `sudo usermod -aG docker $USER`
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `docker-compose --version`

## Error

`sudo chmod 666 /var/run/docker.sock`

The steps to fix this are:

`sudo update-alternatives --config iptables`

Type number "1" and press Enter to select "iptables-legacy"

`sudo service docker start`








