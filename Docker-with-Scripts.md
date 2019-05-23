1. Copy a folder called /tmp/conf to /tmp/backup:

  `$ cp -avr ~/tmp/conf/ ~/tmp/backup`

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

6. delete an image

`docker image rmi -f image_ID`

## Install Nvidia-docker error:

xu20@ip-172-31-60-10:~$ sudo apt-get install -y nvidia-docker2
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 nvidia-docker2 : Depends: docker-ce (= 5:18.09.6~3-0~ubuntu-bionic) but it is not installable or
                           docker-ee (= 5:18.09.6~3-0~ubuntu-bionic) but it is not installable
E: Unable to correct problems, you have held broken packages.