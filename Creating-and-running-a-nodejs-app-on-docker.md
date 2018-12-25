Firstly, you need to install docker to your machine and then you will create a Docker image with a `Dockerfile` inside of your nodejs app. Finally, you can run your Docker image.

# Install Docker

## Ubuntu
* [Please follow instructions to install docker on Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce)

## Windows
* [Please follow instructions to install docker on Windows](https://docs.docker.com/docker-for-windows/install/#install-docker-for-windows-desktop-app) (By the way, you don't need to register in order to create or run docker images after installation.)

If you are using Ubuntu Bash on Windows, you need make some changes since Ubuntu Bash can not able to connect to Docker daemon. Please follow instructions mentioned on [this blog post](https://medium.com/@sebagomez/installing-the-docker-client-on-ubuntus-windows-subsystem-for-linux-612b392a44c4).

## Creating and running your nodejs app
* [nodejs docker app tutorial](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)

## Testing your app
![Docker images](https://cdn.pbrd.co/images/HTmJ8OE.png)

As you may notice image file is too large. Therefore, for production scenarios alphine version should be considered. Furthermore, you can check optimized pre-built official images from here: [https://hub.docker.com/](https://hub.docker.com/)

![Docker sample](https://cdn.pbrd.co/images/HTmw0hf.png)