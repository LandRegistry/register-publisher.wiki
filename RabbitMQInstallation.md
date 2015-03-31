# RabbitMQ Installation

## VirtualBox (CentOS)
* ```sudo rpm --install https://www.rabbitmq.com/releases/rabbitmq-server/v3.5.0/rabbitmq-server-3.5.0-1.noarch.rpm```
* ```sudo yum install erlang```
* ```sudo chkconfig rabbitmq-server on```
* ```sudo /sbin/service rabbitmq-server start```

See https://www.rabbitmq.com/install-rpm.html for detailed installation instructions.

## Management UI
* ```sudo rabbitmq-plugins enable rabbitmq_management```
* ```sudo rabbitmqctl add_user dev dev```
* ```sudo rabbitmqctl set_user_tags dev administrator```
* Go to ```http://<ip address>:15672```, where ```<ip address>``` can be obtained via ```ifconfig```.
