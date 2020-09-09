相关操作有许多，本次采用的是git命令行操作，具体如下：
```
git remote add dev https://github.com/apache/incubator-teaclave.git

git fetch dev

git merge dev/master master

git push origin master
```