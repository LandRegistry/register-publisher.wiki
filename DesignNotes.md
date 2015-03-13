# Design Notes

## Server Design

The Register-Publisher application is written in Python (3) and the design is fairly simple: a Consumer waits for a message to arrive from the "System of Record" queue, then forwards that message to the outgoing "Feeder" queue via a Publisher. The consumer resides in a 'permanent' loop, which can only be interrupted via a 'Keyboard Interrupt' signal or (of course) a catastrophic failure of some kind. Thus the RP application should be run as a service (background process).

Click [here](ServerDesign) for details.

## "Crash-Proofing"

We hope to avoid losing any messages published by the "System of Record", even if the AMQP broker crashes or its client applications do so, or there is a network failure etc. See [Crash-Proofing](CrashProofing) for further details.

## "Negative Acknowledgement"

A consumer of a message may wish to reject it, due to data corruption perhaps.

AMQP provides a 'Nack' mechanism to handle such cases; if a publisher receives a Nack (from one of its consumers) then it is expected to re-publish the message.

Such events should be rare however and it is not clear how to deal with Nacks within kombu either. Thus a decision has been made to require an operator to request re-publication should the need arise. That implies that a suitable error has been raised by the consumer application in question.
