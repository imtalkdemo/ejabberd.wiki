如果修改的话，需要修改多个服务的配置：

将以下文件中的`qtalk.test.org`替换成自己的值：
```
/startalk/ejabberd/etc/ejabberd.yml
/startalk/tomcat/im_http_service/webapps/im_http_service/WEB-INF/classes/nav.json
/startalk/tomcat/im_http_service/webapps/im_http_service/WEB-INF/classes/app.properties
```

修改数据库配置
```
update host_info set host='自己的值' where host='qtalk.test.org';
```
然后重启ejabberd和im_http_service

这个值可以由任意小写字母，小数点，以字母开头和结尾。最好是自己的域名。