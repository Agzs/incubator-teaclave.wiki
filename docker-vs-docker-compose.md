### 简介
- docker是一个供开发和运维人员开发，测试，部署和运行应用的容器平台
- docker-compose是一个用于运行和管理多个容器化应用的工具

### 综合对比

1. docker自动化构建、启动镜像；docker-compose是自动化编排容器

2. docker是基于Dockerfile得到images，启动的时候是一个单独的container

3. docker-compose是基于`docker-compose.yml`, 通常启动的时候是一个服务，这个服务通常由多个container共同组成，并且端口，配置等由docker-compose定义

### 文件对比
- Dockerfile: 用于`docker build` 命令，建立一个独立的 image，在 docker-compose 里也可以用来实时 build 
- docker-compose.yml: `docker-compose`的脚本，可以同时管理多个`container`，包括他们之间的关系、用官方`image`还是自己 build 、各种网络端口定义、储存空间定义等

### 小结
- Docker是容器技术的核心、基础
- Docker-Compose是一个基于Docker的**单主机**容器编排工具
- Docker-Swarm（已经被抛弃）和Kubernetes是基于Dcoker的**跨主机**的容器管理平台