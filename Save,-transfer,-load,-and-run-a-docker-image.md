**Run a spring boot project from docker**<br>
Get a spring boot project up and running properly.<br>
Create a Dockerfile in the spring boot project root (same level as pom.xml).<br>
Build a tagged docker image: ./mvnw install dockerfile:build<br>
Note the **repository** and **tag** name: sudo docker image ls<br>
Run the docker image: docker run -p 8080:8080 -t <repository_name><p>

**Save the image to transfer to another machine**<br>
On the machine with the original docker image, make a dir: mkdir some_dir<br>
Give the new directory root permissions: chown root.root some_dir<br>
Go into that directory: cd some_dir<br>
Get an existing docker image ready for export: sudo docker save -o ./docker_image_name.tar <docker_**repository**:docker_**tag**><br>
Move the docker_image_name.tar file to a machine of your choice where docker is installed.<br>
Load the docker_image_name.tar into docker: docker load -i /some_dir/docker_image_name.tar<br>
Notice the repo name: sudo docker image ls<br>
Run the loaded docker image: sudo docker run -p 8080:8080 -t springio/spring-boot-docker-test<p>