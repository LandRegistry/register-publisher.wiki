# Design Notes

## "Crash-Proofing"

We hope to avoid losing any messages published by the "System of Record", even if the AMQP broker crashes or its client applications do so, or there is a network failure etc. See [Crash-Proofing](DesignNotes/CrashProofing) for further details.
