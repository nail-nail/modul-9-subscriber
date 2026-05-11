# Subscriber

## Understanding subscriber and message broker

### What is AMQP?

AMQP stands for Advanced Message Queuing Protocol. In this project, AMQP is the protocol used by the Rust subscriber to communicate with RabbitMQ as the message broker. The subscriber does not receive events directly from the publisher. Instead, it listens to a queue through RabbitMQ, then RabbitMQ delivers the `user_created` event to the subscriber when there is a message available.

### What does `guest:guest@localhost:5672` mean?

In `amqp://guest:guest@localhost:5672`, the first `guest` is the username used to log in to RabbitMQ, and the second `guest` is the password. `localhost:5672` means the program connects to a RabbitMQ server running on my own machine through port `5672`, which is the default AMQP port. So both the subscriber and broker need to agree on this URL, otherwise the subscriber will listen to the wrong broker or fail to connect.

## Simulation slow subscriber

![Slow subscriber queue](images/slow-subscriber-queue.png)

I simulated a slow subscriber by enabling `thread::sleep(ten_millis);` inside the subscriber handler, so every message takes around one second to process. After that, I ran the publisher several times quickly. The queue increased because the publisher could send events faster than the subscriber could consume them. RabbitMQ kept those messages in the queue until the subscriber was ready to process the next one, which is exactly why a message broker is useful when the producer and consumer have different speeds.

## Reflection and Running at least three subscribers

![Three subscribers running](images/three-subscribers-running.png)

![RabbitMQ with multiple subscribers](images/multiple-subscribers-rabbitmq.png)

After running at least three subscriber terminals, the queued messages were processed faster than when only one subscriber was active. This happens because all subscribers listen to the same queue, and RabbitMQ distributes each message to one available consumer. The work is split between subscribers instead of being handled by only one slow process, so the queue drains faster even though each individual subscriber still has the one second delay.

From the code, one thing I could improve is making the RabbitMQ URL configurable through an environment variable instead of hardcoding `amqp://guest:guest@localhost:5672` in both publisher and subscriber. This would make it easier to run the same code in another environment without editing the source code. I could also remove unused timing variables from the subscriber after the experiment, but for this tutorial they help show where the artificial delay is added.
