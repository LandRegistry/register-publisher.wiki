# Design Notes

## Overview

The "Register Publisher" (RP) implements a message-forwarding service via the [Advanced Message Queing Protocol](http://www.amqp.org/), so that the "System of Record" can push data to the "Feeder" application indirectly, as a way of protecting the source records. The RP application also logs its status and provides a degree of flexibility should future enhancements be required.

## "Crash-Proofing"

We hope to avoid losing any messages published by the "System of Record", even if the AMQP broker crashes or its client applications do so.

At the time of writing, [RabbitMQ](https://www.rabbitmq.com) is the broker of choice and it offers extensions to the AMQP standard that support a "message confirmation" model, in preference to a time-consuming Transactions one.

_Note that this decision (amongst others) ties the migration process to the RabbitMQ broker._


