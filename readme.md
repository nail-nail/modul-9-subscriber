# Subscriber

## Understanding subscriber and message broker

### What is AMQP?

AMQP stands for Advanced Message Queuing Protocol. In this project, AMQP is the protocol used by the Rust subscriber to communicate with RabbitMQ as the message broker. The subscriber does not receive events directly from the publisher. Instead, it listens to a queue through RabbitMQ, then RabbitMQ delivers the `user_created` event to the subscriber when there is a message available.

### What does `guest:guest@localhost:5672` mean?

In `amqp://guest:guest@localhost:5672`, the first `guest` is the username used to log in to RabbitMQ, and the second `guest` is the password. `localhost:5672` means the program connects to a RabbitMQ server running on my own machine through port `5672`, which is the default AMQP port. So both the subscriber and broker need to agree on this URL, otherwise the subscriber will listen to the wrong broker or fail to connect.
