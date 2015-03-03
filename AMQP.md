# AMQP Concepts

This [RabbitMQ page](https://www.rabbitmq.com/tutorials/amqp-concepts.html) gives a good overview of the model.

Please note the following points:

* A default 'direct' type of exchange should already exist.
* "Before a queue can be used it has to be declared." Messages can be published to an undeclared queue but they will be lost.
* Messages are published to 'exchanges', not directly to queues. However the default exchange appears to route messages directly to queues.