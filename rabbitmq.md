https://www.rabbitmq.com/

# Download and Installation
https://www.rabbitmq.com/download.html

# Start
```
$ sudo service rabbitmq-server stop
$ sudo service rabbitmq-server start
$ sudo service rabbitmq-server status
● rabbitmq-server.service - RabbitMQ broker
     Loaded: loaded (/lib/systemd/system/rabbitmq-server.service; enabled; ven>
     Active: active (running) since Tue 2020-12-29 00:35:05 EST; 47s ago
   Main PID: 31113 (beam.smp)
     Status: "Initialized"
      Tasks: 87 (limit: 9454)
     Memory: 75.6M
     CGroup: /system.slice/rabbitmq-server.service
             ├─31113 /usr/lib/erlang/erts-11.1.5/bin/beam.smp -W w -K true -A >
             ├─31233 erl_child_setup 32768
             ├─31259 /usr/lib/erlang/erts-11.1.5/bin/epmd -daemon
             ├─31282 inet_gethost 4
             └─31283 inet_gethost 4

Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   ##########  Licensed under th>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Doc guides: https://rabbitmq.>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Support:    https://rabbitmq.>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Tutorials:  https://rabbitmq.>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Monitoring: https://rabbitmq.>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Logs: /var/log/rabbitmq/rabbi>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:         /var/log/rabbitmq/rabbi>
Dec 29 00:35:04 ubuntu rabbitmq-server[31113]:   Config file(s): (none)
Dec 29 00:35:05 ubuntu rabbitmq-server[31113]:   Starting broker... completed >
Dec 29 00:35:05 ubuntu systemd[1]: Started RabbitMQ broker.

$ systemctl |grep rabbitmq-server
  rabbitmq-server.service                                                                          loaded active running   RabbitMQ broker
```

# Tutorials
https://www.rabbitmq.com/getstarted.html