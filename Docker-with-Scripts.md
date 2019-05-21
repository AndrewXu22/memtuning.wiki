1. Copy a folder called /tmp/conf to /tmp/backup:

  `$ cp -avr /tmp/conf/ /tmp/backup`

2. Delete a folder called /tmp/conf

  `$ rm -r /tmp/conf/ /tmp/backup`

3. Delete all images with none tag:

`docker rmi -f $(docker images --filter "dangling=true" -q --no-trunc)`

3. Get access to docker daemon

'docker login'

name:hailu pwd: x...03..


when get the following error in run "docker run..."

`docker: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post http://%2Fvar%2Frun%2Fdocker.sock/v1.26/containers/create: dial unix /var/run/docker.sock: connect: permission denied.
See 'docker run --help'.`

Try to get the docker user access with 