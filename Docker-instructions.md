1) Access the code to run bgexplorer-demo

git clone https://github.com/bloer/bgexplorer-demo.git

cd bgexplorer-demo

git checkout feature/docker

2) Build a docker image of the background explorer app and the mongodb, do from terminal 

i) export BGEXPLORER_PORT=5080 (any port number you want to choose, that will be mapped to 5000)

ii) docker compose build

iii) docker compose up

iv) docker ps (to see if the containers are created and running)

 3) Access the background explorer web interface, 

i) Visit https://localhost:5080 (in your browser).

 Build model, import data and so on from the web interface.

4) Go to bgexplorer-demo directory, and access from within the containers where information is written.

docker compose exec mongo sh

cd /data/db

docker compose exec mongo sh

/var/log

5) To stop  running the Background explorer (and the mongodb) containers, go back to the directory of location of  Dockerfile (and docker-compose.yml) and do    docker compose down

To do:

1) Migration of database  and running from docker 

2) Multiple databases and bgexplorer instances in a single docker image