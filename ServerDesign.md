# Server Design

## Overview

The Register-Publisher application is written in Python (3) and the design is fairly simple: a Consumer waits for a message to arrive from the "System of Record" queue, then forwards that message to the outgoing "Feeder" queue via a Publisher. The consumer resides in a 'permanent' loop, which can only be interrupted via a 'Keyboard Interrupt' signal or (of course) a catastrophic failure of some kind. Thus the RP application should be run as a service - a background process.

## Architecture
![Confirmation Model (aka Pubisher Acknowledgements)](https://cloud.githubusercontent.com/assets/6561811/6528976/9c41ac12-c41d-11e4-81c0-a852bb38ba18.png)
A single queue receives messages from the "System of Record" producer (SoR) and another queue transmits those messages to the "Feeder" consumer, via the RP application. Strictly speaking however, messages are in fact published to an exchange, the default 'direct' one; that automatically sets the SoR routing key to the name of the queue, so that it appears that messages can be sent directly to the queue.

The messages are passed on to a 'fanout' exchange, with a specified routing key (queue name). In fact, with this type of exchange, naming a queue is not required - a client could simply hook up with the exchange via a temporary queue. However using a named queue should permit the exchange type to be changed to a 'direct' one in principle, if desired; the advantage of using a fanout exchange is that other types of client could also consume the messages - a web-based monitor for example.


## Queues

Both the setup_producer() and setup_consumer() functions invoke setup_queue() to ensure that their corresponding queues exist before attempting to use them. With AMQP, it is possible to 'create' a queue but it is practically useless unless it is also 'declared' as well; _in particular, messages written to an undeclared queue will be lost._

The queue names are INCOMING_QUEUE (from the SoR) and OUTGOUNG_QUEUE (to the Feeder) by default, however they can be renamed via eponymous environment variables.