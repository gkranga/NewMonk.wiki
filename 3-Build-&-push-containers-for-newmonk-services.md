Open the ubuntu terminal:
1) cd to directory where you have cloned the git repo in step 1
2) cd <clone directory>/Newmonk/containers/
3) cd appcontainer
4) sudo docker build -t <dockerhub userid>/newmonkapp .
3) cd mysqlcontainer
4) sudo docker build -t <dockerhub userid>/newmonkmysql .
3) cd eccontainer
4) sudo docker build -t <dockerhub userid>/newmonkecl .
3) cd rediscontainer
4) sudo docker build -t <dockerhub userid>/newmonkredis .

use the format of the command to run each of the containers

5) sudo docker run -d -p 80:80 <dockerhub userid>/newmonkapp
  a) get into the container with docker exec -ti <conbtainerid> bash
  b) check the contents of the application
  c) Open the browser and connect to http://localhost:80 and see if you are getting nginx page
  d) browse thru the application folder and verify the app contents

6) sudo docker run -d -p 9200:9200 -p 5601:5601 <dockerhub userid>/newmonkecl
  a) fix any issues 
sudo docker run -d -e MYSQL_ROOT_PASSWORD=ranga123 <dockerhub userid>/newmonkmysql
