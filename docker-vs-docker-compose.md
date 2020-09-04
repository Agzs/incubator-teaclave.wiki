
docker是一个供开发和运维人员开发，测试，部署和运行应用的容器平台。这种用linux container部署应用的方式叫容器化。

compose是一个用于运行和管理多个容器化应用的工具。

我们可以列出下列几项来进行二者对比：

1.docker是自动化构建镜像，并启动镜像。 docker compose是自动化编排容器。

2. docker是基于Dockerfile得到images,启动的时候是一个单独的container

3. docker-compose是基于docker-compose.yml,通常启动的时候是一个服务，这个服务通常由多个container共同组成，并且端口，配置等由docker-compose定义好。

4.两者都需要安装，但是要使用docker-compose，必须已经安装docker

dockerfile的作用是从无到有的构建镜像。它包含安装运行所需的环境、程序代码等。这个创建过程就是使用 dockerfile 来完成的。Dockerfile - 为 docker build 命令准备的，用于建立一个独立的 image ，在 docker-compose 里也可以用来实时 build 
docker-compose.yml - 为 docker-compose 准备的脚本，可以同时管理多个 container ，包括他们之间的关系、用官方 image 还是自己 build 、各种网络端口定义、储存空间定义等
