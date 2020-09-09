### 前提条件
已经在Ubuntu安装了SGX的Driver、PSW和SDK，安装目录为`/opt/intel/`

### 需要修改环境变量的情况

#### 情况1
如果SDK安装在了自定义的路径下，由于Makefile默认的SDK路径是在opt/intel/sgxsdk，所以在编译代码时，Makefile里的SDK路径要修改为安装的路径。

#### 情况2
安装完成时，编译运行代码报错
```
Please use the correct uRTS library from PSW package.
Error: Unexpected error occurred.
```
参考[Issue 47](https://github.com/intel/linux-sgx/issues/47)，这是因为：编译时没有使用正确的PSW提供的libsgx_urts.so文件。
这个文件不是`opt/intel/sgxsdk`下的同名文件，应该是PSW提供的。所以要添加这个库所在的路径：`/usr/lib/x86_64-linux-gnu`。(其实上述路径是软链接所在的目录，链接到`/opt/intel/sgx-aesm-service/aesm/`下的库文件)

解决方法：
```
sudo gedit ~/.bashrc

# 在文件末尾添加以下代码，保存退出
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH

# 查看环境变量
echo $LD_LIBRARY_PATH
```

#### 情况3
在模拟模式下编译，可能会出现以下错误。
```
libsgx_urts_sim.so:cannot open sharedobject file: No such file or directory
```
上述错误也是库文件路径的问题，因为处于模拟模式，所以只需要添加SDK下的库文件路径即可。`libsgx_urts_sim.so`在`opt/intel/sgxsdk/lib64`目录下。

解决方法：
```
# 在bashrc文件里添加以下语句
export LD_LIBRARY_PATH= opt/intel/sgxsdk/lib64:$LD_LIBRARY_PATH
```
此外，由于`opt/intel/sgxsdk`下的文件不可修改，所以这里可以将sgxsdk文件夹复制到其它路径下，进行代码的编辑与测试。