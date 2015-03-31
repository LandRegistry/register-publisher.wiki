The "Register Publisher" (RP) implements a message-forwarding service via the [Advanced Message Queuing Protocol](http://www.amqp.org/) (AMQP), so that the "System of Record" can push data to the "Feeder" application indirectly, as a way of protecting the source records. The RP application also logs its status and provides a degree of flexibility should future enhancements be required.

[[AMQP Concepts|AMQP]]

[[Design Notes|DesignNotes]]

[[RabbitMQ Installation|RabbitMQInstallation]]

