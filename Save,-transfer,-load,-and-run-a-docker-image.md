**Run a spring boot project from docker**<br>
Get a spring boot project up and running properly.
Create a Dockerfile in the spring boot project root (same level as pom.xml).
Build a tagged docker image: ./mvnw install dockerfile:build
Note the **repository** and **tag** name: sudo docker image ls
Run the docker image: docker run -p 8080:8080 -t <repository_name>

**Save the image to transfer to another machine**<br>
On the machine with the original docker image, make a dir: mkdir some_dir
Give the new directory root permissions: chown root.root some_dir
Go into that directory: cd some_dir
Get an existing docker image ready for export: sudo docker save -o ./docker_image_name.tar <docker_**repository**:docker_**tag**>
Move the docker_image_name.tar file to a machine of your choice where docker is installed.
Load the docker_image_name.tar into docker: docker load -i /some_dir/docker_image_name.tar
Notice the repo name: sudo docker image ls
Run the loaded docker image: sudo docker run -p 8080:8080 -t springio/spring-boot-docker-test

 sudo chown root.root ./docker_saves

sudo docker load -i hello_world.tar
docker ls images
sudo docker images ls
sudo docker image ls
sudo docker run -p 8085:8085 -t springio/spring-boot-docker-test