### On the Source Server:  
**Commit the container to an image:**  
   `docker commit [CONTAINER_ID_OR_NAME] [new_image_name]`  
**Save the newly created image:**  
   `docker save -o [path_to_save]/[image_name].tar [image_name]`  
**Transfer the Tar file to the New Server:**   
   `scp ~/my_container_image.tar [user]@[destination_server_ip]:/path/to/destination`  

### On the Destination Server:  
**Load the Image from the Tar file:**  
    `docker load -i /path/to/[image_name].tar`  
**Create a New Container from the Image:**  
    ‍`docker run -d [other_options] [image_name]`  

## Note:  
This process does not migrate the volumes or networks the container may use. If your container uses named volumes or custom networks, you will need to manually create and configure these on the new server before running the new container.

This method is suitable for simple migrations. For more complex applications, consider using Docker Compose to manage your application stack, making migration easier by defining your application services, networks, and volumes in a docker-compose.yml file.