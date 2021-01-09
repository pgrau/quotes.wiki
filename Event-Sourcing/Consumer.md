# Consumer

The consumer consume all messages are in the queue and after it will call to event dispatcher and this it will call all subscibers subscribed to [domain event](https://github.com/pgrau/quotes/wiki/Message-Broker).

if the subscriber throw an exception or we have an infrastructure error then the domain event it will be sent to retry queue.

This is the workflow:

![consumer](https://user-images.githubusercontent.com/4202896/104104578-4d042500-52a9-11eb-9698-b0da99843217.png)

You can up consumers with the follow [command](https://github.com/pgrau/quotes/blob/main/src/Shared/Infrastructure/UI/Command/MessageBroker/RabbitMqConsumeDomainEventsCommand.php): `bin/console rabbitmq:consume quotes_api`
