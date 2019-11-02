## About Markdown

*https://guides.github.com/features/mastering-markdown/*

======================================================================================================================
## About bootup

*https://electronics.stackexchange.com/questions/224156/how-does-a-microcontroller-boot-and-startup-step-by-step*

## About Docker
# Use Docker

### Img source: 
https://hub.docker.com/u/stronglytyped/

### Create and run container
Command: 
docker run -ti --rm -v /tmp/alma:/alma stronglytyped/arm-none-eabi-gcc execute_test_in_docker.sh

### -ti --rm -v /tmp/alma:/alma
These are the parameters which tell, how the container should behave. Parameters should be placed before image name ( in this case, image name is: stronglytyped/arm-none-eabi-gcc )

-ti: Use terminal 
--rm: Make cleanup, after container has been shut down
-v: Mount /tmp/alma as /alma in container



### execute_test_in_docker.sh:
This is the shell command we would like to execute in container. Should be placed before image name ( in this case, image name is: stronglytyped/arm-none-eabi-gcc )

### Install docker ( Docker CE )
https://docs.docker.com/v17.09/engine/installation/linux/docker-ce/ubuntu/
======================================================================================================================