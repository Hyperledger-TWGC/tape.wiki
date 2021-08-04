
**Q：如何看到更多的日志信息**

A：We use logrus for logging, which can be set with env var `export TAPE_LOGLEVEL=debug`, 
 It could be one of (`warn` by default):  `panic`, `fatal`, `error`, `warn`, `warning`, `info`, `debug`, `trace`

**Q：测出来的Fabric网络TPS异常低**

A： 有很多因素都会影响网络TPS，**Tape不负责调试网络**，不过通常可以尝试做出以下的调整
- Increase number of messages per block in your channel configuration

**Q：与Caliper的不同**

A: 以下内容可以供参考 
- Tape不使用任何SDK，因此在测试中不包括SDK部分。
- Tape可以调整发送至peer的压力，通过grpc链接数目的方式。
