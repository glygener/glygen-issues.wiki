This page explains how to setup and run the GLYCAM container to generate 3D images for glycans and glycoproteins.

## Prerequisites
The following software and tools need to be installed on your system:
- [BASH](https://en.wikipedia.org/wiki/Bash_(Unix_shell)). This is usually preinstalled in all Linux variants and
MacOS.
- [Git](https://git-scm.com/install/)
- [Docker Engine](https://docs.docker.com/engine/install/). Version: >=v28 is preferred so that docker compose is available. You can check the docker version with:
```Bash 
docker version
```
- Docker compose. Can be installed separately or comes with Docker Engine >=v28. You can test if its available with:
```Bash 
docker compose version
```

Ensure that your user has access to docker. This can be tested with the following command that will list all containers:
```Bash 
docker ps
```
If an error is shown that docker can not connect to the socket make sure the docker service is running with the following command (or contact your admin):
```Bash 
sudo systemctl start docker
```

If an error is shown that you do not have permission to use docker make sure that your user is added to the docker user group. This can be done with the following commands (or contact your admin):
```Bash 
sudo groupadd docker
sudo usermod -aG docker $USER
```
The first command might fail if the group already exists. It may also be required that you logout and login again to make these changes active.

## Install the GLYCAM container

- Clone the [GLYCAM delegator docker repository](https://github.com/GLYCAM-Web/GLYCAM_Delegator_Docker.git)
```
git clone https://github.com/GLYCAM-Web/GLYCAM_Delegator_Docker.git 
```
- Run the install command in the cloned repository folder:
```
cd GLYCAM_Delegator_Docker
./Install.bash
```

