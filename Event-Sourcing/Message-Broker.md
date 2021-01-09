# Message Broker

We use [RabbitMQ](https://www.rabbitmq.com/) as message broker

1. **Exchanges**

    We use 2 exchanges:
   
    **domain_events** (type fanout) (features durable)

    Main exchange

    **retry-domain_events** (type fanout) (features durable)

    We use this exchange for be tolerant to errors and it's used when domain event has been executed and the subscriber response with an error.

    This strategy allow don't block the queues of the main exchange. 
    
    ```    
    How works fanout exchange:
    A fanout exchange routes messages to all of the queues that are bound to it and the routing key is
    ignored. If N queues are bound to a fanout exchange, when a new message is published to that
    exchange a copy of the message is delivered to all N queues. Fanout exchanges are ideal for the
    broadcast routing of messages
   ```

    ![](https://user-images.githubusercontent.com/4202896/104094554-dc9dd980-5291-11eb-8ac6-4ada2d66c2fe.png)


2. **Queues**

    We use two queues of every system want use domain events.

    ![](https://user-images.githubusercontent.com/4202896/104094729-f8ee4600-5292-11eb-9f5c-0c1ae5aa3fbf.png)
   
   2.1 quotes_api

    Main queue of Quotes API

    Features:
        
        Durable
        
        Priority -> The messages will be consumed by order of priority

   2.2 retry-quotes_api

    We use this queue when a subscriber response with error

    This strategy allow don't block the main queue.

    Features: 
   
        x-dead-letter-exchange:	domain_events
   
        x-dead-letter-routing-key:	quotes_api

        x-message-ttl:	300000  -> After 5 minutes the message will be sent again to quotes_api queue

        durable

3. **Consumers**

   See the specific page dedicated to [consumers](https://github.com/pgrau/quotes/wiki/Consumer)