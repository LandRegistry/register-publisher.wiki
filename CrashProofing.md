# Design Notes: "Crash-Proofing"

## Overview

We hope to avoid losing any messages published by the "System of Record", even if the AMQP broker crashes or its client applications do so, or there is a network failure etc.

At the time of writing, [RabbitMQ](https://www.rabbitmq.com) is the broker of choice and it offers [extensions](https://www.rabbitmq.com/extensions.html) to the AMQP standard that help to promise robust message delivery. The RabbitMQ [Reliability Guide](https://www.rabbitmq.com/reliability.html) provides a very good overview of the requirements and implications.

_Note that the decision (amongst others) to employ those extensions ties the migration process to the RabbitMQ broker._

**It seems that the Confirmation Model is better than the Transaction one, if only because the latter does not support "distributed" transactions - i.e. it appears to be difficult to integrate database transactions with the AMQP ones.**

It is possible that duplicate messages will be sent after a broker/producer crash in the confirmation case but any client should be able to ignore those. Transactions can also be significantly slower than Confirmations, apparently.

## The Error Handling Model

From [http://www.openamq.org/doc:amqp-background](http://www.openamq.org/doc:amqp-background):

> The AMQP error handling model is designed to be simple, robust, and unambiguous.

> Most methods have a single possible response. Some methods have multiple responses. The most heavily used methods are entirely asynchronous and do not expect responses.

> When a method succeeds, the server responds if the method is synchronous, or says nothing if the method is asynchronous.

> When a method fails, the server "raises an exception", which is a fatal error. The exception can happen at two levels:

> * The channel level, for soft errors (configuration, usually).
> * The connection level, for hard errors (programming faults, usually).

> After an exception, both sides close the channel or connection using a hand-shaked procedure. Any work in progress is discarded.

> The advantages of this model are that:

> * Success is silent, in the case of asynchronous methods, so the protocol is not chatty, and fast.
> * Failure is unrecoverable, so errors get fixed. I.e. any fault is highlighted very rapidly, and must be fixed.

> The technique of "clear failure" is widely used to force applications to be robust. This is part of the reasoning behind the use of assertions in programming. The goal in AMQP is to ensure that when a middleware architecture has been tested and appears to work, there really are no errors, grey areas, or corner cases that are being covered up by error recovery in the application.

**Thus by default, messages can be lost!**

### Transactions

AMQP/RabbitMQ does support transactions, after a fashion: https://www.rabbitmq.com/semantics.html

They apply to a single queue, which is what we have in the RP application.

However (from http://stackoverflow.com/questions/20541434/spring-rabbitmq-transactions-and-transaction-manager):

> Rabbit does support local transactions. For example in a transaction if something happens in you consumer, and the received message cannot be processed the message is sent back to broker and is not consumed.

> Different from other brokers (such as most of the JMS based ones) is that Rabbit does not support distributed transactions (XA transcations). This means you cannot have the same transaction when sending a message over Rabbit and persisting some data in the database.


### Message Persistence

AMQP/RabbitMQ supports the notion of durable exchanges, queues and messages.

See the "Message acknowledgment" and "Message durability" sections of [https://www.rabbitmq.com/tutorials/tutorial-two-python.html](https://www.rabbitmq.com/tutorials/tutorial-two-python.html) for examples.

### The RabbitMQ Confirmation Model

One approach to improving the robustness of the messaging system may be to track all messages in a list, then remove them once the corresponding 'ack' has been received. In that way, recent messages could be re-sent if either end of a channel fails. See ["Confirms (aka Publisher Acknowledgements)"](https://www.rabbitmq.com/confirms.html) and ["Introducing Publisher Confirms"](http://www.rabbitmq.com/blog/2011/02/10/introducing-publisher-confirms/)for further details.

Note that the latter advocates the use of a set to hold the ids of messages that are pending confirmation; that is fine of course but the set data itself ought to be persistent - i.e. have some kind of backup/restore mechanism to/from long-term storage.

An instructive scenario (from "[Confirms and Guaranteed Delivery](https://www.rabbitmq.com/confirms.html)"):

> The broker loses persistent messages if it crashes before said messages are written to disk. Under certain conditions, this causes the broker to behave in surprising ways.

> For instance, consider this scenario:

> * a client publishes a persistent message to a durable queue
> * a client consumes the message from the queue (noting that the message is persistent and the queue durable), but doesn't yet ack it,
> * the broker dies and is restarted, and
> * the client reconnects and starts consuming messages.

> At this point, the client could reasonably assume that the message will be delivered again. This is not the case: the restart has caused the broker to lose the message. In order to guarantee persistence, a client should use confirms. If the publisher's channel had been in confirm mode, the publisher would not have received an ack for the lost message (since the message hadn't been written to disk yet).


See http://stackoverflow.com/questions/17810112/integrating-rabbitmq-with-database-transactions also:

> RabbitMQ encourages you to use publisher confirms rather than transactions. Transactions do not perform well.

> In any case, transactions don't usually work very well with a service oriented architecture. It's better to adopt an 'eventually consistent' approach, where failure can be retried at a later date and duplicate idempotent messages are ignored.

> In your example I would do the database update and commit it before publishing the message. When the publisher confirm returns, I would update a field in the database record to indicate that the message had been sent. You can then have a sweeper process come along later, check for unsent messages and send them on their way. If the message did get through, but for some reason the confirm, or subsequent database write failed, you will get a duplicate message. But that won't matter, because you've designed your messages to be idempotent.

### "Dead Letter" Exchange

Messages can be re-published to another exchange for these events:

* The message is rejected (basic.reject or basic.nack) with requeue=false,
* The "Time-To_Live" (TTL) for the message expires; or
* The queue length limit is exceeded.

See [https://www.rabbitmq.com/dlx.html](https://www.rabbitmq.com/dlx.html) for details.

### "Heartbeats"

[These](https://www.rabbitmq.com/heartbeats.html) are a way for an application to check (via polling) that a TCP connection is still viable. However they may require [asynchronous operation](http://stackoverflow.com/questions/14581986/setting-up-rabbit-mq-heartbeat-with-kombu) which has proven to be difficult to implement and which is not really appropriate anyway, so the heartbeat mechanism has not been implemented.

Further. monitoring of the connections etc. will be conducted separately so such checks may not be necessary at application level.


