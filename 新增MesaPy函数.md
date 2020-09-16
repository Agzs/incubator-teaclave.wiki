
官方相关文档[Write Functions in Python](https://github.com/Agzs/incubator-teaclave/blob/master/docs/functions-in-python.md)

主要的做法是在`incubator-teaclave/examples/python/`目录下新建函数名分别为`mesapy_XXX.py`和`mesapy_XXX_payload.py`的文件

- `mesapy_XXX_payload.py`定义函数的具体功能，函数入口为`entrypoint`，比如`echo`函数中的`返回输入参数`的功能

- `mesapy_XXX.py`定义相关类和客户端函数的注册、以及task的创建、调用、获取结果等操作

实现上述文件后，比如仿照[`echo`](https://github.com/Agzs/incubator-teaclave/blob/master/examples/python/mesapy_echo.py)实现的[`printf`](https://github.com/Agzs/incubator-teaclave/blob/master/examples/python/mesapy_printf.py)，直接运行代码:
```
SGX_MODE=SW PYTHONPATH=../../sdk/python python3 mesapy_printf.py mesapy_printf_payload.py 'Hello, Teaclave.MesaPy.Printf!'
```

### Modules

Current Python executor (i.e., MesaPy) already supports many modules of the
original Python standard library as follows:

- essential modules: `exceptions`, `_file`, `sys`, `__builtin__`, `_warnings`,
  `itertools`,
- default modules: `__pypy__`, `marshal`, `operator`, `_ast`, `_weakref`,
  `_cffi_backend`
- additional working modules: `_codecs`, `gc`, `_weakref`, `marshal`, `errno`,
  `imp`, `math`, `cmath`, `_sre`, `_pickle_support`, `operator`, `parser`,
  `symbol`, `token`, `_ast`, `_io`, `_random`, `__pypy__`, `_testing`,
  `cStringIO`, `struct`, `array`, `binascii`, `itertools`, `_md5`, `_sha`,
  `_collections`, `micronumpy`, `_cffi_backend`, `_pypyjson`.

You can find a full list of available modules in the
[document of MesaPy for SGX](https://github.com/mesalock-linux/mesapy/blob/sgx/sgx/README.md).

Besides, you can either open a file through the `teaclave_open` function or with the `teaclave`
module like this:

```python
# open input via built-in teaclave_open
with teaclave_open("input_file", "rb") as f:
    line = f.readline()

# open input via teaclave module
from teaclave import open
with open("output_file", "wb") as f:
    f.write("This message is from Mesapy!")
```


