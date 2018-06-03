除了单元测试之外我们也会进行集成测试来检验 go client 的可用性。 下面我们对几个测试用例进行汇总， 未来在更新版本时需要重复这些步骤以进行回归测试。

我们使用 [minos](https://github.com/XiaoMi/minos) 来控制集群节点。

### 集群全节点重启

先重启所有 replica 节点， 后重启所有 meta 节点
```sh
./deploy rolling_update pegasus c4tst-tune --skip_confirm --time_interval 10 --job replica meta 
```

先重启所有 meta 节点， 后重启所有 replica 节点
```sh
./deploy rolling_update pegasus c4tst-tune --skip_confirm --time_interval 10 --job meta replica
```

### replica 节点故障， 同时所有 meta 重启

```sh
 ./deploy stop pegasus c4tst-tune --job replica --task 0
 ./deploy rolling_update pegasus c4tst-tune --skip_confirm --time_interval 10 --job meta
```

### 加入 replica 节点， 同时所有 meta 重启

```sh
 ./deploy start pegasus c4tst-tune --job replica --task 0
 ./deploy rolling_update pegasus c4tst-tune --skip_confirm --time_interval 10 --job meta
```
