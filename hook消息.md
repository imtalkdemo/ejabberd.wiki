# 消息hook

## 介绍
我们可以通过配置文件中的字段[push_url](https://github.com/qunarcorp/ejabberd-open/blob/master/ejabberd.yml.qunar#L674)来获取系统中所有的消息。

我们可以配置该字段为一个接口地址，然后ejabberd的所有落库的消息都会发给该接口，该接口可以将消息放到消息队列（kafka等），工其它系统订阅消费，以扩展系统能力。

## push举例
![push](https://raw.githubusercontent.com/qunarcorp/ejabberd-open/master/image/push.png)

* 接口1：[push_url](https://github.com/qunarcorp/ejabberd-open/blob/master/ejabberd.yml.qunar#L674)
* 接口2：[qtalk_push_url](https://github.com/qunarcorp/push_service_open/blob/master/src/main/env_resources/prod/app.properties#L40-L43)

