集群的方法：

* 停掉所有机器上的ejabberd服务
* 在所有ejabberd机器上删除相关文件

```
sudo rm /startalk/ejabberd/var/lib/ejabberd/*
```

* 保证多台ejabberd机器上/home/startalk/.erlang.cookie内容一致（一串字符串），且权限如下：

```
-r--------.  1 startalk startalk   20 7月  15 00:00 .erlang.cookie
```

* 修改ERLANG_NODE

修改文件`/startalk/ejabberd/etc/ejabberd/ejabberdctl.cfg`

在`# ERLANG_NODE=ejabberd@localhost`下面添加一行：

```
ERLANG_NODE=ejabberd@主机名
```

并保证在ejabberd机器之间通过机器名可以找到机器IP（即：`ping 主机名`是通的）

