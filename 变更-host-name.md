**首先请大家务必注意，当前系统并不支持用户迁移domain，迁移domain的代价仍旧是沉重的**

* 以下方法只能“尽可能”接近迁移结果
* 不到万不得已请不要变更自己的Domain name。

如果修改的话，需要修改多个服务的配置：


### 修改配置文件

将以下文件中的`qtalk.test.org`替换成自己的值：
```
/startalk/ejabberd/etc/ejabberd.yml
/startalk/tomcat/im_http_service/webapps/im_http_service/WEB-INF/classes/nav.json
/startalk/tomcat/im_http_service/webapps/im_http_service/WEB-INF/classes/app.properties
```

### 修改数据库配置

```
update host_info set host='自己的值' where host='qtalk.test.org';
```

### 迁数据





假设:

旧domain：host1

新domain：host2


分两步


#### 先清数据库

| 表名 | 字段名 | 操作 | 对应sql |
| ------ | ------ | ------ | ------ |
| client_config_sync | host| host1   ->   host2 | update client_config_sync set host='host2, subkey=REPLACE(subkey, 'host1', 'host2'), configinfo=REPLACE(configinfo, 'host1', 'host2')  where host='host1'; |
| host_info | host | host1   ->   host2 | update host_info set host = 'host2'; |
| msg_history | from_host |host1   ->   host2 | update msg_history set from_host = 'host2'; |
| msg_history | to_host |host1   ->   host2 | update msg_history set to_host = 'host2'; |
| muc_room   |   host | conference.host1   ->    conference.host2| update muc_room set host = 'conference.host2'; |
| muc_room_history | host | host1   ->   host2 | update muc_room_history set host = 'host2'; |
| muc_room_users | host | host1   ->   host2 | update muc_room_users set host = 'host2'; |
| muc_room_users | domain | conference.host1   ->    conference.host2 | update muc_room_users set domain = 'conference.host2'; |
| muc_vcard_info | muc_name | 群id@conference.host1   ->    群id@conference.host2| update muc_vcard_info set host = concat(substring(host, 1, length(host) - length('host1')), 'host2'); |
| push_info | host |host1   ->   host2 | update push_info set host = 'host2'; |
| vcard_version | host | host1   ->   host2 | update vcard_version set host = 'host2'; |
| user_friends | host | host1   ->   host2 | update user_friends set host = 'host2'; |
| user_register_mucs | domain, host |host1   ->   host2| update user_register_mucs set domain = 'conference.host2', host = 'host2'; |
| user_register_mucs | created_at | 刷新时间 | update user_register_mucs set created_at =now();  |


**注意，user_register_mucs 必须保证 没有跨域使用过，才可以这样，否则只能手动调整**



#### 然后程序刷
 > * msg_history表里的m_body中的  from  to
 > * muc_room_history表里的packet中的 from to




然后重启ejabberd和im_http_service

这个值可以由任意小写字母，小数点，以字母开头和结尾。最好是自己的域名。


