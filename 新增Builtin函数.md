官方文档 [How to Add Built-in Functions](https://github.com/Agzs/incubator-teaclave/blob/master/docs/builtin-functions.md), 该文档以`private join and
compute`为例（查找多方输入数据的交集，计算公共项之和），介绍如何Rust语言编写相关函数，实现内建函数。


下面，主要讲个比较简单的函数，即仿照`echo`实现`printf`函数，函数入口为[`run`函数](https://github.com/Agzs/incubator-teaclave/blob/master/function/src/printf.rs)，具体修改见[commit-83792955](https://github.com/Agzs/incubator-teaclave/commit/83792955d2c4c43442cd3441fd13e81b4462f7af)

1. `examples/python/builtin_printf.py`
```python
class BuiltinPrintfExample:
    def __init__(self, user_id, user_password):
        ...

    def printf(self, message="Hello, Teaclave!"):
        ...
        return bytes(result)

def main():
    ...
    if len(sys.argv) > 1:
        message = sys.argv[1]
        rt = example.printf(message)
    else:
        rt = example.printf()

    print("[+] function return: ", rt)

if __name__ == '__main__':
    main()
```
2. `executor/Cargo.toml`
```rust
full_builtin_function = [
  "builtin_echo",
  "builtin_printf",
  "builtin_gbdt_predict",
  ...
]

builtin_echo = []
builtin_printf = []
builtin_gbdt_predict = []
...c
```
3. `executor/src/builtin.rs`
```rust
use teaclave_function::{
    Echo, Printf, FaceDetection, GbdtPredict, GbdtTrain, LogisticRegressionPredict,
    LogisticRegressionTrain, OnlineDecrypt, OrderedSetIntersect, PrivateJoinAndCompute, RsaSign,
};
...
impl TeaclaveExecutor for BuiltinFunctionExecutor {
    fn execute(
        &self,
        name: String,
        arguments: FunctionArguments,
        _payload: String,
        runtime: FunctionRuntime,
    ) -> Result<String> {
        match name.as_str() {
            #[cfg(feature = "builtin_echo")]
            Echo::NAME => Echo::new().run(arguments, runtime),
            #[cfg(feature = "builtin_printf")]
            Printf::NAME => Printf::new().run(arguments, runtime),
            ...
        }
    }
}
```
4. `function/src/lib.rs`主要是test，可以不用修改
```rust
mod echo;
mod printf;
mod face_detection;
...
pub use echo::Echo;
pub use printf::Printf;
...
pub fn run_tests() -> bool {
        check_all_passed!(
            echo::tests::run_tests(),
            printf::tests::run_tests(),
            ...
        )
    }
}
```
5. `function/src/printf.rs`
```rust
...
impl Printf {
    pub const NAME: &'static str = "builtin-printf";

    pub fn new() -> Self {
        Default::default()
    }

    pub fn run(
        &self,
        arguments: FunctionArguments,
        _runtime: FunctionRuntime,
    ) -> anyhow::Result<String> {
        let message = PrintfArguments::try_from(arguments)?.message;
        Ok(message)
    }
}
...
```

实现上述文件后，需要重新编译`incubator-teaclave`项目，启动服务，然后运行代码:
```
SGX_MODE=SW PYTHONPATH=../../sdk/python python3 builtin_printf.py 'Hello, Teaclave.Builtin.Printf!'
```

