## got error dial tcp: lookup host.docker.internal: no such host
### 原因
由于部分docker版本不支持host.docker.internal(参考 https://stackoverflow.com/questions/48546124/what-is-linux-equivalent-of-host-docker-internal)
### 解决方法
二选一即可
1. host.docker.internal实际是指向宿主机，改为宿主机内网IP即可。
2. `host.docker.internal`修改为对应服务的docker实例名，比如mysql服务实例可能是`api-server_mysql_1`
