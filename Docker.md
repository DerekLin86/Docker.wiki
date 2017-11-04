# Command Bank
* Create a container
> `docker run -it --name fedora_devel --privileged --workdir=/GIT_POOL -v /Users/DerekLin/docker_mount:/GIT_POOL --hostname=fedora_devel fedora bash `
* Start the container
> `docker start fedora_devel`
* Execute the container
> `docker exec -it fedora_devel bash`
* Export ports range
> `docker run -it --name fedora_devel --privileged --workdir=/GIT_POOL -v /Users/DerekLin/docker_mount:/GIT_POOL --hostname=fedora_devel -p 8080:8080 fedora bash `