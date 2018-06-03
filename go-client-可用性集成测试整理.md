除了单元测试之外我们也会进行集成测试来检验 go client 的可用性。 下面我们对几个测试用例进行汇总， 未来在更新版本时需要重复这些步骤以进行回归测试。

我们使用 [minos](https://github.com/XiaoMi/minos) 来控制集群节点。

- 集群全机器更新
```
./deploy rolling_update pegasus c4tst-tune --skip_confirm --time_interval 10 --job replica meta 
```
```
```