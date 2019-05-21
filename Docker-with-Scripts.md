1. Copy a folder called /tmp/conf to /tmp/backup:

  `$ cp -avr /tmp/conf/ /tmp/backup`

2. Delete a folder called /tmp/conf

  `$ rm -r /tmp/conf/ /tmp/backup`

## Docker:

1. Delete all images with none tag:

`docker rmi -f $(docker images --filter "dangling=true" -q --no-trunc)`

2. Pull an image:

`docker image pull alpine`

3. Create a new image from Dockerfile:

`docker image build -t hello:v0.2 .`

4. Run a container with new image:

`docker container run hello:v0.2`

5. Get access to docker daemon

'docker login'

name:hailu pwd: x...03..


