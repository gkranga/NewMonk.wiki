On your Ubuntu desktop run the following commands:
run the following command on the console:

`sudo apt install -y docker.io`

run the following command to run the container which has all the necessary environment built in to perform the exercises. To understand the details of what is in the environment study the corresponding dockerfile on Dockerhub.

`sudo docker run -tid gkranga/rangaubuntu1`

validate if the container is running with the command:

`sudo docker ps`

from the above command output copy the `container ID` and run the following command to get into the container

`sudo docker exec -ti <container ID> bash`

Do not kill this container until you finish your labs.

Open another terminal of Ubuntu and perform the following:
1) create directory in any location
2) within the directory created above, clone the git https://github.com/gkranga/NewMonk.git

