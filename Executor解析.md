## Function Executors

函数执行器是FaaS([Function as a Service](https://www.jianshu.com/p/6e86c42f85bd))平台的核心组件之一，用于运行用户自定义的函数。

`Teaclave`致力于提供安全、可靠、通用的函数执行器，来保证计算过程中安全敏感数据的机密性，并支持不同语言自定义编写函数。

目前，`Teaclave`提供两种函数执行器：`原生函数`和`Python函数`。

### Builtin Executor

`Teaclave`静态编译了许多有用的内建函数, 这些内建函数使用`Rust`语言实现，可以提供更好的（原生）性能。

这些以`builtin`为前缀名的内建函数，在*built-in executor*中有选择的被编译。

用户可以通过名称有选择地调用这些内建函数。

`Builtin Executor`的函数调用请求在相应的内建函数中进行实现。

目前，`Teaclave`支持以下内建函数：
  - `builtin-echo`: 返回输入参数
  - `builtin-gbdt-train`: 使用输入数据训练[GBDT模型](https://zhuanlan.zhihu.com/p/30339807)
  - `builtin-gbdt-predict`: 使用输入的模型和测试数据进行GBDT预测
  - `bulitin-logistic-regression-train`: 使用输入数据训练[LR模型](https://www.jianshu.com/p/0a34dc928922)
  - `builtin-logistic-regression-predict`: 使用输入的模型和测试数据进行LR预测
  - `builtin-private-join-and-compute`: 查找多方输入数据的交集，计算公共项之和
  - `builtin-ordered-set-intersect`: 允许双方计算其有序集合的交集，除了交集中的元素之外，而不泄露有序集合的其他元素。用户应计算每项的哈希值，并将其作为排序列表上传
  - `builtin-rsa-sign`: 使用RSA密钥进行数据签名
  - `builtin-face-detection`: 一种Funnel-Structured级联的实现方法，用于实时多视点人脸检测

上述函数的相关文件所在目录如下:
- 函数定义所在路径为`incubator-teaclave/function/src`
- 函数示例所在路径为`/home/ethtest/incubator-teaclave/examples/python/`
- 函数测试所在路径为`incubator-teaclave/tests/functional/enclave/src/end_to_end/`

### MesaPy Executor

`MesaPy executor`在`SGX`中提供了一个Python解释器。用户自定义的Python函数可以在`MesaPy executor`中执行

运行时，`executor`还提供接口来获取和存储数据。

目前，`Teaclave`支持使用python实现自定义函数，函数名分别为`mesapy_XXX.py`和`mesapy_XXX_payload.py`，具体操作见[Write Functions in Python](https://github.com/Agzs/incubator-teaclave/blob/master/docs/functions-in-python.md)

上述函数的相关文件所在目录如下:
- 函数定义和示例所在路径为`/home/ethtest/incubator-teaclave/examples/python/`
- 函数测试所在路径为`incubator-teaclave/tests/functional/enclave/src/end_to_end/`

### 新增Executor

1. 通过实现`TeaclaveExecutor`特性（本质上实现`execute`函数）来添加新的执行器。

2. 然后，在`Teaclave worker`中注册执行者。

3. 最后，`execution service`将函数分配给特定的执行器。
